---
description: AWS와 Kubernetes 위에서 백엔드 API와 데이터 인프라를 운영하며 겪은 트래픽 전환, 장애 격리, GitOps 배포, 데이터베이스와 네트워크 트러블슈팅 기록입니다.
---

# 엔지니어링 운영 기록

AWS와 Kubernetes 환경에서 백엔드 API 클러스터와 로그 파이프라인, 데이터 저장소를 운영하며 마주친 문제들을 기록하고 있습니다.

문서나 설정 가이드를 요약하기보다는 실제 운영 지표에서 본 이상 징후와 틀렸던 초기 가설에서 출발해, 왜 그런 현상이 일어났는지 내부 동작 원리를 확인하고 어떤 타협점을 골랐는지를 남깁니다.

> **목차**
> 1. 다루는 시스템 구조
> 2. 주제별로 먼저 읽어 보기 좋은 글
> 3. 카테고리별 전체 글 목록

## 1. 다루는 시스템 구조

글에 등장하는 백엔드 서비스들은 크게 네 가지 역할의 애플리케이션과 주변 데이터 인프라로 이루어져 있습니다.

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

*외부 HTTP 요청은 기존 외부 ALB와 공용 API Gateway를 거쳐 세 업무 API와 Kafka 브로커로 나뉘며, 클러스터 배포와 스케일링은 GitOps 도구와 내부 Prometheus가 담당합니다.*

* **공용 API Gateway**: 외부 HTTP 요청의 진입점이자 서킷 브레이커, 클라이언트 이벤트 로그의 Kafka 발행 역할을 맡습니다.
* **코어 API / 비즈니스 API / 콘텐츠 API**: 각각 주력 조회와 상태 처리, 외부 제휴 연동 및 비동기 메시지 처리, 정적 콘텐츠 제공을 담당합니다.
* **인프라 및 모니터링**: 기존 ECS에서 같은 ALB 뒤의 EKS(KEDA, Karpenter, Argo CD)로 옮겨 운영하고 있으며, AWS 자원은 Terraform으로, 데이터 저장소는 MySQL(RDS)과 단일 호스트 다중 프로세스 Valkey, S3 스냅샷 버킷으로 구성되어 있습니다.

## 2. 주제별로 먼저 읽어 보기 좋은 글

어디서부터 읽을지 고민된다면 관심 있는 운영 주제에 따라 아래 글부터 시작해 보시기를 권합니다.

* **클러스터 전환과 트래픽 제어**: [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](Engineering/kubernetes-and-traffic/02-same-alb-weighted-cutover.md)에서 시작해 스캐너 롤백과 배포 `5xx` 제거까지 순서대로 이어 읽을 수 있습니다.
* **비동기 서버 격리와 메트릭 설계**: [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](Engineering/isolation-and-observability/01-gateway-kafka-log-isolation.md)과 [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 수집 시차](Engineering/isolation-and-observability/02-prometheus-federation-and-scale-down-slo.md)에서 장애 전파 차단 구조를 다룹니다.
* **선언형 배포와 IaC 운영**: [Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](Engineering/gitops-and-iac/01-argocd-ownership-and-digest-pinning.md)에서 다섯 도구의 경계와 불변 `digest` 기준을 정리합니다.
* **DB 잠금, 캐시 격리, 클라우드 비용**: [MySQL CHECK 제약과 LOCK=NONE 온라인 DDL이 각각 쓰기를 멈추게 한 이유](Engineering/database-and-network/01-mysql-ddl-lock-and-disk-io.md)와 [EC2 한 대에 Valkey 네 프로세스를 띄워 인증 키와 캐시를 분리한 방법](Engineering/database-and-network/04-valkey-multi-process-isolation.md)에서 스토리지와 커널 수준 동작을 다룹니다.

## 3. 카테고리별 전체 글 목록

### 3-1. [Kubernetes와 트래픽 전환](Engineering/kubernetes-and-traffic/README.md)

1. [HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](Engineering/kubernetes-and-traffic/01-pod-deletion-cost-and-node-reclaim.md)
2. [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](Engineering/kubernetes-and-traffic/02-same-alb-weighted-cutover.md)
3. [없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](Engineering/kubernetes-and-traffic/03-unmapped-route-500-and-rollback.md)
4. [ECS 배포 때마다 나던 5xx가 EKS 전환 뒤 사라진 이유](Engineering/kubernetes-and-traffic/04-deploy-5xx-from-ecs-to-eks.md)

### 3-2. [장애 격리와 관측, 부하 검증](Engineering/isolation-and-observability/README.md)

1. [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](Engineering/isolation-and-observability/01-gateway-kafka-log-isolation.md)
2. [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 수집 시차](Engineering/isolation-and-observability/02-prometheus-federation-and-scale-down-slo.md)
3. [파드가 여러 개일 때 평균 응답 시간과 개별 p95 평균이 틀리는 이유](Engineering/isolation-and-observability/03-multi-pod-latency-histogram-buckets.md)
4. [같은 피크에서 배포 테스트의 p95가 더 낮았는데도 실패로 처리한 이유](Engineering/isolation-and-observability/04-aborted-rollout-load-test-p95-illusion.md)

### 3-3. [GitOps 배포와 IaC, 인증](Engineering/gitops-and-iac/README.md)

1. [Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](Engineering/gitops-and-iac/01-argocd-ownership-and-digest-pinning.md)
2. [운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](Engineering/gitops-and-iac/02-live-vpc-plan-and-terraform-drift.md)
3. [GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](Engineering/gitops-and-iac/03-github-oidc-repository-subject.md)

### 3-4. [데이터베이스와 네트워크 운영](Engineering/database-and-network/README.md)

1. [MySQL CHECK 제약과 LOCK=NONE 온라인 DDL이 각각 쓰기를 멈추게 한 이유](Engineering/database-and-network/01-mysql-ddl-lock-and-disk-io.md)
2. [운영 DB에 남은 NULL을 읽지 못한 배포와 단계적 스키마 변경](Engineering/database-and-network/02-nullable-rollout-and-phased-migration.md)
3. [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 스위치오버 뒤 남은 옛 연결](Engineering/database-and-network/03-rds-downsizing-and-stale-pool.md)
4. [EC2 한 대에 Valkey 네 프로세스를 띄워 인증 키와 캐시를 분리한 방법](Engineering/database-and-network/04-valkey-multi-process-isolation.md)
5. [S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유](Engineering/database-and-network/05-s3-snapshot-restore-and-nat-routing.md)
