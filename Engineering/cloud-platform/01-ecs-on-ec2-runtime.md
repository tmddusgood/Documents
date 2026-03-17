---
description: ECS Service와 Capacity Provider, Auto Scaling Group의 역할을 계층별로 살펴보자
---

# ECS on EC2의 실행 계층 이해하기

## ECS에 배포한다는 것은 무엇일까?

ECS on EC2에서 애플리케이션 하나를 실행하려면 여러 리소스가 함께 동작한다.

```mermaid
flowchart TB
    Image["Container Image"] --> TaskDef["Task Definition"]
    TaskDef --> Service["ECS Service"]
    Service --> Scheduler["ECS Scheduler"]
    Scheduler --> Capacity["Capacity Provider"]
    Capacity --> ASG["Auto Scaling Group"]
    ASG --> Template["Launch Template"]
    Template --> Instance["EC2 Container Instances"]
    Scheduler --> Task["ECS Tasks"]
    Task --> Target["Load Balancer Target"]
```

각 계층은 서로 다른 질문에 답한다.

| 계층 | 질문 |
| --- | --- |
| Image | 어떤 application binary를 실행하는가 |
| Task Definition | container가 어떤 CPU, memory, port, secret과 health check를 사용하는가 |
| ECS Service | task를 몇 개 유지하고 어떻게 배포하는가 |
| Scheduler | task를 어느 container instance에 배치하는가 |
| Capacity Provider | task 수요를 EC2 capacity와 어떻게 연결하는가 |
| Auto Scaling Group | EC2 instance를 어떤 범위와 정책으로 유지하는가 |
| Launch Template | instance가 어떤 image, network와 IAM 설정으로 시작하는가 |

장애를 진단할 때도 어느 계층이 원하는 상태에 도달하지 못했는지 먼저 나눈다.

## Task Scaling과 Instance Scaling은 다르다

ECS Service의 desired count를 늘리는 것은 task 수요를 늘리는 일이다. 실행할 EC2 자원이 부족하면 task는 배치되지 못한다.

```text
Service Autoscaling
  -> desired task 증가
  -> scheduler가 placement 시도
  -> capacity 부족
  -> Capacity Provider가 ASG 확장
  -> EC2 시작과 ECS 등록
  -> task placement
```

따라서 application metric에 반응하는 task scaling과 cluster capacity를 늘리는 instance scaling을 분리해 관측해야 한다.

* desired task가 늘었는가
* pending 또는 provisioning task가 있는가
* Capacity Provider reservation이 변했는가
* ASG가 새 instance를 요청했는가
* instance가 ECS cluster에 등록되었는가
* 새 instance에 task가 배치되었는가

중간 단계가 느리거나 실패하면 autoscaling 설정은 존재하지만 사용자 요청을 받을 capacity는 제때 늘지 않는다.

## Spare Capacity가 필요한 이유

새 task를 먼저 띄운 뒤 기존 task를 내리는 rolling deployment에는 여유 capacity가 필요하다. cluster가 이미 가득 찬 상태라면 새 task는 placement되지 않고 deployment가 멈출 수 있다.

여유는 CPU와 memory만으로 판단하지 않는다.

* task가 요구하는 CPU와 memory
* host port 충돌
* `awsvpc` task가 사용할 ENI와 IP
* availability zone별 subnet IP
* instance attribute와 architecture
* placement constraint
* daemon 형태의 sidecar 또는 agent 자원

resource reservation metric은 낮은데 task가 배치되지 않는다면 ENI, port와 constraint를 확인해야 한다.

## Capacity Provider의 역할

Auto Scaling Group Capacity Provider는 ECS task 수요와 ASG capacity를 연결한다. managed scaling을 사용하면 ECS가 provisioning task를 기준으로 필요한 instance 수를 추정하고 ASG scaling policy를 관리한다.

Capacity Provider strategy는 workload가 어느 capacity pool을 사용할지 정한다.

