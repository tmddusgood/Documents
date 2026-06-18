---
description: Kubernetes를 Container 실행 도구가 아니라 Desired State를 유지하는 Control Plane으로 이해해보자
---

# Kubernetes & GitOps

Kubernetes의 가치는 YAML 파일의 수가 아니라 controller가 원하는 상태와 실제 상태의 차이를 지속적으로 줄인다는 데 있다. 이 운영 모델이 필요한지 판단하고, GitOps와 autoscaling을 연결하는 과정을 살펴본다.

## 목차

1. [ECS에서 EKS로 옮겨야 하는 순간](01-ecs-vs-eks.md)
2. [Argo CD로 배포 상태를 선언하기](02-argocd-gitops.md)
3. [HPA와 Karpenter의 서로 다른 확장 시간](03-hpa-and-karpenter.md)
