---
description: HPA의 Pod 확장과 Karpenter의 Node 공급을 하나의 시간축에서 연결해보자
---

# HPA와 Karpenter의 서로 다른 확장 시간

## Pod가 늘면 Node도 바로 늘어날까?

HPA와 Karpenter는 같은 autoscaler가 아니다.

* HPA는 Deployment 같은 workload의 desired replica를 조정한다.
* Karpenter는 scheduling되지 못한 Pod의 요구사항을 보고 Node를 공급한다.

```mermaid
flowchart LR
    Metric["Workload Metric"] --> HPA["HPA"]
    HPA --> Replica["Desired Pods"]
    Replica --> Scheduler["Kubernetes Scheduler"]
    Scheduler --> Pending["Unschedulable Pods"]
    Pending --> Karpenter["Karpenter"]
    Karpenter --> Node["NodeClaim / Node"]
    Node --> Ready["Ready Pods"]
```

cluster에 여유가 있으면 새 Pod가 기존 Node에 바로 배치된다. 여유가 없을 때만 Node provisioning이 추가된다.

## Resource Request가 계약이다

Scheduler와 HPA는 container resource request를 중요하게 사용한다.

CPU utilization 기반 HPA에서 utilization은 현재 usage를 request와 비교한 값이다. request가 실제 사용량과 크게 다르면 scaling 판단도 왜곡된다.

```text
request가 지나치게 큼
  -> scheduling 밀도 감소
  -> utilization이 낮게 보일 수 있음

request가 지나치게 작음
  -> node overcommit
  -> utilization이 높게 보임
  -> throttling과 불안정 가능
```

limit은 보호 경계이고 request는 scheduling과 capacity planning 계약이다. 부하 테스트와 관측을 통해 조정한다.

## HPA Metric 선택

CPU-bound workload에는 CPU가 유용할 수 있다. I/O wait가 큰 workload는 CPU가 낮은데도 connection과 latency가 포화될 수 있다.

custom 또는 external metric을 검토한다.

* request per ready Pod
* active request
* queue depth per worker
* oldest message age
* concurrency utilization
* domain backlog

metric은 load에 비례하고 replica가 늘면 Pod당 값이 줄어드는 성질을 가져야 한다.

## HPA는 주기적인 Control Loop다

HPA controller는 metric을 연속적으로 즉시 처리하는 것이 아니라 주기적으로 조회해 desired replica를 계산한다.

개념적으로 다음 비율을 사용한다.

```text
desired replicas
  = current replicas
  x current metric / target metric
```

missing metric과 아직 Ready가 아닌 Pod는 계산에 영향을 준다. JVM startup의 높은 CPU가 잘못된 scaling을 만들지 않도록 startup과 readiness를 정확히 설정한다.

scale-up과 scale-down behavior에는 stabilization과 변화 속도 제한을 둘 수 있다. traffic noise에 따라 replica 수가 계속 흔들리는 flapping을 줄인다.

## Karpenter가 보는 것

Karpenter는 unschedulable Pod의 다음 요구를 모아 적합한 Node를 선택한다.

* CPU와 memory request
* architecture와 operating system
* availability zone
* taint와 toleration
* node affinity
* topology spread
* accelerator
* capacity type

NodePool은 허용할 범위를 정의하고 EC2NodeClass 같은 provider-specific resource가 subnet, security group, image와 IAM 설정을 연결한다.

제약이 너무 좁으면 사용할 instance가 없어 Pod가 pending 상태로 남는다. 너무 넓으면 예상하지 않은 가격·architecture와 topology가 선택될 수 있다.

## 전체 Scaling Lag

Pod와 Node가 필요한 경우의 시간은 다음 단계로 나뉜다.

```text
metric 수집
  -> HPA decision
  -> Pod 생성
  -> scheduling 실패
  -> Node provisioning
  -> Node bootstrap
  -> image pull
  -> application startup
  -> readiness
```

어느 단계가 긴지 event와 timestamp로 측정한다. HPA가 빠르게 replica를 늘렸다는 사실만으로 사용자 latency가 회복된 것은 아니다.

## Business Workload 전용 NodePool

resource shape와 중요도가 다른 workload는 별도 NodePool로 나눌 수 있다.

```text
general NodePool
  -> gateway, lightweight service

compute NodePool
  -> CPU-heavy worker

accelerator NodePool
  -> model inference
```

label, taint와 toleration으로 placement를 통제한다. 하지만 pool을 너무 많이 나누면 idle capacity와 운영 복잡도가 늘어난다. 실패 domain과 resource shape가 실제로 다른 경우에만 분리한다.

## Disruption과 Consolidation

Karpenter는 비효율적인 Node를 교체하거나 consolidation할 수 있다. 비용 최적화가 workload disruption으로 이어지지 않게 다음을 맞춘다.

* PodDisruptionBudget
* termination grace period
* workload replica와 zone 분산
* do-not-disrupt가 필요한 작업
* batch checkpoint와 retry
* NodePool disruption budget

PDB는 모든 종류의 장애를 막지 않으며 rolling update 자체의 availability를 대신 설계해주지도 않는다. controller별 disruption 의미를 확인한다.

## DaemonSet과 System Overhead

새 Node에는 logging, monitoring와 network agent 같은 DaemonSet이 함께 배치된다. Pod request 합계만으로 Node 크기를 계산하면 system reserved와 DaemonSet 자원을 놓칠 수 있다.

Karpenter가 선택한 Node에서 실제 allocatable과 workload request 차이를 관측하고 NodePool limit을 설정한다.

## 테스트 시나리오

```text
baseline ready capacity 확인
  -> workload ramp
  -> HPA desired replica 변화
  -> pending Pod 발생 여부
  -> Karpenter NodeClaim 생성
  -> Node Ready와 Pod scheduling
  -> application readiness
  -> latency와 error 회복
  -> traffic 감소
  -> safe consolidation
```

Node provisioning이 필요한 cold path와 기존 Node 여유를 사용하는 warm path를 따로 측정한다.

## 결론을 내려보자

HPA와 Karpenter는 서로 다른 계층의 control loop다.

* HPA는 workload replica를 조정한다.
* Karpenter는 unschedulable Pod를 위한 Node를 공급한다.
* resource request가 두 계층을 연결하는 핵심 계약이다.
* startup과 readiness가 scaling metric과 usable capacity를 결정한다.
* NodePool constraint와 disruption policy를 함께 설계한다.
* cold path의 전체 scaling lag와 회복 시점을 검증한다.

### 참고

* [Kubernetes Horizontal Pod Autoscaling](https://kubernetes.io/docs/concepts/workloads/autoscaling/horizontal-pod-autoscale/)
* [Karpenter NodePools](https://karpenter.sh/docs/concepts/nodepools/)
* [Karpenter Disruption](https://karpenter.sh/docs/concepts/disruption/)
