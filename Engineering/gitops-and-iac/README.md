---
description: Argo CD와 Terraform이 같은 자원을 두고 다투지 않게 소유권을 나눈 기준과, GitHub OIDC 인증 실패를 푼 기록입니다.
---

# GitOps 배포와 IaC, 인증

Terraform, GitHub Actions, Argo CD, 그리고 장애 시 급하게 조작하는 AWS 콘솔까지 여러 주체가 하나의 인프라를 건드릴 때 서로 덮어쓰지 않도록 정리한 기준입니다.

* [Argo CD와 Terraform이 서로 덮어쓰지 않게 경계를 나눈 기준](01-argocd-ownership-and-terraform-boundaries.md): 이미지 `digest` 고정과 리소스 소유권 분리, 운영 중인 VPC에 첫 EKS를 올릴 때의 plan 검증, 콘솔 긴급 변경 뒤 코드 상태를 맞추는 규칙
* [GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](02-github-oidc-repository-subject.md): 저장소 이름을 바꾼 뒤 달라진 OIDC `sub` 클레임 형식과 GitHub Environment 설정에 대한 오해를 찾아 IAM 신뢰 정책을 고친 기록
