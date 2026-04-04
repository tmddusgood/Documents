---
description: 오류가 증가한 순간의 신호를 계층별로 맞춰 실제 병목을 좁혀보자
---

# 병목은 어느 계층에 있었을까?

## 가장 높은 CPU가 병목일까?

부하 테스트에서 CPU가 높게 보이면 instance를 키우기 쉽다. 하지만 CPU는 원인일 수도 있고 다른 병목을 기다리는 동안 나타난 결과일 수도 있다.

병목은 **요청 처리량을 더 이상 늘리지 못하게 하는 가장 제한적인 자원 또는 대기 지점**이다. 단일 snapshot보다 traffic 증가에 따라 어떤 신호가 먼저 변했는지 본다.

## 시간축을 먼저 맞추기

각 시스템의 metric과 log가 같은 timezone과 clock을 사용해야 한다.

```text
load stage change
  -> latency 변화
  -> error 시작
  -> circuit state 변화
  -> resource saturation
```

그래프마다 조회 window가 다르면 원인과 결과의 순서를 뒤집어 볼 수 있다. test runner가 stage 전환 event를 log와 metric으로 남기면 상관관계를 찾기 쉽다.

## RED와 USE를 함께 사용하기

요청 관점에는 RED를 사용한다.

* Rate: 요청량
* Errors: 실패량과 유형
* Duration: latency 분포

자원 관점에는 USE를 사용한다.

* Utilization: 자원이 사용 중인 비율
* Saturation: 처리하지 못하고 대기하는 작업
* Errors: 자원 계층의 실패

CPU utilization만 보고 saturation을 보지 않으면 run queue와 throttling을 놓칠 수 있다. database connection 사용률만 보고 acquisition wait를 보지 않으면 실제 대기 시간을 알 수 없다.

## 계층별로 무엇을 볼까?

### Load Generator

* planned request와 실제 발생 request 차이
* dropped iteration
* local CPU와 memory
* socket과 connection error
* network bandwidth

generator가 계획한 부하를 만들지 못하면 대상 system의 capacity 결론을 내릴 수 없다.

### Gateway와 Load Balancer

* route별 request와 status
* upstream connect와 response time
* target health
* timeout과 circuit breaker fallback
* rejected connection

Gateway의 5xx가 실제 downstream 5xx인지 Gateway가 만든 fallback인지 구분한다.

### Application

* endpoint와 outcome별 latency
* active request와 queue
* executor active, queued, rejected task
* HTTP client connection pool
* database connection acquisition
* cache hit와 miss

전체 평균 대신 service와 route별로 나눈다. 동적 사용자 ID나 raw path를 metric label로 사용하지 않는다.

### JVM

* heap used와 committed
* allocation rate
* GC pause와 frequency
* live thread와 blocked thread
* class loading과 JIT
* process CPU와 container CPU

heap 사용량이 높다는 사실만으로 memory 부족을 의미하지 않는다. GC 뒤 baseline이 계속 상승하는지, pause가 request latency와 겹치는지 확인한다.

### Database

* CPU와 I/O latency
* active connection과 connection wait
* lock wait와 deadlock
* slow query와 rows examined
* buffer/cache hit
* transaction duration

application connection pool이 가득 찬 것은 database가 느려서일 수도 있고 pool 크기가 workload에 맞지 않아서일 수도 있다. 양쪽 metric을 같은 시간에 본다.

### External Dependency

* 호출 수와 latency
* timeout 종류
* retry attempt
* rate limit
* circuit state
* mock의 의도한 delay와 실제 응답

외부 지연이 thread나 connection을 얼마나 오래 점유하는지 확인한다.

## Error Shape가 원인을 알려준다

오류 status 하나로 묶지 말고 발생 위치와 유형을 나눈다.

```text
connect timeout
read timeout
connection pool timeout
database acquisition timeout
circuit breaker open
validation failure
duplicate key
load generator reset
```

부하가 올라갈 때 가장 먼저 증가한 오류가 직접적인 병목 후보다. 이후 오류는 연쇄 반응일 수 있다.

## Circuit Breaker Open은 원인일까?

Circuit Breaker가 open되어 요청을 차단한 것은 보호 동작이다. 근본 원인은 그 전에 발생한 slow call과 failure다.

```text
downstream latency 상승
  -> caller connection 점유
  -> slow / failure 비율 증가
  -> circuit open
  -> 빠른 fallback 증가
```

open 시점만 보면 circuit breaker가 장애를 만들었다고 오해할 수 있다. state transition 전의 downstream latency와 error를 본다.

## 가설을 표로 만들기

실행 전에 병목 후보와 기대 신호를 적는다.

| 가설 | 부하 시 기대 신호 | 반증 신호 |
| --- | --- | --- |
| Application CPU | CPU와 run queue 상승, 처리량 정체 | CPU 여유, 다른 wait 급증 |
| JVM GC | allocation과 pause가 tail latency와 동행 | pause 안정, latency만 상승 |
| DB connection | acquisition wait와 active connection 포화 | pool 여유, query latency 안정 |
| DB query | query latency와 I/O 또는 lock 상승 | database 지표 안정 |
| External API | upstream latency와 timeout 선행 | mock과 client latency 안정 |
| Generator | dropped request와 local saturation | generator 여유 |

가설이 없으면 dashboard의 가장 눈에 띄는 그래프를 원인으로 선택하게 된다.

## 평균의 함정

여러 instance의 CPU 평균은 한 instance만 과부하인 상황을 숨긴다. service average와 instance별 max를 함께 본다. latency도 평균뿐 아니라 tail과 분포를 확인한다.

짧은 spike는 긴 scrape interval에서 사라질 수 있다. 필요한 해상도를 얻되 수집 비용과 cardinality를 통제한다.

## 개선 뒤 무엇을 확인할까?

병목을 이동시키는 것도 개선일 수 있다. database query를 최적화한 뒤 application CPU가 새 병목이 될 수 있다.

같은 workload로 다시 실행해 다음을 비교한다.

* 성공 처리량
* tail latency
* error shape
* 포화 시작 지점
* resource efficiency
* recovery 시간
* 새로 나타난 병목

단순히 최대 처리량이 늘었는지만 보지 않는다. 오류를 늦게 발견하도록 timeout을 늘린 것은 개선이 아니다.

## 결론을 내려보자

병목 진단은 높은 metric 하나를 찾는 일이 아니다.

* load stage와 모든 관측 신호의 시간을 맞춘다.
* RED와 USE로 요청과 자원을 함께 본다.
* generator부터 downstream까지 계층을 빠짐없이 확인한다.
* circuit breaker 같은 보호 동작과 근본 원인을 구분한다.
* 가설과 반증 신호를 실행 전에 적는다.
* 개선 뒤 같은 workload로 병목 이동까지 확인한다.
