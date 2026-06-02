---
description: 재시도 가능한 실패를 구분하고 처리 속도를 downstream capacity에 맞추어보자
---

# Retry가 장애를 키우지 않게 만들기

## 실패하면 다시 호출하면 될까?

Retry는 일시적인 오류를 숨길 수 있지만, 느려진 downstream에 더 많은 요청을 보내 장애를 확대할 수도 있다.

```text
원래 요청
  + retry 요청
  + timeout 뒤 client 재요청
  + queue redelivery
```

retry 정책은 "몇 번"보다 다음 질문에서 시작한다.

* 실패가 일시적인가
* 같은 작업을 다시 실행해도 안전한가
* 전체 deadline 안에 시간이 남았는가
* downstream이 회복할 여지가 있는가
* 중복 결과를 어떻게 제거할 것인가

## 재시도 가능한 오류 구분

### 재시도를 검토할 수 있는 오류

* 일시적인 connection failure
* 일부 server error
* 명시적인 rate limit과 retry hint
* leader election이나 짧은 service unavailable

### 기본적으로 재시도하지 않는 오류

* validation failure
* 인증과 권한 오류
* 존재하지 않는 resource
* 지원하지 않는 schema
* business rule 거절
* 입력 크기 제한 초과

status code만으로 결정하지 않는다. 호출 대상의 계약과 operation 의미를 함께 본다.

## 멱등성부터 확인하기

조회 요청은 일반적으로 다시 실행하기 쉽다. 지급, 주문과 message 발행은 중복 side effect가 생길 수 있다.

쓰기 요청에는 idempotency key를 사용한다.

```text
Client / Caller
  -> stable idempotency key
  -> Server가 처리 상태 저장
  -> 같은 key 재요청에 기존 결과 반환
```

key의 scope와 보존 기간을 정의하고 request payload가 다른데 같은 key를 사용하면 거절한다. database unique constraint를 마지막 방어층으로 둔다.

## Exponential Backoff와 Jitter

고정 간격으로 모든 client가 retry하면 같은 시점에 다시 traffic이 몰린다. exponential backoff는 시도마다 대기 시간을 늘리고 jitter는 client별 시점을 분산한다.

```text
delay = min(cap, base * growth(attempt)) + jitter
```

정확한 식보다 다음 제약이 중요하다.

* 전체 deadline을 넘지 않는다.
* server가 `Retry-After`를 제공하면 존중한다.
* attempt마다 새 request ID를 만들지 말고 원 요청과 연결한다.
* 최대 대기와 attempt를 제한한다.
* retry 후 성공과 최종 실패를 각각 metric으로 남긴다.

## 계층별 Retry 증폭

Gateway, Business, HTTP client와 SDK가 모두 retry하면 시도 횟수가 곱해진다.

```text
Gateway retry
  x Service retry
    x Client library retry
```

한 계층이 주된 retry 책임을 갖게 하고 나머지는 제한하거나 끈다. 짧은 transport retry와 업무 작업 재시도를 구분한다.

전체 request deadline을 context로 전달하면 안쪽 계층이 남은 시간보다 긴 retry를 시작하지 않게 할 수 있다.

## Retry Budget

정상 traffic에 비해 retry traffic이 일정 범위를 넘지 않게 budget을 둘 수 있다.

```text
retry ratio = retry attempts / original attempts
```

budget이 소진되면 즉시 실패하거나 queue로 전환해 downstream이 회복할 시간을 준다. retry 성공률이 낮아지는 순간에는 더 많은 retry보다 circuit breaker와 load shedding이 필요할 수 있다.

## Backpressure란 무엇일까?

producer가 consumer보다 빠르면 queue가 계속 자란다. Backpressure는 downstream이 처리 가능한 속도를 upstream에 전달하거나 강제로 제한하는 메커니즘이다.

```text
incoming rate > processing rate
  -> queue depth 증가
  -> waiting time 증가
  -> stale work 증가
  -> memory / storage pressure
```

단순 queue 추가는 burst를 흡수하지만 지속적인 capacity 부족을 해결하지 않는다.

## Worker Concurrency와 Prefetch

consumer가 한 번에 가져오는 message와 동시에 처리하는 작업 수를 제한한다.

* 낮으면 resource를 충분히 사용하지 못할 수 있다.
* 높으면 database, provider와 connection pool을 압박한다.
* 긴 작업이 섞이면 short task가 뒤에서 기다릴 수 있다.

workload 종류별 queue 또는 priority를 나누고, processing time과 downstream capacity를 기준으로 concurrency를 조절한다.

ack는 처리 완료 뒤에 수행한다. 처리 전에 ack하면 worker crash에서 message가 유실될 수 있다. 완료 뒤 ack하면 중복 전달 가능성이 있으므로 consumer write를 멱등하게 만든다.

## Queue Age를 보자

queue depth만으로 사용자 대기 시간을 알 수 없다. message 크기와 worker 수가 다르면 같은 depth의 의미도 달라진다.

oldest message age와 end-to-end processing latency를 함께 본다.

```text
enqueue time
  -> dequeue time
  -> processing finish time
```

오래된 작업이 더 이상 가치가 없다면 TTL과 cancellation 정책을 둔다. 예를 들어 최신 상태만 필요한 작업은 이전 message를 합치거나 덮어쓸 수 있다.

## Dead Letter Queue

반복 실패한 message를 main queue에 계속 돌리면 poison message가 처리량을 소모한다. 재시도 불가능하거나 정책을 모두 소진한 message는 DLQ로 이동한다.

DLQ에는 원 message와 함께 다음 정보를 남긴다.

* failure type
* attempt history
* schema version
* first와 last failure time
* source topic과 partition context
* correlation ID

DLQ는 쓰레기통이 아니다. alert, 원인 분류, 수정 뒤 replay와 폐기 절차가 있어야 한다.

## Load Shedding

queue와 resource가 위험 수준에 도달하면 중요도가 낮은 요청을 빠르게 거절해 핵심 기능을 보호할 수 있다.

* admission control
* per-client quota
* priority queue
* stale request drop
* optional feature degrade

늦게 실패하는 것보다 retry 가능 여부와 함께 빠르게 실패하는 것이 전체 안정성에 유리할 수 있다.

## 결론을 내려보자

Retry와 queue는 실패를 없애는 장치가 아니다.

* 재시도 가능한 오류와 영구 오류를 구분한다.
* side effect가 있는 요청은 멱등성을 먼저 만든다.
* exponential backoff, jitter와 전체 deadline을 함께 사용한다.
* 여러 계층의 retry가 곱해지지 않게 책임을 정한다.
* concurrency, queue age와 downstream capacity로 backpressure를 건다.
* DLQ와 load shedding까지 복구 정책에 포함한다.
