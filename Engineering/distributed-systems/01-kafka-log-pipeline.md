---
description: Application 요청과 로그 전송의 생명주기를 분리하고 Kafka의 역할을 명확히 해보자
---

# Kafka로 로그 쓰기 경로 분리하기

## 모든 Application이 Kafka Producer를 가져야 할까?

여러 서비스의 로그를 중앙에서 검색하려고 할 때 각 application이 Kafka로 직접 전송하는 구조를 떠올릴 수 있다.

```text
Application -> Kafka -> Consumer -> Search Storage
```

구현은 명확하지만 Kafka 연결과 전송 실패가 사용자 요청 경로에 들어온다. broker 지연이 application thread, producer buffer와 memory에 영향을 줄 수도 있다.

일반 운영 로그에는 다음 경로를 우선 검토할 수 있다.

```text
Application stdout JSON
  -> Runtime Log Driver / Collector
  -> Kafka 또는 Log Processor
  -> Search Storage
```

application은 구조화 event를 stdout에 쓰고, 수집과 전송은 runtime 계층이 담당한다. ECS에서는 log driver나 sidecar, Kubernetes에서는 node agent나 collector를 사용할 수 있다.

## 로그와 도메인 Event를 구분하자

둘 다 JSON message일 수 있지만 실패 의미가 다르다.

| 구분 | 운영 로그 | 도메인 Event |
| --- | --- | --- |
| 목적 | 진단과 관측 | 다른 업무 처리의 입력 |
| 유실 영향 | 관측 공백 | 업무 상태 불일치 가능 |
| 전송 실패 | 본 요청과 분리 가능 | 재처리와 compensation 필요 |
| schema | 검색 중심 | consumer 계약 중심 |
| 보존 | 운영 정책 | 업무·감사 정책 |

state-changing domain event와 audit event는 application이 명시적으로 publish해야 할 수 있다. 이때는 database transaction과 message 발행 사이의 원자성 문제를 outbox 같은 pattern으로 다룬다.

일반 access log까지 같은 강한 보장을 적용하면 비용과 복잡도가 불필요하게 커질 수 있다.

## 공통 Event Schema

서비스마다 field 이름이 다르면 중앙 저장소에 모아도 함께 검색하기 어렵다.

```json
{
  "eventType": "FAILURE",
  "schemaVersion": "version-id",
  "timestamp": "timestamp",
  "service": "service-name",
  "environment": "environment-name",
  "requestId": "request-id",
  "traceId": "trace-id",
  "route": "route-template",
  "statusClass": "server-error",
  "failureType": "UPSTREAM_TIMEOUT",
  "failureOrigin": "integration",
  "observedBy": "domain-service",
  "durationBucket": "latency-bucket"
}
```

`failureOrigin`은 실제 실패가 시작된 위치이고 `observedBy`는 event를 기록한 서비스다. 하나의 실패가 여러 서비스에서 관측될 때 중복 집계를 줄일 수 있다.

## Correlation Context 전파

Gateway에서 request ID를 생성하거나 기존 값을 검증해 downstream으로 전달한다. W3C Trace Context를 사용한다면 `traceparent`도 보존한다.

```text
Gateway
  requestId / trace context 생성
    -> Domain Service
      -> Integration Adapter
      -> Read Service
```

각 서비스의 log에 trace ID와 span ID가 포함되면 trace에서 관련 log로 이동할 수 있다. 비동기 message에는 원래 request context와 새 consumer span의 관계를 header로 전달한다.

외부 client가 보낸 correlation header를 그대로 신뢰하지 않는다. 길이와 문자 집합을 검증하고 필요하면 새 값을 발급한다.

## 민감정보와 Cardinality

다음 값은 log에 원문으로 남기지 않는다.

* Authorization과 cookie
* access·refresh token
* password와 secret
* 전화번호와 email
* 외부 API signature
* 전체 request·response body

사용자 단위 추적이 필요하면 access가 통제된 저장소에 비식별 key를 남긴다. metric label에는 request ID, user ID, raw path와 error message를 사용하지 않는다.

