---
description: ReplicaSet 축소 정렬 순서와 Karpenter 노드 반납, 동일 ALB 가중치 전환, 겹치는 5분 집계와 자동 롤백, 배포 시 연결 종료 순서를 다룬 기록입니다.
---

# 1. Kubernetes와 트래픽 전환

ECS에서 돌아가던 서비스를 EKS로 옮기고, 상시 기본 노드와 Karpenter 추가 노드를 함께 운영하며 마주친 스케일링 및 트래픽 전환 기록입니다.

1. **[HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](01-pod-deletion-cost-and-node-reclaim.md)**
   `ReplicaSet`의 삭제 대상 정렬 순서와 `UID` 비교 때문에 추가 노드 파드가 남던 원인을 찾고, `pod-deletion-cost` 컨트롤러로 반납 순서를 맞춘 과정을 다룹니다.
2. **[ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](02-same-alb-weighted-cutover.md)**
   DNS 캐시와 지속 연결 지연을 피하려고 같은 ALB 리스너 가중치와 `TargetGroupBinding`으로 트래픽을 옮기면서 S3 원본 로그 기준 비교와 `100%` 구간 롤백 조건을 나눈 기록입니다.
3. **[없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](03-unmapped-route-500-and-rollback.md)**
   등록되지 않은 URL에 내려주던 `500` 응답이 `4분`씩 겹치는 두 번의 `5분` 집계에 동시에 잡혀 자동 롤백을 일으킨 원인과 `404` 변경 과정을 다룹니다.
4. **[ECS 배포 때마다 나던 5xx가 EKS 전환 뒤 사라진 이유](04-deploy-5xx-from-ecs-to-eks.md)**
   Cloud Map DNS 캐시와 `SIGTERM` 시차, ALB와 Netty 유휴 타임아웃 역전, `ClusterIP` Keep-Alive 연결 쏠림을 차례로 해결한 과정을 다룹니다.
