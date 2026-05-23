---
description: JVM 내부 지표와 Container 제한을 같은 시간축에서 읽어 병목을 구분해보자
---

# JVM과 Container 지표를 함께 읽기

## Heap이 여유로운데 왜 OOMKill이 발생할까?

JVM heap은 process memory의 일부다. container runtime은 heap뿐 아니라 metaspace, thread stack, direct buffer, JIT code cache, native library와 memory-mapped file을 포함한 전체 사용량을 제한한다.

```text
Container Memory
  = Java Heap
  + Metaspace
  + Thread Stacks
  + Direct Buffers
  + Code Cache
  + Native Libraries
  + Other Native Memory
```

따라서 `heap used < heap max`만 보고 container memory가 안전하다고 판단할 수 없다.

## 세 가지 Memory View

### JVM View

* heap used, committed와 max
* young, old generation
* metaspace와 code cache
* direct buffer pool
* allocation rate
* GC pause와 collection rate

### Process View

* resident set size
* virtual memory
* process CPU
* file descriptor
* thread count

### Container View

* memory current와 limit
* working set
* OOM event
* CPU usage와 throttling
* network와 filesystem

세 view를 같은 dashboard row에 배치하면 heap 밖의 증가를 빠르게 찾을 수 있다.

## Heap 그래프는 어떻게 읽을까?

정상적인 heap은 allocation으로 올라가고 GC 뒤 내려가는 톱니 형태를 보일 수 있다. 중요한 것은 GC 뒤의 baseline이다.

```text
allocation 증가
  -> young GC
  -> 일부 object 생존
  -> old generation 이동
  -> major GC
```

다음 패턴을 구분한다.

| 패턴 | 가능한 해석 |
| --- | --- |
| GC 뒤 baseline 안정 | 정상적인 allocation과 회수 |
| GC 뒤 baseline 지속 상승 | leak 또는 장기 생존 object 증가 |
| pause 증가와 throughput 감소 | GC pressure 가능성 |
| heap 안정, container memory 상승 | off-heap 또는 native memory 확인 |
| allocation rate 급증 | request path object 생성 증가 |

짧은 test에서는 old generation 누적이 드러나지 않을 수 있으므로 soak test가 필요하다.

## GC Pause와 Request Latency 연결하기

GC metric만 보면 사용자 영향을 알 수 없다. pause 시점과 tail latency, active request를 같은 시간축에서 비교한다.

```text
GC pause 발생
  -> application thread 정지 또는 영향
  -> in-flight request 대기
  -> tail latency 변화
```

모든 latency spike가 GC 때문은 아니다. database wait, connection pool과 CPU throttling이 동시에 변했는지 확인한다.

## CPU도 여러 관점이 있다

* host CPU utilization
* container CPU usage
* process CPU usage
* cgroup throttled time
* JVM thread별 CPU

container에 CPU limit이 있으면 host에 여유가 있어도 throttling될 수 있다. 평균 CPU가 낮아도 짧은 burst와 throttling이 tail latency를 만들 수 있다.

CPU가 높을 때는 다음을 구분한다.

* 실제 업무 계산
* serialization과 compression
* GC
* logging
* retry storm
* busy loop
* encryption

profile 없이 CPU 증설만 하면 원인을 숨길 수 있다.

## Thread는 개수보다 상태가 중요하다

thread count가 많다는 사실만으로 문제를 뜻하지 않는다.

* runnable
* blocked
* waiting
* timed waiting

blocked thread가 증가하면 lock contention을 확인한다. waiting thread가 많으면 connection pool, queue와 external I/O를 본다. reactive application이라도 event loop를 block하는 코드가 있으면 적은 thread에서 전체 처리량이 급격히 떨어질 수 있다.

executor metric에는 active, queued와 rejected task를 포함한다. queue가 무제한이면 오류 대신 latency와 memory가 계속 늘 수 있다.

## Connection Pool을 함께 보자

HTTP client와 database pool은 concurrency를 제한하는 queue다.

```text
request
  -> worker thread
  -> connection acquire
  -> remote operation
  -> connection release
```

remote latency가 늘면 connection 점유 시간이 길어지고 pool wait가 증가한다. pool size를 키우면 application 대기는 줄 수 있지만 database나 external system의 부하가 더 커질 수 있다.

관측할 항목은 다음과 같다.

* active, idle와 pending connection
* acquisition latency와 timeout
* remote operation latency
* connection 생성과 폐기
* retry attempt

## Histogram을 사용하는 이유

request latency의 평균과 maximum만으로 분포를 알 수 없다. Histogram은 observation을 bucket에 누적해 tail quantile과 SLO 구간 비율을 계산할 수 있게 한다.

classic histogram을 사용한다면 bucket 경계가 실제 latency budget을 표현하도록 선택한다. 너무 많은 bucket과 label 조합은 시계열 수를 크게 늘린다. 지원 환경에서는 Prometheus native histogram도 검토할 수 있다.

## Cardinality를 통제하자

metric label에는 값의 종류가 제한된 dimension만 사용한다.

사용하기 좋은 label:

```text
service
route
method
status class
outcome
exception type
```

피해야 할 label:

```text
request ID
user ID
raw URL
error message
token
client IP
```

고유값은 log와 trace field로 남기고 metric은 집계 가능한 dimension으로 유지한다.

## Dashboard를 계층별로 구성하기

하나의 dashboard에서 다음 순서로 내려간다.

```text
User Signal
  request rate / error / latency

Application
  route / executor / connection pool

JVM
  heap / GC / thread / buffer

Container
  CPU / memory / throttling / restart

Dependency
  database / cache / external API
```

overview에서 이상 시간을 찾고 detail dashboard에서 원인을 좁힌다. 모든 metric을 한 화면에 넣는 것보다 질문별 dashboard를 나누는 편이 낫다.

## 결론을 내려보자

JVM application의 병목은 heap 그래프 하나로 설명할 수 없다.

* heap, process와 container memory를 분리한다.
* GC pause를 request tail latency와 같은 시간에 본다.
* CPU usage와 cgroup throttling을 구분한다.
* thread 상태, executor queue와 connection pool을 함께 본다.
* histogram으로 분포를 관측하고 label cardinality를 통제한다.

### 참고

* [Spring Boot Actuator Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
* [Prometheus Histograms and Summaries](https://prometheus.io/docs/practices/histograms/)
