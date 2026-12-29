---
description: 고정된 Access Key 대신 전자서명된 일회용 JWT로 권한을 받는 OIDC 인증 원리를 짚고, 저장소 이름 변경 뒤 달라진 sub 클레임 형식과 Job environment 설정 차이를 정리한 기록입니다.
---

# GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유

인프라 코드를 운영하다 보면 초기에 좁은 용도로 지었던 GitHub 저장소가 점점 여러 환경의 배포까지 맡게 되면서, 뒤늦게 실제 역할에 맞게 저장소 이름을 바꾸는 일이 생깁니다. 보통 이럴 때는 코드와 워크플로 파일 안에 적혀 있는 옛 저장소 이름만 빠짐없이 찾아 고쳐 주면 별일 없이 넘어갈 거라 생각하기 쉽습니다.

실제로 중앙 인프라 저장소의 이름을 바꾸고 폴더 구조를 정리하면서 Argo CD 매니페스트의 `repoURL`, 배포 PR 생성 스크립트의 대상 저장소, 예약 스케줄러의 기본 변수까지 코드 안의 옛 이름은 `git grep`으로 모두 찾아 새 이름으로 맞춰 두었습니다.

그런데 변경 영향을 확인하려고 리소스 반영 없이 계획만 보는 `plan_only=true` 옵션으로 Stage 워크플로를 돌려 보자마자 예상치 못한 곳에서 발이 묶였습니다. Terraform 초기화에는 들어가 보지도 못한 채 맨 앞의 AWS 자격 증명 획득 단계에서 실행이 멈춰 버린 것입니다. 재시도 끝에 남은 에러는 `Not authorized to perform sts:AssumeRoleWithWebIdentity` 한 줄이었습니다.

> **목차**
> 1. 비밀번호 없이 동작하는 OIDC 인증과 막힌 지점
> 2. 숫자 ID가 붙은 `sub` 형식과 `inputs.environment`의 함정
> 3. 기존 파이프라인을 끊지 않는 신뢰 정책 수정

## 1. 비밀번호 없이 동작하는 OIDC 인증과 막힌 지점

### 1-1. 고정 Access Key 없이 일회용 JWT를 검증하는 3단계

언뜻 보면 Stage 데이터베이스나 ECS 상태를 읽을 IAM 권한이 모자란 것처럼 보일 수 있지만, 실제로는 두 Terraform 스크립트 중 어느 것도 시작되지 않은 시점이었습니다. 어디에서 거절됐는지 이해하려면 GitHub Actions가 고정된 비밀번호(IAM Access Key) 없이 어떻게 AWS 권한을 받아 오는지부터 짚어 볼 필요가 있습니다.

만료되지 않는 AWS Access Key를 발급받아 GitHub Secret에 넣어 두면 유출 위험이 크고 주기적으로 키를 교체하는 부담도 생깁니다. 대신 **OIDC(OpenID Connect) 연동**을 쓰면 저장소에 고정 키를 하나도 저장하지 않고 아래 3단계로 단기 권한을 받아 올 수 있습니다.

1. 워크플로가 실행될 때마다 GitHub 인증 서버(`token.actions.githubusercontent.com`)가 현재 작업이 어느 조직의 어느 저장소와 브랜치에서 돌고 있는지 담아 자신의 개인키로 전자서명한 일회용 토큰(JWT)을 발급합니다.
2. 워크플로가 이 토큰을 들고 AWS STS(`AssumeRoleWithWebIdentity`)에 찾아가 특정 IAM Role 권한을 잠시 빌려 달라고 요청합니다.
3. AWS는 미리 등록해 둔 GitHub의 공개키로 전자서명 위조 여부를 먼저 검증한 뒤, 토큰 본문의 **수신 대상(`aud`)**과 **발급 주체(`sub`)** 문자열이 IAM Role 신뢰 정책(`AssumeRolePolicyDocument`)의 허용 조건과 일치할 때만 수십 분짜리 단기 자격 증명을 내어줍니다.

### 1-2. 코드 검색(`git grep`)에서 신뢰 정책이 빠졌던 이유

바로 전 실행까지는 같은 워크플로가 정상 동작했고 `id-token: write` 권한 설정도 그대로였으므로, 1단계인 GitHub로부터 JWT 토큰을 받아 오는 과정은 성공하고 있었습니다. 막힌 곳은 3단계에서 AWS STS가 토큰 안의 `sub` 문자열과 IAM Role의 허용 목록을 대조하다 거절한 지점이었습니다.

코드 안의 저장소 이름을 빠짐없이 고쳤는데도 이 부분이 빠진 이유가 있었습니다. 저장소 안의 여러 워크플로가 공통으로 빌려 쓰던 배포용 IAM Role은 정작 이 저장소의 `.tf` 파일이 아니라 라이브 AWS IAM에만 만들어져 있었기 때문에 코드 검색에 걸리지 않았던 것입니다.

## 2. 숫자 ID가 붙은 `sub` 형식과 `inputs.environment`의 함정

AWS IAM Role에 걸려 있던 기존 신뢰 정책과 실패한 실행의 토큰 구조를 비교해 보니 두 가지가 실제 토큰의 `sub`(subject) 문자열과 어긋나 있었습니다.

### 2-1. 이름 재사용 탈취를 막기 위해 붙은 조직과 저장소 숫자 ID

첫 번째 원인은 저장소 이름이 바뀐 뒤 발급된 `sub` 앞부분의 모양이었습니다. 기존 신뢰 정책의 `StringLike`(패턴 매칭) 조건에는 조직 이름 바로 뒤에 슬래시(`/`)가 오는 `repo:<GITHUB_ORG>/*` 패턴과 옛 저장소 이름 패턴이 적혀 있었습니다.

