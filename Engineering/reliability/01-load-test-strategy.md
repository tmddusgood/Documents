---
description: API를 많이 호출하는 테스트에서 실제 workload와 병목을 검증하는 실험으로 확장해보자
---

# 부하 테스트는 RPS를 올리는 일이 아니다

## 먼저 무엇을 증명할지 정하자

부하 테스트의 결과를 "어디까지 버텼다"로만 남기면 다음 변경에서 재사용하기 어렵다. 같은 endpoint도 사용자 상태와 데이터에 따라 전혀 다른 자원을 사용한다.

예를 들어 같은 API도 기존 entity를 조회하거나 새 state를 생성할 수 있다. URL은 같지만 database read와 write 비율, lock과 외부 호출이 달라진다.

테스트 전에 목표를 분리한다.

| 목표 | 확인할 내용 |
| --- | --- |
| Capacity | 현재 구성에서 허용 가능한 workload 범위 |
| Bottleneck | 어느 자원이 먼저 포화되는가 |
| Regression | 변경 전후 성능과 오류가 나빠지지 않았는가 |
| Resilience | 의존성 지연과 실패에서 복구하는가 |
| Scaling | 부하 변화에 capacity가 제때 반응하는가 |
| Soak | 장시간 실행에서 누수와 누적 지연이 없는가 |

한 번의 실행으로 모든 목표를 검증하려 하면 원인을 해석하기 어렵다.

## Traffic Model부터 만들기

실제 workload는 endpoint 목록이 아니라 사용자 행동의 조합이다.

```text
session 시작
  -> 인증
  -> read model 조회
  -> 상태 변경
  -> 외부 dependency 호출
```

각 행동에 대해 다음을 정한다.

* 실행 빈도와 순서
* 기존 state와 신규 state 비중
* 읽기와 쓰기 비중
* think time
* 동일 logical key의 반복 여부
* 외부 API 호출 여부
* cache hit와 miss 조건

production access log를 사용할 수 있다면 개인정보를 제거한 뒤 route별 분포와 시간대 패턴을 추출한다. 사용할 수 없다면 제품 흐름과 가설을 명시한 synthetic model을 만든다.

## Open Model과 Closed Model

Closed model은 virtual user가 이전 요청을 끝낸 뒤 다음 요청을 보낸다. 시스템이 느려지면 자연스럽게 새 요청 속도도 낮아진다.

Open model은 응답 속도와 관계없이 정해진 arrival rate로 요청을 보낸다. 실제 외부 유입이 일정하게 들어오는 상황을 재현하기에 적합하다.

```text
Closed Model
  user -> response 대기 -> think -> next request

Open Model
  scheduler -> planned arrival rate로 request 생성
```

둘 중 하나가 항상 옳은 것은 아니다. 사용자가 응답을 기다린 뒤 행동하는 흐름과 외부 system이 일정한 속도로 event를 보내는 흐름은 서로 다른 model이 필요하다.

## Test Data가 부하를 결정한다

같은 body를 반복하면 cache와 unique constraint 때문에 기대한 경로를 타지 않을 수 있다.

데이터를 다음 범주로 나눈다.

* 반복 사용 가능한 read fixture
* 한 번만 사용할 수 있는 write fixture
* 고유 key가 필요한 command fixture
* 이미 처리된 idempotency fixture
* 오류를 만들기 위한 invalid fixture

테스트 시작 전에 fixture 수와 소비 속도를 계산하고, 실행 중 depletion을 metric으로 기록한다. 데이터가 떨어진 뒤의 validation error를 시스템 capacity 실패로 오해하지 않도록 한다.

## 외부 의존성을 어떻게 다룰까?

실제 외부 API를 부하 테스트에 그대로 포함하면 대상 시스템의 한도, 비용과 실제 side effect가 결과를 지배할 수 있다.

테스트 목적에 따라 분리한다.

### Application Capacity Test

외부 API를 controllable mock으로 바꾸고 내부 application과 database 병목에 집중한다.

### Integration Test

제한된 traffic으로 실제 계약, TLS, signature와 timeout을 확인한다.

### Resilience Test

mock이 latency, timeout, rate limit, malformed response와 server error를 의도적으로 반환하게 한다.

