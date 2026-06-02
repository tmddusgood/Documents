---
description: 느리거나 실패한 Dependency로부터 자원을 보호하고 원인을 보존해보자
---

# Circuit Breaker를 실패 격리 장치로 사용하기

## Circuit Breaker가 해결하는 문제

downstream이 느려지면 caller의 thread와 connection이 응답을 기다린다. timeout까지 기다리는 요청이 계속 쌓이면 직접 장애가 없던 caller도 자원을 소진한다.

Circuit Breaker는 최근 호출 결과가 실패 조건을 넘었을 때 새 호출을 빠르게 거절해 자원을 보호한다.

```text
normal call
  -> failure / slow call 증가
  -> circuit open
  -> fail fast
  -> 제한된 probe
  -> recover 또는 reopen
```

## 상태 전이

### Closed

호출을 허용하고 결과를 sliding window에 기록한다.

### Open

downstream 호출을 막고 즉시 fallback 또는 오류를 반환한다.

### Half-Open

제한된 probe 호출만 허용해 회복 여부를 확인한다. 성공 조건을 만족하면 Closed로 돌아가고 실패하면 다시 Open된다.

Circuit Breaker는 downstream을 복구하지 않는다. caller가 실패한 dependency를 계속 압박하지 않도록 막을 뿐이다.

## Timeout과 Circuit Breaker의 순서

Circuit Breaker는 각 호출이 언제 실패했는지 알아야 한다. timeout이 없으면 느린 호출이 끝나지 않아 window에 결과가 쌓이지 않고 caller resource도 계속 점유된다.

```text
Time Limiter / Client Timeout
  -> Circuit Breaker가 slow 또는 failure 기록
  -> Retry 여부 판단
```

retry를 circuit breaker 안쪽에 둘지 바깥쪽에 둘지에 따라 통계 의미가 달라진다. 논리 요청 하나를 기록할지 각 시도를 기록할지 명시한다.

## Circuit의 단위

모든 external API를 하나의 circuit으로 묶으면 한 endpoint 장애가 다른 기능까지 막을 수 있다.

분리 기준은 다음과 같다.

* 독립적인 downstream service
* 서로 다른 latency와 failure 특성
* 별도 quota와 인증
* 기능별 fallback 가능성
* 서로 다른 중요도

너무 세밀하게 나누면 상태 수와 설정이 많아진다. 같은 failure domain과 recovery 정책을 공유하는 호출끼리 묶는다.

## Failure와 Slow Call

HTTP server error만 실패로 기록하면 timeout 직전까지 느린 요청이 누적되는 상황을 늦게 감지할 수 있다. slow call 기준을 함께 둘 수 있다.

반대로 사용자 validation error와 정상적인 not found까지 failure로 기록하면 circuit이 잘못 열린다. exception과 status를 업무 의미에 따라 분류한다.

```text
기록 대상 후보
  timeout
  connection failure
  retryable server error
  slow call

제외 대상 후보
  validation failure
  authentication failure
  expected business rejection
```

## 최소 Sample과 Sliding Window

traffic이 적은 endpoint에서 초기 실패 하나만으로 circuit이 열리면 불안정해질 수 있다. 평가를 시작할 최소 sample과 count-based 또는 time-based window를 정한다.

값을 선택할 때는 traffic, 요청 비용, 복구 시간과 허용 가능한 사용자 영향을 본다. 다른 서비스의 설정을 그대로 복사하지 않는다.

## Fallback 설계

fallback은 기능의 의미에 따라 다르다.

* cached data 반환
* 선택 기능 생략
* 비동기 queue로 전환
* retry 가능한 오류 반환
* 즉시 명시적 실패

오래된 데이터를 반환한다면 freshness와 degraded 상태를 응답에 드러낸다. 쓰기 요청을 성공처럼 응답하고 나중에 처리하려면 durable queue와 상태 조회 계약이 필요하다.

fallback 자체도 실패할 수 있으므로 단순하고 외부 의존성이 적어야 한다.

## 관측해야 할 것

* state transition
* permitted와 rejected call
* failure와 slow-call 분류
* fallback outcome
* half-open probe 결과
* downstream latency와 error
* retry attempt

Circuit Open 응답만 집계하면 근본 원인이 가려진다. Open 직전의 downstream signal을 함께 보존한다.

구조화 event 예시는 다음과 같다.

```json
{
  "eventType": "CIRCUIT_STATE_CHANGED",
  "dependency": "external-service",
  "from": "CLOSED",
  "to": "OPEN",
  "reason": "SLOW_CALL_RATE",
  "requestId": "correlation-id"
}
```

## Bulkhead와 함께 사용하기

Circuit Breaker가 열리기 전에도 느린 호출이 caller resource를 점유할 수 있다. dependency별 thread pool, semaphore와 connection pool로 동시 실행 수를 제한하는 Bulkhead를 함께 사용할 수 있다.

```text
Bulkhead
  -> 동시에 진행할 호출 수 제한

Circuit Breaker
  -> 최근 실패 상태에 따라 호출 허용 여부 결정
```

queue를 무제한으로 두면 bulkhead 밖에서 latency가 누적된다. queue와 wait timeout도 제한한다.

## Test 방법

Circuit Breaker는 정상 환경에서 동작이 보이지 않는다. controllable stub으로 failure mode를 만든다.

* connection 거절
* 응답 지연
* server error
* 부분 회복
* 간헐적 오류

확인할 내용은 다음과 같다.

```text
조건 충족 전 정상 호출
  -> state open
  -> fail-fast와 resource 보호
  -> half-open probe 제한
  -> 회복 후 close
  -> 재장애 시 reopen
```

fallback 응답이 SLO와 client retry에 어떻게 집계되는지도 확인한다.

## 결론을 내려보자

Circuit Breaker는 오류를 감추는 장치가 아니다.

* timeout으로 개별 호출의 끝을 먼저 정의한다.
* failure domain과 recovery 정책에 맞춰 circuit을 나눈다.
* 예상된 business error를 failure 통계에서 제외한다.
* fallback의 degraded 상태를 숨기지 않는다.
* state transition과 원래 downstream 원인을 함께 관측한다.
* Bulkhead와 제한된 queue로 열리기 전의 자원도 보호한다.

### 참고

* [Resilience4j CircuitBreaker](https://resilience4j.readme.io/docs/circuitbreaker)
