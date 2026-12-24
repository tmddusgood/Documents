---
description: EKS에서 동적 노드가 제때 반납되게 만든 컨트롤러와, 같은 ALB 뒤에서 트래픽을 안전하게 옮기고 자동 롤백 이슈를 잡은 기록입니다.
---

# Kubernetes와 트래픽 전환

ECS에서 운영하던 서비스를 EKS로 옮기고, 평소에는 고정 노드를 쓰다가 트래픽이 몰릴 때만 Karpenter로 노드를 더 띄우는 구조를 운영하며 겪은 일들을 모았습니다.

* [HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?](01-pod-deletion-cost-and-node-reclaim.md): `WhenEmpty` 설정은 그대로 둔 채 추가 노드에 뜬 파드가 먼저 내려가도록 `pod-deletion-cost` 컨트롤러를 만들어 붙인 이야기
* [ECS와 EKS를 같은 ALB 뒤에 두고 트래픽을 옮긴 방법](02-same-alb-weighted-cutover.md): DNS를 흔들지 않고 기존 ALB 리스너 가중치만으로 요청을 조금씩 넘기면서, `100%` 구간에서 달라지는 자동 롤백 조건을 조정한 과정
* [없는 경로 요청이 EKS 트래픽을 ECS로 되돌린 이유](03-unmapped-route-500-and-rollback.md): 서버는 멀쩡한데 외부 스캐너 요청 `317건` 때문에 자동 롤백이 발동했던 원인을 따라가고 응답 코드를 `404`로 정리한 기록
