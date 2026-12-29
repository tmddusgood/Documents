---
description: 여러 선언형 도구의 담당 범위 분리와 불변 digest 고정, 상용 VPC saved plan 확인과 콘솔 변경 드리프트 정리, GitHub Actions OIDC sub 형식 차이를 다룬 기록입니다.
---

# 3. GitOps 배포와 IaC, 인증

Terraform과 GitHub Actions, Argo CD, KEDA, 그리고 긴급 상황의 AWS 콘솔 조작이 한 인프라 위에서 서로 덮어쓰지 않도록 역할을 나누고 확인한 기록입니다.

1. **[Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](01-argocd-ownership-and-digest-pinning.md)**
   가변 태그와 `imagePullPolicy: Always`의 한계를 불변 `digest`로 막고, 플랫폼과 업무 서비스의 Argo CD 옵션 및 KEDA `/spec/replicas` 역할을 나눈 설계를 다룹니다.
2. **[운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](02-live-vpc-plan-and-terraform-drift.md)**
   상용 VPC 내 별도 `state`와 saved plan JSON 검사, `terraform refresh`만으로 콘솔 드리프트가 사라지지 않는 이유, 외부 참조 자동 삭제 실수와 삭제 차단 구분을 다룹니다.
3. **[GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](03-github-oidc-repository-subject.md)**
   저장소 이름 변경 뒤 발급된 숫자 ID 포함 `sub` 형식과 워크플로 `inputs.environment` 대 Job `environment:` 차이를 찾아 IAM 신뢰 정책을 고친 기록입니다.