log schema와 metric dimension을 같은 것으로 보지 않는다. log는 고유 context를 담을 수 있지만 metric은 제한된 cardinality를 유지해야 한다.

## Direct Producer가 필요한 경우

application이 Kafka에 직접 publish해야 한다면 요청 처리와 publisher를 interface로 분리한다.

```kotlin
interface EventPublisher {
    suspend fun publish(event: DomainEvent): PublishResult
}
```

domain event의 경우 publish 성공 여부를 명시적으로 처리한다. 관측 event는 best-effort 정책을 사용할 수 있지만 dropped event와 producer error metric을 남긴다.

producer 설정은 서로 영향을 준다.

* acknowledgement 수준
* idempotent producer
* delivery timeout
* retry와 backoff
* in-flight request
* batch와 linger
* buffer memory와 block timeout
* compression

설정값을 복사하기보다 durability, ordering, latency와 throughput 요구사항을 먼저 정한다.

## Producer Idempotence의 범위

Kafka idempotent producer는 producer의 재전송이 같은 partition에 중복 기록되는 문제를 줄인다. 하지만 application이 새로운 message ID로 같은 domain event를 다시 publish하는 것까지 자동으로 제거하지는 않는다.

end-to-end 중복 방지는 consumer와 destination도 함께 설계해야 한다.

```text
event ID
  -> producer publish
  -> consumer deduplication 또는 idempotent write
  -> offset commit
```

Kafka에서 database로 쓰는 consumer라면 database write와 offset commit 사이의 실패를 고려한다. 보통 at-least-once 처리를 전제로 destination에 unique key나 처리 이력을 둔다.

## Topic을 어떻게 나눌까?

서비스별 topic만 만들면 같은 종류의 event를 한꺼번에 처리하기 어렵고, event type별 topic만 만들면 ownership이 흐려질 수 있다.

다음 기준을 함께 본다.

* retention과 보안 등급
* ordering key
* consumer group과 처리량
* schema evolution
* replay 범위
* 실패 격리

환경 이름을 topic에 포함할지 cluster 자체를 분리할지도 운영 정책에 따라 결정한다. application의 topic 자동 생성에 의존하기보다 IaC나 운영 절차로 partition, retention과 ACL을 명시한다.

## Schema Evolution

consumer가 있는 event는 field를 자유롭게 바꿀 수 없다.

* optional field 추가를 우선한다.
* field 의미를 바꾸지 않는다.
* enum 확장 시 unknown 처리 정책을 둔다.
* 제거와 type 변경은 새 schema version을 검토한다.
* producer와 consumer contract test를 실행한다.

Schema Registry를 사용하지 않더라도 JSON Schema나 Avro/Protobuf schema를 repository에서 version으로 관리할 수 있다.

## Pipeline 자체를 관측하기

중앙 log pipeline이 고장 나면 application은 정상인데 관측만 사라질 수 있다.

* collector dropped record
* producer error와 buffer pressure
* broker availability
* consumer lag
* parsing failure
* index rejection
* end-to-end ingestion delay

application health에 Kafka log pipeline을 강하게 연결하지 않더라도 관측 공백에는 별도 alert가 필요하다.

## 결론을 내려보자

Kafka를 로그 pipeline에 사용하는 핵심은 application과 수집 경계를 명확히 하는 것이다.

* 일반 로그는 stdout JSON과 collector 경로를 우선 검토한다.
* domain event와 진단 log의 delivery 요구사항을 나눈다.
* request와 trace context로 서비스 간 event를 연결한다.
* producer idempotence와 end-to-end 멱등성을 구분한다.
* topic, schema, ACL과 retention을 운영 계약으로 관리한다.
* pipeline의 유실과 지연 자체도 관측한다.

### 참고

* [Apache Kafka Producer Configuration](https://kafka.apache.org/documentation/#producerconfigs)
* [OpenTelemetry Logs Data Model](https://opentelemetry.io/docs/specs/otel/logs/)
