---
description: AWS와 Kubernetes 위에서 서비스를 운영하며 직접 겪은 트래픽 이관, 장애 격리, GitOps 배포, DB와 네트워크 트러블슈팅 기록입니다.
---

# 엔지니어링 운영 기록

AWS와 Kubernetes 환경에서 백엔드 API와 로그 파이프라인을 운영하며 부딪혔던 문제들을 기록하고 있습니다.

공식 문서에 나온 개념을 다시 정리하기보다는, 실제 운영 환경에서 마주친 이상한 지표나 실패 로그에서 출발해 어떻게 원인을 좁혔고 왜 지금의 구조를 택했는지를 적었습니다. 해결하고 난 뒤에도 여전히 남아 있는 한계나 타협한 지점도 숨기지 않고 함께 남깁니다.

## 다루는 시스템 구조

글에서 다루는 서비스들은 대체로 아래 흐름 위에서 움직입니다.

```mermaid
flowchart LR
    Client["클라이언트"] --> ALB["외부 ALB"]
    ALB --> GW["공용 API Gateway"]
    GW --> API["내부 백엔드 API"]
    GW --> Kafka["Kafka 브로커"]
    API --> DB["MySQL(RDS) / Valkey"]
    GitOps["GitHub Actions / Argo CD / Terraform"] --> EKS["EKS(KEDA / Karpenter)"]
    EKS --> GW
    EKS --> API
    Prom["내부 및 공용 Prometheus"] --> EKS
```

* [Kubernetes와 트래픽 전환](Engineering/kubernetes-and-traffic/README.md): 스케일 인 뒤에도 반납되지 않던 Karpenter 노드 정리, 같은 ALB 뒤에서 가중치로 진행한 ECS에서 EKS로의 트래픽 이관, 없는 URL 요청 때문에 자동 롤백이 터졌던 일
* [장애 격리와 관측, 부하 검증](Engineering/isolation-and-observability/README.md): 공용 Gateway 안에 Kafka 로그 발행을 합치면서 겪은 격리와 배포 충돌, 오토스케일링용 Prometheus 분리와 KEDA 축소 시 SLO 시차 문제, 여러 파드의 `p95` 합산과 부하 테스트 착시
* [GitOps 배포와 IaC, 인증](Engineering/gitops-and-iac/README.md): Argo CD와 Terraform이 서로의 설정을 덮어쓰지 않게 경계를 나눈 기준, 저장소 이름을 바꾼 뒤 막혀 버린 GitHub OIDC 인증 복구
* [데이터베이스와 네트워크 운영](Engineering/database-and-network/README.md): MySQL `LOCK=NONE` 온라인 DDL인데도 커넥션 풀이 꽉 찬 이유, 운영 DB의 `NULL` 행과 부딪힌 배포 복구, 평균 CPU 5%인 RDS 축소와 Valkey 멀티 프로세스 격리, S3 스냅샷 복원이 부른 NAT 데이터 요금 추적

## 궁금한 상황부터 골라 읽기

| 이런 상황을 겪고 있다면 | 읽어 볼 글 |
| --- | --- |
| 파드는 줄었는데 Karpenter가 띄운 EC2가 안 내려감 | [HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](Engineering/kubernetes-and-traffic/01-pod-deletion-cost-and-node-reclaim.md) |
| DNS 전환 없이 운영 트래픽을 새 클러스터로 조금씩 넘기고 싶음 | [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](Engineering/kubernetes-and-traffic/02-same-alb-weighted-cutover.md) |
| 서버는 멀쩡한데 외부 스캐너 요청 때문에 `5xx` 알람이나 롤백이 터짐 | [없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](Engineering/kubernetes-and-traffic/03-unmapped-route-500-and-rollback.md) |
| WebFlux Gateway 안에서 Kafka로 직접 쏘다가 일반 API까지 영향을 받음 | [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](Engineering/isolation-and-observability/01-gateway-kafka-log-isolation.md) |
| Grafana 무거운 쿼리가 오토스케일링까지 멈추게 하거나 축소 때마다 수집 실패가 뜸 | [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 SLO 수집 시차 해결](Engineering/isolation-and-observability/02-prometheus-federation-and-scale-down-slo.md) |
| 롤링 배포 중 돌린 부하 테스트의 `p95`가 평소보다 오히려 더 낮게 나옴 | [여러 파드의 p95를 합산하는 방법과 중단된 부하 테스트의 착시](Engineering/isolation-and-observability/03-histogram-buckets-and-load-test-pitfalls.md) |
| 운영 중인 VPC에 새 EKS를 올리거나 콘솔 긴급 조치 뒤 Terraform이 꼬임 | [Argo CD와 Terraform이 서로 덮어쓰지 않게 경계를 나눈 기준](Engineering/gitops-and-iac/01-argocd-ownership-and-terraform-boundaries.md) |
| GitHub 저장소 이름을 바꿨더니 AWS OIDC AssumeRole이 거절됨 | [GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](Engineering/gitops-and-iac/02-github-oidc-repository-subject.md) |
| `LOCK=NONE`으로 인덱스를 건드렸는데 애플리케이션 HikariCP 풀이 고갈됨 | [MySQL CHECK 제약 대기와 LOCK=NONE인데도 HikariCP 풀이 꽉 찬 이유](Engineering/database-and-network/01-mysql-ddl-lock-and-disk-io.md) |
| 개발 서버에서 잘 되던 코드가 운영 DB의 옛 `NULL` 데이터를 만나 `500`을 냄 | [운영 DB에 남은 NULL을 읽지 못한 배포와 단계적 스키마 변경](Engineering/database-and-network/02-nullable-rollout-and-phased-migration.md) |
| CPU가 남는 RDS를 줄이려는데 메모리까지 반토막 나는 게 걸림 | [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 Valkey 멀티 프로세스 분리](Engineering/database-and-network/03-rds-memory-sizing-and-valkey-isolation.md) |
| 같은 리전 S3에서 백업을 읽어 왔는데 NAT Gateway 처리량이 급증함 | [S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유](Engineering/database-and-network/04-s3-snapshot-restore-and-nat-routing.md) |