하지만 저장소 이름이 바뀌거나 삭제된 뒤 다른 저장소가 같은 이름을 다시 차지해 권한을 가로채는 일을 막기 위해 조직과 저장소의 고유 숫자 ID가 함께 붙는 형식이 적용되면서, 실제 토큰 앞부분은 `repo:<GITHUB_ORG>@<ORG_ID>/<IAC_REPO>@<REPO_ID>:...` 형태로 들어오고 있었습니다.

문자열 패턴 비교에서 `<GITHUB_ORG>` 바로 다음 글자가 `/`가 아니라 `@<ORG_ID>`이다 보니 기존 조직 와일드카드(`repo:<GITHUB_ORG>/*`)조차 새 토큰과 매칭되지 않았고, 옛 저장소 이름만 새 이름으로 바꾼 문자열을 넣어도 똑같이 거절되는 상태였습니다.

### 2-2. 입력 변수 이름과 무관하게 결정되는 `sub` 뒷부분

두 번째로 헷갈리기 쉬웠던 지점은 `sub` 문자열의 맨 뒷부분이었습니다. 막힌 워크플로는 수동 실행 입력으로 `inputs.environment: stage`를 받아 `TF_VAR_environment` 환경변수로 넘기고 있었습니다. 이 입력 변수 이름만 보고 신뢰 정책 조건을 `:environment:stage`로 적었다면 정책을 고친 뒤에도 인증은 계속 실패했을 것입니다.

> GitHub OIDC 토큰의 `sub` 뒷부분은 워크플로 입력 변수나 셸 환경변수 이름과는 무관하며, 오직 YAML의 해당 Job 블록에 GitHub `environment:` 기능이 실제로 선언되어 있는지에 따라서만 결정됩니다.

* **Job 블록에 `environment: stage`가 직접 선언된 경우**: `sub` 뒷부분이 `:environment:stage`로 발급됩니다.
* **Job 블록에 `environment:` 선언이 없는 경우**: 입력 변수 이름이 무엇이든 실행한 Git 브랜치를 기준으로 `:ref:refs/heads/<브랜치>`가 붙습니다.

실제 Stage 워크플로의 Job에는 `environment:` 속성이 없었으므로 AWS STS로 넘어간 토큰의 뒷부분은 `:ref:refs/heads/main`이었습니다.

## 3. 기존 파이프라인을 끊지 않는 신뢰 정책 수정

신뢰 정책을 고칠 때는 공용 IAM Role의 특성 때문에 아래 세 가지 선택지를 먼저 제외했습니다.

* **기존 허용 패턴 즉시 삭제**: 같은 IAM Role을 공유하던 다른 저장소 워크플로들의 배포까지 한꺼번에 막힐 수 있어 배제했습니다.
* **숫자 ID가 붙은 조직 전체 와일드카드(`repo:<GITHUB_ORG>@<ORG_ID>/*`) 허용**: 조직 내 다른 저장소까지 운영 배포 역할을 빌려 쓸 수 있어 권한 범위가 지나치게 넓어집니다.
* **정적 AWS Access Key 임시 발급**: 장기 자격 증명을 없애 가던 원칙에 어긋나므로 우회용으로도 쓰지 않았습니다.

결국 기존 `aud` 조건과 예전 패턴은 그대로 둔 채, 숫자 ID가 포함된 새 인프라 저장소의 브랜치 패턴만 신뢰 정책에 추가했습니다.

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::<AWS_ACCOUNT_ID>:oidc-provider/token.actions.githubusercontent.com"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
    },
    "StringLike": {
      "token.actions.githubusercontent.com:sub": [
        "repo:<GITHUB_ORG>/<LEGACY_REPO>:ref:refs/heads/*",
        "repo:<GITHUB_ORG>@<ORG_ID>/<IAC_REPO>@<REPO_ID>:ref:refs/heads/*"
      ]
    }
  }
}
```

정책을 수정한 직후 워크플로 YAML은 건드리지 않고 아까 실패했던 것과 똑같은 `plan_only=true` 조건으로 Stage 워크플로를 다시 돌렸습니다. 막혔던 자격 증명 단계를 바로 넘겼고, 뒤에 이어지는 Stage DB와 앱 두 Terraform `plan` 단계까지 변경 없이 끝까지 도는 것을 확인했습니다.

다만 이번 일을 겪으면서 여러 워크플로가 함께 쓰는 배포용 IAM Role의 신뢰 정책이 Terraform 코드 바깥에 남아 있어 저장소 개편 때 함께 점검되지 못했다는 점도 확인했습니다. 당장 다른 파이프라인이 끊기지 않도록 남겨 둔 예전 패턴은 연결된 저장소들을 모두 확인한 뒤 걷어내고, 역할 자체도 워크플로 용도별로 나누어 Terraform 코드 안으로 옮기는 작업을 따로 진행하고 있습니다.

---

**이어서 읽으면 좋은 글**

* [운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](02-live-vpc-plan-and-terraform-drift.md): OIDC 인증을 통과한 뒤 실행되는 Terraform `state` 분리와 드리프트 정리 절차를 다룹니다.
* [Argo CD와 Terraform이 같은 클러스터를 다룰 때 담당 구역 나누기](01-argocd-ownership-and-digest-pinning.md): GitHub Actions CI에서 클러스터 직접 변경 권한을 빼고 GitOps PR 흐름으로 분리한 구조를 다룹니다.
