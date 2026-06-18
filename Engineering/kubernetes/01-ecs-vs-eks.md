---
description: 기능 목록이 아니라 운영 제어 지점과 조직의 복잡도를 기준으로 ECS와 EKS를 비교해보자
---

# ECS에서 EKS로 옮겨야 하는 순간

## Kubernetes가 필요하다는 말은 무엇일까?

ECS와 Kubernetes 모두 container를 배포하고 확장할 수 있다. "Kubernetes가 더 강력하다"는 문장만으로 전환 비용을 정당화할 수는 없다.

비교해야 할 것은 기능의 유무보다 **운영 제어 지점이 어디에 모이는가**다.

```text
ECS 중심 운영
  ECS Service
  + Task Definition
  + ASG / Capacity Provider
  + ALB / Target Group
  + CloudWatch
  + deployment workflow와 script

Kubernetes 중심 운영
  Deployment / StatefulSet
  + Service / Ingress
  + Probe / PDB
  + HPA
  + node autoscaler
  + controller와 addon
```

ECS는 AWS resource의 조합으로 운영한다. Kubernetes는 workload resource와 controller 중심으로 운영한다. 어느 쪽이 단순한지는 workload와 팀의 요구에 따라 달라진다.

## Imperative Orchestration과 Reconciliation

workflow와 shell script는 실행 시점에 상태를 조회하고 순서대로 변경한다.

```text
describe
  -> 조건 판단
  -> update
  -> wait
  -> smoke
```

Kubernetes controller는 desired state와 actual state를 반복 비교해 차이를 줄인다.

```text
Desired State
  <-> Controller Reconciliation
  <-> Actual State
```

script가 나쁘고 controller가 항상 좋은 것은 아니다. 단발성 migration과 복잡한 외부 조율은 script나 workflow가 더 명확할 수 있다. 반복되는 workload 상태 유지가 script에 계속 쌓일 때 controller model의 가치가 커진다.

## 전환 신호

다음 요구가 여러 서비스에서 반복되면 Kubernetes를 검토할 수 있다.

* 서비스마다 다른 rollout과 probe 정책
* workload별 독립적인 resource와 autoscaling
* node pool과 workload placement 분리
* 선언적인 secret과 configuration 배포
* namespace 기반 격리와 quota
* 공통 sidecar, policy와 admission control
* GitOps 기반 drift 감지
* batch, cron과 long-running worker의 통합 운영
* 여러 환경의 동일한 workload contract

한두 서비스의 단순 web workload라면 ECS가 더 적은 운영 표면을 제공할 수 있다.

## ECS에서 이미 작은 Platform을 만들고 있는가

다음 로직을 service별 script가 반복해서 구현하고 있다면 자체 control plane이 자라고 있다는 신호다.

* image digest 조회
* task definition 복제와 revision 등록
* service stable 대기
* health와 smoke 검사
* 실패 시 rollback
* capacity와 placement 확인
* config 변경 후 강제 rollout
* traffic switch

Kubernetes로 옮긴다고 이 로직이 사라지는 것은 아니다. 반복되는 부분이 Deployment, Probe, Service, HPA와 controller의 표준 동작으로 이동한다.

## EKS가 새로 가져오는 복잡도

전환은 복잡도의 제거가 아니라 교환이다.

* cluster version과 upgrade
* node group과 AMI lifecycle
* VPC CNI와 Pod IP
* CoreDNS
* ingress 또는 AWS Load Balancer Controller
* CSI driver
* secret integration
* metrics와 logging addon
* RBAC와 service account IAM
* admission policy

이 구성 요소의 owner와 upgrade 절차가 없다면 ECS보다 더 어려운 시스템이 될 수 있다.

## 비용을 어떻게 비교할까?

control plane 요금과 EC2 비용만 비교해서는 부족하다.

* 운영 인력과 학습 비용
* addon upgrade와 장애 대응
* resource packing 효율
* deployment 실패와 복구 시간
* 환경 복제 시간
* platform script 유지보수
* 보안과 policy 일관성

현재 불편이 실제 비용인지, 새로운 도구를 배우고 싶은 욕구인지 구분한다.

## Workload 특성별 판단

| 특성 | ECS가 자연스러운 경우 | Kubernetes 가치가 커지는 경우 |
| --- | --- | --- |
| 서비스 수 | 적고 변화가 느림 | 많고 독립 변경이 잦음 |
| 배포 | 공통 rolling으로 충분 | workload별 전략과 policy 필요 |
| 확장 | 단순 CPU·request 기반 | custom metric과 node pool 조합 |
| 실행 유형 | web service 중심 | web, worker, job, cron 혼합 |
| 조직 | AWS 운영 중심의 소규모 팀 | 공통 platform을 운영할 owner 존재 |
| 이식성 | AWS resource 직접 사용이 자연스러움 | workload contract 표준화가 중요 |

표는 결론이 아니라 논의 시작점이다.

## Migration은 Big Bang이 아니어야 한다

기존 service를 한 번에 모두 옮기면 application, network와 platform 문제를 구분하기 어렵다.

단계를 나눈다.

```text
cluster와 addon baseline
  -> stateless service 한 개
  -> internal discovery와 secret
  -> ingress와 limited traffic
  -> smoke와 rollback
  -> observability
  -> autoscaling
  -> 다음 workload
```

같은 image와 external contract를 유지해 runtime 차이만 비교한다. 기존 ECS 경로를 rollback target으로 남기고 traffic switch를 독립 단계로 둔다.

## 성공 기준

전환의 성공을 "Pod가 Running"으로 정의하지 않는다.

* 기존 기능과 API contract 유지
* rollout과 rollback 검증
* request, log, metric와 trace 연속성
* secret과 IAM 최소 권한
* node failure와 disruption 대응
* load와 scaling behavior 검증
* operator runbook과 ownership
* 비용과 운영 제어 지점 비교

## 결론을 내려보자

EKS 전환 시점은 서비스 수 하나로 결정되지 않는다.

* 현재 운영 절차가 어디에 분산되어 있는지 본다.
* 반복되는 imperative script를 controller로 옮길 가치가 있는지 확인한다.
* Kubernetes가 새로 가져올 addon과 upgrade 책임을 계산한다.
* workload 다양성, 조직 ownership과 policy 요구를 함께 본다.
* migration과 traffic switch를 단계적으로 검증한다.

### 참고

* [Kubernetes Workload Management](https://kubernetes.io/docs/concepts/workloads/controllers/)
* [Kubernetes Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