항상 성공하는 mock은 정상 경로 처리량만 보여준다. retry와 circuit breaker를 검증하려면 실패 mode를 제어할 수 있어야 한다.

## 실험 단계를 나누자

부하는 작은 단계부터 올린다.

```text
smoke
  -> baseline
  -> steady state
  -> ramp
  -> breakpoint 탐색
  -> soak
  -> recovery 확인
```

### Smoke

script, 인증, fixture와 metric 수집이 정상인지 확인한다. 이 단계가 실패하면 더 큰 부하는 의미가 없다.

### Baseline

낮고 안정적인 부하에서 정상 latency와 resource 사용량을 기록한다. 이후 실험의 비교점이 된다.

### Ramp

한 번에 크게 올리지 않고 구간별로 증가시킨다. 처음으로 error, queue와 saturation이 함께 변하는 지점을 찾는다.

### Breakpoint

성공 기준을 처음 벗어난 구간 주변을 다시 좁혀 실행한다. 단순 최대 요청량보다 어떤 자원이 먼저 한계에 닿는지가 중요하다.

### Soak

허용 가능한 부하를 오래 유지해 memory leak, connection leak, queue accumulation과 cache 변화가 있는지 본다.

### Recovery

부하를 내린 뒤 latency, queue, thread와 database connection이 baseline으로 돌아오는지 확인한다.

## 한 번에 하나만 바꾸기

instance type, task 수, JVM option과 query를 한꺼번에 바꾸면 무엇이 결과를 바꿨는지 알 수 없다.

```text
baseline
  -> 가설 하나 선택
  -> 변경 하나 적용
  -> 같은 workload로 재실행
  -> 차이와 부작용 기록
```

실험에는 source revision, image digest, infrastructure configuration, fixture version, load script version과 관측 window를 함께 남긴다.

## 평균만 보면 안 되는 이유

평균 latency는 느린 일부 요청을 숨길 수 있다. tail percentile, error rate와 throughput을 함께 본다.

application metric만으로도 부족하다.

* load generator의 dropped iteration과 connection error
* gateway response status와 fallback
* service별 latency와 active request
* JVM heap, GC와 thread
* database CPU, connection, lock과 slow query
* container CPU, memory와 network
* external mock latency와 오류

부하 generator 자체가 포화되면 대상 system이 아니라 generator capacity를 측정하게 된다.

## Threshold는 테스트의 계약이다

k6 threshold 같은 기준은 실행 뒤 사람이 그래프를 보고 결정하는 일을 줄인다.

```javascript
export const options = {
  thresholds: {
    http_req_failed: ["rate < allowed_error_rate"],
    http_req_duration: ["p(tail) < latency_budget"],
    business_success: ["rate > required_success_rate"],
  },
};
```

HTTP status만으로 성공을 판정하지 않는다. 응답 body가 업무 성공을 의미하는지 custom metric으로 확인한다.

## 결과 문서에 남길 것

좋은 결과 문서는 다음 질문에 답한다.

* 어떤 workload를 왜 선택했는가
* 무엇을 고정했고 무엇을 바꾸었는가
* 성공과 중단 기준은 무엇인가
* 가장 먼저 포화된 계층은 어디인가
* 증거 metric은 무엇인가
* 무효 run과 그 이유는 무엇인가
* 다음 실험은 무엇인가

성공한 run만 남기면 실험 설계의 함정을 반복한다. fixture depletion, generator 포화와 관측 누락으로 무효가 된 run도 별도로 기록한다.

## 결론을 내려보자

부하 테스트는 큰 숫자를 만드는 작업이 아니다.

* 사용자 행동과 데이터 상태로 workload를 모델링한다.
* 외부 의존성을 목적에 맞게 격리한다.
* 단계적으로 부하를 올리고 recovery까지 확인한다.
* 변경 하나와 가설 하나를 같은 조건에서 비교한다.
* application, runtime, database와 generator를 함께 관측한다.
* 성공한 실행과 무효 실행을 모두 증거로 남긴다.

### 참고

* [Grafana k6 Scenarios](https://grafana.com/docs/k6/latest/using-k6/scenarios/)
* [Grafana k6 Thresholds](https://grafana.com/docs/k6/latest/using-k6/thresholds/)
