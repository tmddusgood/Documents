---
description: Metric 감지부터 Task와 Instance 준비까지의 지연을 하나의 Control Loop로 살펴보자
---

# Autoscaling은 왜 늦게 반응할까?

## Autoscaling은 즉시 실행되는 함수가 아니다

traffic이 증가한 순간 새 capacity가 생기는 것은 아니다. metric 수집, alarm 평가, desired count 변경, scheduling과 startup이 순서대로 진행된다.

```mermaid
flowchart LR
    Traffic["Traffic Change"] --> Metric["Metric"]
    Metric --> Policy["Scaling Policy"]
    Policy --> Desired["Desired Capacity"]
    Desired --> Schedule["Scheduling"]
    Schedule --> Start["Startup"]
    Start --> Ready["Readiness"]
    Ready --> Capacity["Usable Capacity"]
```

이 전체 시간을 **scaling lag**로 본다. policy 반응만 빨라도 instance boot와 application warm-up이 길면 사용자 영향은 이미 발생할 수 있다.

## 좋은 Scaling Metric의 조건

Target tracking에 사용할 metric은 다음 성질이 필요하다.

* load가 늘면 metric도 예측 가능하게 증가한다.
* capacity를 늘리면 task당 metric이 감소한다.
* 충분히 빠르게 관측된다.
* noise가 지나치게 크지 않다.
* 사용자 부하와 직접적인 관계가 있다.

CPU utilization은 CPU-bound workload에 적합할 수 있다. 외부 I/O를 오래 기다리는 workload는 latency와 connection이 포화되어도 CPU가 낮을 수 있다.

대안 metric은 workload에 따라 다르다.

* request count per target
* active request per task
* queue depth per worker
* oldest message age
* concurrency utilization
* custom saturation signal

## Service Scaling과 Cluster Scaling

ECS on EC2에는 서로 다른 control loop가 있다.

```text
Application Auto Scaling
  metric -> ECS Service desired task

Capacity Provider Managed Scaling
  provisioning task -> ASG desired instance
```

Service가 task를 늘려도 cluster에 여유가 없으면 새 task는 기다린다. Capacity Provider가 instance를 늘린 뒤 ECS agent 등록과 task placement가 끝나야 실제 capacity가 된다.

두 loop의 상태를 함께 본다.

* service desired, running와 pending task
* capacity provider reservation
* ASG desired와 in-service instance
* instance ECS registration
* task readiness

## Cold Start를 시간 예산에 넣기

scale-out 시간에는 다음이 포함된다.

* metric scrape와 aggregation
* alarm evaluation
* scaling API 반영
* image pull
* instance 또는 task 시작
* application initialization
* health check 연속 성공
* load balancer 또는 discovery 등록

image가 크거나 node cache가 비어 있으면 pull 시간이 길어진다. startup에 외부 API와 큰 cache load를 포함하면 scaling lag가 더 커진다.

## Reactive Scaling만으로 부족한 경우

traffic 상승이 capacity 준비 시간보다 빠르면 reactive scaling은 항상 뒤따라간다.

다음 전략을 함께 사용할 수 있다.

### Minimum Capacity

평상시에도 예상 burst를 흡수할 여유 task와 instance를 유지한다.

### Scheduled Scaling

예측 가능한 이벤트와 시간대 전에 capacity를 준비한다.

### Predictive Signal

실제 요청보다 먼저 나타나는 queue, 예약 event 또는 upstream schedule을 사용한다.

### Admission Control

capacity를 넘는 요청을 무제한 queue에 쌓지 않고 rate limit, priority와 load shedding으로 보호한다.

autoscaling은 overload protection을 대신하지 않는다.

## Cooldown을 어떻게 볼까?

Cooldown은 이전 scaling action이 metric에 반영되기 전에 추가 행동이 반복되는 것을 줄인다.

너무 길면 빠른 traffic 증가를 따라가지 못하고, 너무 짧으면 startup 중인 capacity를 보지 못해 과도하게 확장할 수 있다.

scale-out과 scale-in은 대칭일 필요가 없다.

* scale-out은 availability를 위해 빠르게
* scale-in은 traffic 안정과 connection drain을 확인하며 보수적으로

AWS target tracking도 일반적으로 availability를 우선해 scale-out과 scale-in을 다르게 다룬다.

## 여러 Policy가 있을 때

CPU와 request metric을 동시에 사용하면 어느 하나가 scale-out을 요구할 때 확장될 수 있다. scale-in은 활성 policy들이 안전하다고 판단해야 하므로 더 보수적으로 동작할 수 있다.

policy가 많을수록 안전해지는 것은 아니다. 서로 다른 metric이 어떤 workload를 보호하는지 문서화하고 scaling event에서 실제 원인을 확인한다.

## Scale-in이 더 위험한 이유

capacity를 줄이는 순간 진행 중인 요청과 connection을 옮겨야 한다.

* task deregistration과 graceful shutdown
* message consumer lease
* long-running request
* availability zone 분산
* instance draining
* deployment와 scale-in 충돌

최소 capacity와 disruption 조건을 정하고, 배포 중에는 scale-in을 제한할 수 있다.

## Autoscaling Test

단순히 task 수가 늘었는지만 확인하지 않는다.

```text
baseline
  -> traffic ramp 또는 spike
  -> metric 변화
  -> scaling decision
  -> task / instance 생성
  -> readiness
  -> latency와 error 회복
  -> traffic 감소
  -> safe scale-in
```

각 전환의 timestamp를 남기면 scaling lag의 대부분이 metric, scheduling, compute와 application 중 어디에서 발생했는지 알 수 있다.

테스트 종료 후에도 idle capacity가 정상적으로 줄고, task 분포와 target health가 유지되는지 확인한다.

## 결론을 내려보자

Autoscaling은 하나의 설정이 아니라 여러 control loop의 합이다.

* workload와 비례하고 capacity 증가에 반응하는 metric을 선택한다.
* task scaling과 instance scaling을 분리해 관측한다.
* startup과 readiness까지 전체 scaling lag에 포함한다.
* 빠른 burst에는 spare, scheduled scaling과 admission control을 함께 사용한다.
* scale-in은 draining과 topology를 고려해 보수적으로 수행한다.
* test에서 decision부터 사용자 지표 회복까지 시간을 연결한다.

### 참고

* [Amazon ECS Service Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-autoscaling-targettracking.html)
* [Amazon ECS Cluster Auto Scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html)
