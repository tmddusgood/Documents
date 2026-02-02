---
description: 긴 LLM 처리를 HTTP 요청에서 분리하고 queue와 worker로 제어해보자
---

# LLM 요청을 비동기 작업으로 분리하기

## 동기 호출만으로 충분할까?

일반적인 API는 요청을 받은 process 안에서 필요한 계산을 끝내고 응답한다. LLM 호출도 처음에는 같은 방식으로 구현하기 쉽다.

```text
Client -> API -> LLM Provider -> API -> Client
```

하지만 LLM 요청은 응답 시간이 일정하지 않고 외부 provider의 rate limit과 일시 장애에 영향을 받는다. 이미지 전처리, embedding, 검색, 여러 단계의 생성이 이어지면 하나의 HTTP connection이 전체 작업 생명주기를 떠안게 된다.

이 구조에서는 다음 문제가 생긴다.

* client timeout 이후에도 provider 호출이 계속될 수 있다.
* 재시도 시 같은 작업이 중복 실행될 수 있다.
* 긴 요청이 API server의 connection과 goroutine 또는 thread를 점유한다.
* 처리량을 provider 한도에 맞춰 제어하기 어렵다.
* 어느 단계에서 실패했는지 별도 상태로 남기기 어렵다.

## 요청과 작업을 분리하자

비동기 구조에서는 API가 작업을 직접 완료하지 않는다. 요청을 검증하고 작업 ID를 발급한 뒤 queue에 넣는다.

```mermaid
flowchart LR
    Client["Client"] --> API["API"]
    API --> Store["Task Store"]
    API --> Queue["Message Queue"]
    Queue --> Worker["Worker"]
    Worker --> Provider["LLM Provider"]
    Worker --> Result["Result Store"]
    Client --> Status["Status API"]
    Status --> Result
```

API의 성공은 "생성이 끝났다"가 아니라 "작업을 안전하게 접수했다"가 된다. client는 polling, webhook 또는 server-sent event를 통해 결과를 확인할 수 있다.

## 작업 상태를 먼저 정의하기

queue를 붙이기 전에 상태 전이를 정의하는 편이 좋다.

```text
PENDING
  -> RUNNING
    -> SUCCEEDED
    -> RETRY_WAIT
    -> FAILED
    -> CANCELLED
```

상태에는 현재 단계와 시도 정보도 함께 둔다.

```json
{
  "taskId": "task-id",
  "status": "RUNNING",
  "step": "generation",
  "attempt": "current-attempt",
  "updatedAt": "timestamp"
}
```

`attempt` 값 자체보다 같은 시도가 왜 반복되었는지 추적할 수 있는지가 중요하다. 실패 원문에는 민감한 prompt를 남기지 않고 provider error type, HTTP status, timeout 종류와 correlation ID를 기록한다.

## At-least-once 전달을 전제로 하기

많은 message queue는 같은 메시지를 다시 전달할 수 있다. worker가 결과 저장에는 성공했지만 ack 전에 종료되면 동일 작업이 재수신될 수 있다.

따라서 consumer는 중복을 예외 상황이 아니라 기본 조건으로 다룬다.

```text
message 수신
  -> task 상태 조회
  -> 이미 SUCCEEDED이면 ack
  -> 실행 가능한 상태이면 lease 획득
  -> 작업 수행
  -> 결과와 상태를 원자적으로 저장
  -> ack
```

동시에 여러 worker가 같은 작업을 잡지 못하도록 database conditional update, distributed lock 또는 queue ordering key를 사용할 수 있다. lock의 만료 시간과 worker heartbeat도 함께 설계해야 한다.

## 단계별 topic과 단일 topic 중 무엇을 쓸까?

한 작업이 embedding, retrieval, generation, evaluation으로 이어질 때 두 가지 구조를 선택할 수 있다.

### 단일 메시지에서 전체 처리

```text
task topic -> worker -> 모든 단계 실행
```

구성이 단순하고 단계 사이의 데이터 전달이 쉽다. 반면 특정 단계만 확장하거나 재실행하기 어렵고 한 worker의 실행 시간이 길어진다.

### 단계별 메시지로 연결

```text
embedding topic
  -> retrieval topic
    -> generation topic
      -> finalize topic
```

단계별 확장과 실패 격리가 쉽다. 대신 상태 수와 메시지 계약이 늘고, 순서와 중복을 더 세밀하게 관리해야 한다.

단계마다 자원 특성과 실패 정책이 다르면 분리할 가치가 있다. 단순한 pipeline이라면 하나의 worker 안에서 시작하고 실제 병목이 확인될 때 나누는 편이 낫다.

## Backpressure는 어디에서 걸어야 할까?

queue가 있다고 해서 부하가 사라지지는 않는다. 유입 속도가 처리 속도보다 빠르면 backlog가 쌓인다.

관측할 값은 다음과 같다.

* queue depth
* oldest message age
* active worker count
* provider latency와 rate limit
* task success, retry, failure 비율
* 단계별 처리 시간

worker concurrency는 CPU 개수만으로 정하지 않는다. provider의 동시 요청 제한, connection pool, downstream database와 비용 예산을 함께 본다.

```text
allowed concurrency = min(
  worker capacity,
  provider limit,
  downstream capacity,
  cost budget
)
```

backlog가 임계 상태에 가까워지면 신규 요청을 무조건 받기보다 admission control, 우선순위 queue 또는 사용자별 quota를 적용할 수 있다.

## Retry를 계층별로 겹치지 않기

HTTP client, worker와 queue가 모두 retry하면 실제 호출 횟수가 예상보다 크게 늘어날 수 있다.

```text
queue redelivery
  x worker retry
    x HTTP client retry
```

retry 책임은 한 계층에 명확히 둔다. 짧은 connection 오류는 HTTP client가 제한적으로 처리하고, 작업 전체 재시도는 worker 상태와 queue 정책이 담당하는 식으로 나눌 수 있다.

재시도하지 않을 오류도 분리한다.

* 입력 schema 오류
* 지원하지 않는 파일 형식
* 정책 거절
* 인증 설정 오류
* 반복해도 동일한 prompt 크기 초과

이런 오류를 retry queue로 보내면 비용과 지연만 늘어난다.

## 실패 로그도 별도 경로로 보내야 할까?

사용자 요청 경로에서 실패 로그 저장이 다시 실패할 수 있다. failure event를 별도 queue로 보내는 구조는 본 처리와 관측을 분리할 수 있다.

다만 로그 발행 실패가 원래 작업의 상태를 덮어써서는 안 된다. 핵심 task 상태는 transaction 안에서 저장하고, 상세 event 전송은 best-effort 또는 outbox로 처리한다.

```text
task state = FAILED 저장
  -> failure event 발행 시도
  -> 발행 실패 metric 증가
  -> 원래 task 결과는 유지
```

## 결론을 내려보자

비동기 LLM pipeline의 목적은 단순히 응답을 늦게 주는 것이 아니다.

* 긴 작업을 HTTP connection 생명주기에서 분리한다.
* queue의 중복 전달을 전제로 멱등성을 만든다.
* worker concurrency와 backlog로 부하를 제어한다.
* retry 책임과 재시도 불가능한 오류를 구분한다.
* 단계와 실패 상태를 독립적으로 관측한다.

이 경계가 있어야 provider 지연이 API 전체 장애로 번지지 않고, 실패한 작업만 안전하게 다시 처리할 수 있다.
