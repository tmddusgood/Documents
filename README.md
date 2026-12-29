---
description: AWS와 Kubernetes 위에서 백엔드 API와 데이터 인프라를 운영하며 겪은 트래픽 전환, 장애 격리, 선언형 배포, 스토리지와 네트워크 트러블슈팅 기록입니다.
---

# 엔지니어링 운영 기록

AWS와 Kubernetes 환경에서 백엔드 API 클러스터와 로그 파이프라인, 데이터 저장소를 운영하며 마주친 문제들을 기록하고 있습니다.

문서나 설정 가이드를 요약하기보다는 실제 운영 지표의 이상 징후와 틀렸던 초기 가설에서 출발해, 각 기술이 내부에서 왜 그렇게 동작했는지 확인하고 어떤 타협점을 선택했는지를 남깁니다.

## 다루는 시스템 지형

기록에 등장하는 백엔드 워크로드는 크게 네 가지 역할의 서비스와 주변 데이터 인프라로 이루어져 있습니다.

```mermaid
flowchart LR
    Client["클라이언트"] --> ALB["외부 ALB"]
    ALB --> GW["공용 API Gateway"]
    GW --> API["코어 / 비즈니스 / 콘텐츠 API"]
    GW --> Kafka["Kafka 브로커"]
    API --> DB["MySQL(RDS) / Valkey"]
    GitOps["GitHub Actions / Argo CD / Terraform"] --> EKS["EKS (KEDA / Karpenter)"]
    Prom["내부 및 외부 공용 Prometheus"] --> EKS
```

* **공용 API Gateway**: 외부 HTTP 요청의 단일 진입점이자 서킷 브레이커, 클라이언트 이벤트 로그의 Kafka 발행 경계를 맡습니다.
* **코어 API / 비즈니스 API / 콘텐츠 API**: 각각 주력 조회와 상태 처리, 외부 제휴 연동 및 비동기 메시지 소비, 정적 콘텐츠 제공을 담당합니다.
* **인프라 및 관측 계층**: 기존 ECS에서 같은 ALB 뒤의 EKS(KEDA, Karpenter, Argo CD)로 전환해 운영하고 있으며, AWS 자원은 Terraform으로, 데이터 계층은 MySQL(RDS)과 단일 호스트 다중 프로세스 Valkey, S3 스냅샷 저장소로 구성되어 있습니다.

## 카테고리별 글 목록

### [Kubernetes와 트래픽 전환](Engineering/kubernetes-and-traffic/README.md)
* [HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](Engineering/kubernetes-and-traffic/01-pod-deletion-cost-and-node-reclaim.md)
* [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](Engineering/kubernetes-and-traffic/02-same-alb-weighted-cutover.md)
* [없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](Engineering/kubernetes-and-traffic/03-unmapped-route-500-and-rollback.md)
* [ECS 배포 때마다 나던 5xx가 EKS 전환 뒤 사라진 이유](Engineering/kubernetes-and-traffic/04-deploy-5xx-from-ecs-to-eks.md)

### [장애 격리와 관측, 부하 검증](Engineering/isolation-and-observability/README.md)
* [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](Engineering/isolation-and-observability/01-gateway-kafka-log-isolation.md)
* [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 수집 시차](Engineering/isolation-and-observability/02-prometheus-federation-and-scale-down-slo.md)
* [파드가 여러 개일 때 평균 응답 시간과 개별 p95 평균이 틀리는 이유](Engineering/isolation-and-observability/03-multi-pod-latency-histogram-buckets.md)
* [같은 피크에서 배포 시험의 p95가 더 낮았는데도 실패로 처리한 이유](Engineering/isolation-and-observability/04-aborted-rollout-load-test-p95-illusion.md)

### [GitOps 배포와 IaC, 인증](Engineering/gitops-and-iac/README.md)
* [Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](Engineering/gitops-and-iac/01-argocd-ownership-and-digest-pinning.md)
* [운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](Engineering/gitops-and-iac/02-live-vpc-plan-and-terraform-drift.md)
* [GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](Engineering/gitops-and-iac/03-github-oidc-repository-subject.md)

### [데이터베이스와 네트워크 운영](Engineering/database-and-network/README.md)
* [MySQL CHECK 제약과 LOCK=NONE 온라인 DDL이 각각 쓰기를 멈추게 한 이유](Engineering/database-and-network/01-mysql-ddl-lock-and-disk-io.md)
* [운영 DB에 남은 NULL을 읽지 못한 배포와 단계적 스키마 변경](Engineering/database-and-network/02-nullable-rollout-and-phased-migration.md)
* [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 스위치오버 뒤 남은 옛 연결](Engineering/database-and-network/03-rds-downsizing-and-stale-pool.md)
* [EC2 한 대에 Valkey 네 프로세스를 띄워 인증 키와 캐시를 분리한 방법](Engineering/database-and-network/04-valkey-multi-process-isolation.md)
* [S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유](Engineering/database-and-network/05-s3-snapshot-restore-and-nat-routing.md)
