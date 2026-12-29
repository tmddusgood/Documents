---
description: 선언형 컨트롤러들의 조정 루프 경계와 불변 digest 고정, 상용 VPC saved plan 검증과 콘솔 변경 드리프트 정리, GitHub Actions OIDC sub 클레임 원리를 다룬 기록입니다.
---

# GitOps 배포와 IaC, 인증

Terraform과 GitHub Actions, Argo CD, KEDA, 그리고 긴급 상황의 AWS 콘솔 조작이 한 인프라 위에서 충돌하지 않도록 소유 경계와 검증 절차를 정리한 기록입니다.

* [Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](01-argocd-ownership-and-digest-pinning.md): 가변 태그와 `imagePullPolicy: Always`의 한계를 불변 `digest`로 막고, 플랫폼과 워크로드 Argo CD 정책 및 KEDA `/spec/replicas` 소유권을 나눈 설계
* [운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](02-live-vpc-plan-and-terraform-drift.md): 상용 VPC 내 독립 state와 saved plan JSON 전수 검증, `terraform refresh`만으로 콘솔 드리프트가 사라지지 않는 원리, 외부 참조 자동 삭제 장애와 소비자 보호 구분
* [GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유](03-github-oidc-repository-subject.md): 저장소 이름 변경 뒤 발급된 숫자 ID 포함 `sub` 형식과 워크플로 `inputs.environment` 대 Job `environment:` 바인딩 차이를 추적해 IAM 신뢰 정책을 보강한 기록