```text
general workload -> general capacity provider
memory workload  -> memory capacity provider
batch workload   -> spot capacity provider
```

서로 다른 최소 자원 요구사항을 하나의 ASG에 섞으면 작은 instance가 큰 task를 실행하지 못해 provisioning 상태가 지속될 수 있다. workload shape가 크게 다르면 capacity pool을 나누는 편이 명확하다.

## Placement는 자동 재균형을 의미하지 않는다

spread strategy를 설정하면 새 task를 배치할 때 availability zone이나 instance 기준으로 분산을 시도한다. 이미 실행 중인 task를 지속적으로 다시 옮겨 균형을 맞추는 것과는 다르다.

instance 교체나 capacity 변화 뒤 task가 한쪽에 몰릴 수 있으므로 다음을 확인한다.

* deployment 완료 후 실제 task 분포
* zone별 healthy target 수
* instance draining 상태
* service rebalance 기능과 적용 조건
* task 중단 시 재배치 영향

분산 설정이 있다는 사실보다 배포 후 결과가 원하는 topology인지 검증하는 절차가 중요하다.

## Health Check는 여러 층에 있다

ECS 환경에서는 health가 하나가 아니다.

| Health | 확인 대상 |
| --- | --- |
| Container health | process와 application 내부 상태 |
| ECS task state | scheduler가 보는 task 생명주기 |
| Load balancer target health | 외부 traffic을 받을 수 있는가 |
| Service deployment state | 새 revision이 안정 상태에 도달했는가 |
| Synthetic smoke | 실제 요청 경로가 동작하는가 |

process가 떠 있다고 database와 downstream 호출까지 가능한 것은 아니다. 반대로 모든 외부 의존성을 health endpoint에 넣으면 일시적인 downstream 장애가 전체 task 교체로 이어질 수 있다.

startup, liveness, readiness의 의미를 나누고 ECS container health와 load balancer health에 어떤 endpoint를 사용할지 명시한다.

## Task Definition을 immutable revision으로 다루기

Task Definition은 image, resource, environment, secret reference와 health check를 묶은 실행 계약이다. 변경할 때마다 새 revision을 등록하고 ECS Service가 해당 revision을 사용하게 한다.

image tag만 덮어쓰는 방식은 같은 revision이 서로 다른 binary를 가리킬 수 있어 rollback과 감사가 어렵다. build 결과의 digest를 확인하고 Task Definition에는 digest가 고정된 image URI를 사용하는 편이 안전하다.

```text
source commit
  -> image build
  -> registry push
  -> digest 확인
  -> 새 task definition revision
  -> service rollout
```

## IaC 경계를 어떻게 나눌까?

변경 주기가 다른 리소스를 하나의 Terraform state에 모두 넣으면 application 배포가 network 변경과 결합될 수 있다.

일반적으로 다음과 같이 경계를 검토할 수 있다.

* network와 shared load balancer
* cluster와 capacity provider
* service와 task definition baseline
* database와 shared middleware
* observability

image rollout까지 Terraform으로 할지, 별도 deployment workflow로 할지는 팀의 운영 방식에 따라 다르다. 어떤 방식을 택하든 image digest, task definition revision과 실행 주체를 추적할 수 있어야 한다.

## 결론을 내려보자

ECS on EC2의 핵심은 container 실행이 아니라 여러 제어 계층을 일관되게 연결하는 것이다.

* Task Definition은 실행 계약을 정의한다.
* ECS Service는 task와 deployment 상태를 유지한다.
* Capacity Provider는 task 수요를 instance capacity와 연결한다.
* ASG와 Launch Template은 실제 compute를 제공한다.
* placement, ENI와 subnet IP도 capacity의 일부다.
* health와 smoke는 서로 다른 실패 범위를 검증한다.

### 참고

* [Amazon ECS capacity providers for EC2 workloads](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/asg-capacity-providers.html)
* [Amazon ECS cluster auto scaling](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/cluster-auto-scaling.html)
