---
description: ReplicaSet 축소 정렬 규칙과 Karpenter 노드 회수, 동일 ALB 가중치 전환, 슬라이딩 윈도우 롤백 조건과 배포 시 소켓 드레이닝 원리를 다룬 기록입니다.
---

# Kubernetes와 트래픽 전환

ECS에서 돌아가던 상용 워크로드를 EKS로 옮기고, 상시 기본 노드와 Karpenter 탄력 노드를 함께 운영하며 마주친 스케일링 및 네트워크 전환 기록입니다.

* [HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](01-pod-deletion-cost-and-node-reclaim.md): `ReplicaSet`의 축소 대상 정렬 순서와 `UID` 타이브레이커 때문에 추가 노드 파드가 남던 원인을 찾고, `pod-deletion-cost` 컨트롤러로 회수 순서를 맞춘 과정
* [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](02-same-alb-weighted-cutover.md): DNS TTL 캐시 지연을 피하려고 동일 ALB 리스너 가중치와 `TargetGroupBinding`으로 전환하면서 S3 원본 로그 기준 관측과 `100%` 구간 롤백 분기를 설계한 기록
* [없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](03-unmapped-route-500-and-rollback.md): 경로 미매핑에 부여했던 전용 `500` 응답이 `4분` 겹치는 두 개의 `5분` 평가 창에 복제 반영되어 자동 복귀를 일으킨 원인과 `404` 경계 수정
* [ECS 배포 때마다 나던 5xx가 EKS 전환 뒤 사라진 이유](04-deploy-5xx-from-ecs-to-eks.md): Cloud Map DNS 캐시와 `SIGTERM` 경합, ALB와 Netty 유휴 타임아웃 역전, `ClusterIP` Keep-Alive 연결 재사용 편중을 차례로 해소한 원리 정리
