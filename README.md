---
description: Service Boundary부터 Runtime, Reliability와 AI Pipeline까지 Production System의 설계 원리를 연결해보자
---

# Engineering

software는 application code만으로 동작하지 않는다. request boundary, dependency failure, container runtime, deployment, scaling과 observability가 함께 system behavior를 만든다.

## Topics

* [Service Architecture](Engineering/service-architecture/README.md): service boundary, external integration과 gateway policy
* [Cloud Platform](Engineering/cloud-platform/README.md): ECS runtime, service discovery, private network와 rollout
* [Reliability Engineering](Engineering/reliability/README.md): load test, observability, SLO, deployment와 autoscaling
* [Distributed Systems](Engineering/distributed-systems/README.md): Kafka, retry, backpressure와 circuit breaker
* [Kubernetes & GitOps](Engineering/kubernetes/README.md): EKS decision, Argo CD, HPA와 Karpenter
* [AI Systems](Engineering/ai-systems/README.md): asynchronous LLM, RAG, Structured Outputs와 MLOps
* [Safe Refactoring](Engineering/safe-refactoring/README.md): characterization test, traffic parity와 strangler migration

## System을 하나의 흐름으로 보기

```mermaid
flowchart LR
    Client["Client"] --> Gateway["Gateway"]
    Gateway --> Service["Application Service"]
    Service --> Store["Database / Cache"]
    Service --> Queue["Kafka / Work Queue"]
    Queue --> Worker["Worker"]
    Service --> External["External API"]
    Worker --> External
    Runtime["Container Platform"] --> Service
    Runtime --> Worker
    Observe["Metric / Log / Trace"] --> Runtime
    Observe --> Service
    Observe --> Worker
```

각 화살표는 단순한 연결이 아니라 timeout, retry, ownership, security와 observability contract가 필요한 경계다. 글은 이 경계를 독립적으로 설명하면서도 전체 request lifecycle 안에서 연결한다.

## 문제에 따른 읽기 순서

| 문제 | 시작할 글 | 이어서 볼 글 |
| --- | --- | --- |
| service가 서로 강하게 결합됨 | [Service Architecture](Engineering/service-architecture/01-system-boundaries.md) | [Circuit Breaker](Engineering/distributed-systems/03-circuit-breaker.md), [Strangler Migration](Engineering/safe-refactoring/03-strangler-migration.md) |
| 외부 API 장애가 전체 요청으로 번짐 | [External Integration Boundary](Engineering/service-architecture/02-external-integration-boundary.md) | [Retry와 Backpressure](Engineering/distributed-systems/02-retry-and-backpressure.md), [SLO](Engineering/reliability/04-slo-error-budget.md) |
| container는 실행되지만 요청이 실패함 | [ECS Runtime](Engineering/cloud-platform/01-ecs-on-ec2-runtime.md) | [Service Discovery](Engineering/cloud-platform/02-service-discovery.md), [Private Network Routing](Engineering/cloud-platform/03-private-network-routing.md) |
| 부하에서 병목 위치가 불명확함 | [Load Test Strategy](Engineering/reliability/01-load-test-strategy.md) | [Bottleneck Diagnosis](Engineering/reliability/02-bottleneck-diagnosis.md), [JVM Observability](Engineering/reliability/03-jvm-container-observability.md) |
| 배포 직후 error가 증가함 | [Zero-downtime Deployment](Engineering/reliability/05-zero-downtime-deployment.md) | [CI/CD Rollout](Engineering/cloud-platform/04-cicd-and-rollout.md), [Autoscaling Control Loop](Engineering/reliability/06-autoscaling-control-loop.md) |
| 비동기 처리에서 유실과 중복이 걱정됨 | [Kafka Log Pipeline](Engineering/distributed-systems/01-kafka-log-pipeline.md) | [Retry와 Backpressure](Engineering/distributed-systems/02-retry-and-backpressure.md) |
| Kubernetes 전환 기준이 모호함 | [ECS vs EKS](Engineering/kubernetes/01-ecs-vs-eks.md) | [Argo CD](Engineering/kubernetes/02-argocd-gitops.md), [HPA와 Karpenter](Engineering/kubernetes/03-hpa-and-karpenter.md) |
| LLM output을 application이 신뢰하기 어려움 | [Structured Output Contract](Engineering/ai-systems/03-structured-output-contract.md) | [Async LLM Pipeline](Engineering/ai-systems/01-async-llm-pipeline.md), [MLOps Feedback Loop](Engineering/ai-systems/04-mlops-feedback-loop.md) |
| 레거시 교체 범위가 너무 큼 | [Characterization Test](Engineering/safe-refactoring/01-characterization-tests.md) | [Traffic Parity](Engineering/safe-refactoring/02-production-traffic-parity.md), [Strangler Migration](Engineering/safe-refactoring/03-strangler-migration.md) |

## 공통 설계 원칙

### Boundary를 먼저 정의한다

module 이름보다 input, output, owner와 failure contract를 먼저 정한다. boundary가 명확하면 implementation과 infrastructure를 바꿔도 영향 범위를 설명할 수 있다.

### Failure를 정상 경로처럼 설계한다

timeout, partial failure, duplicate와 stale data는 예외적인 사건이 아니다. retry budget, idempotency, fallback과 operator recovery를 success path와 함께 정의한다.

### Desired State와 Actual State를 비교한다

deployment, autoscaling과 GitOps는 한 번 실행되는 command가 아니라 반복되는 control loop다. target state, observation signal과 convergence behavior를 함께 본다.

### 평균보다 Distribution을 본다

latency, queue age와 resource usage의 평균은 tail behavior와 saturation을 숨길 수 있다. percentile, histogram, error category와 workload shape를 함께 해석한다.

### Contract를 실행 가능하게 만든다

API schema, characterization test, contract test, parity fixture와 SLO는 문서만으로 남기지 않는다. pipeline과 runtime에서 자동으로 검증할 수 있어야 한다.

### Rollback을 변경 전에 설계한다

binary만 되돌리는 것으로 충분한지, data와 event도 이전 implementation에서 읽을 수 있는지 확인한다. irreversible operation은 별도 migration과 forward recovery가 필요하다.

## 문서의 관점

각 글은 다음 질문을 반복한다.

* 어떤 boundary와 state를 다루는가?
* 정상 흐름과 실패 흐름은 어떻게 다른가?
* 어떤 metric으로 behavior를 관찰할 수 있는가?
* automation이 판단할 것과 operator가 판단할 것은 무엇인가?
* 변경을 어떻게 검증하고 되돌릴 수 있는가?

technology 이름은 바뀌어도 이 질문은 남는다. 특정 도구의 설정값보다 system behavior를 설명할 수 있는 model을 만드는 것이 목표다.
