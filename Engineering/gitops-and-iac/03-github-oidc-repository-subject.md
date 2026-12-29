---
description: 저장소 이름 변경 직후 막힌 AWS STS AssumeRoleWithWebIdentity 실패를 추적하며, GitHub Actions OIDC JWT의 숫자 ID 포함 sub 형식과 Job environment 바인딩 규칙을 정리한 기록입니다.
---

# GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유

중앙 인프라 저장소의 역할이 커지면서 저장소 이름을 바꾸고 디렉터리 구조를 정리하는 작업을 진행했습니다. Argo CD 매니페스트의 `repoURL`, 배포 PR 생성 스크립트의 대상 저장소 상수, 예약 스케줄러의 기본 변수까지 코드 안에 적힌 옛 저장소 이름은 `git grep`으로 모두 찾아 새 이름으로 맞춘 상태였습니다.

직후 변경 영향을 점검하려고 리소스 반영 없이 계획만 확인하는 `plan_only=true` 옵션으로 Stage 워크플로를 실행했는데, Terraform 초기화 단계에 들어가기도 전에 AWS 자격 증명 획득 스텝에서 실행이 멈췄습니다. 열두 차례 재시도 끝에 남은 오류는 `Not authorized to perform sts:AssumeRoleWithWebIdentity` 한 줄이었습니다.

## Terraform 권한 부족이 아니라 STS 신뢰 정책 대조에서 거절된 이유

언뜻 보면 Stage 데이터베이스나 ECS 상태를 읽을 IAM 권한이 모자란 것처럼 보일 수 있지만, 실제로는 두 Terraform 스크립트 중 어느 것도 시작되지 않은 시점이었습니다. 직전 실행까지는 같은 워크플로가 정상 통과했고 `permissions` 블록의 `id-token: write` 설정도 그대로였으므로, GitHub OIDC 공급자(`token.actions.githubusercontent.com`)로부터 단기 JWT를 발급받는 단계까지는 성공하고 있었습니다. 막힌 지점은 그 JWT를 건네받은 AWS STS가 IAM Role의 신뢰 정책(`AssumeRolePolicyDocument`) 조건과 토큰 클레임을 대조하는 단계였습니다.

코드 안의 저장소 이름을 빠짐없이 고쳤는데도 이 지점이 빠진 이유가 있었습니다. 저장소 내 여러 워크플로가 공통으로 참조하던 배포용 IAM Role은 정작 해당 저장소의 `.tf` 파일이 아니라 라이브 AWS IAM에만 선언되어 있었기 때문에 코드 검색 기반의 치환 대상에 잡히지 않았던 것입니다.

라이브 IAM Role에 걸려 있던 기존 신뢰 정책과 실패한 실행의 토큰 구조를 대조해 보니 두 가지 조건이 실제 JWT의 `sub`(subject) 클레임과 어긋나 있었습니다.

## 숫자 ID가 붙은 `sub` 형식과 `inputs.environment`의 함정

첫 번째 원인은 저장소 이름이 바뀐 뒤 발급된 `sub` 클레임의 식별자 형식이었습니다. 기존 신뢰 정책의 `StringLike` 조건에는 조직 이름 바로 뒤에 슬래시(`/`)가 오는 `repo:<GITHUB_ORG>/*` 패턴과 옛 저장소 이름 기반 패턴이 적혀 있었습니다. 하지만 이름 변경 이후에도 주체를 고유하게 식별하도록 조직과 저장소의 숫자 ID가 함께 포함되는 형식이 적용되면서, 실제 토큰의 앞부분은 `repo:<GITHUB_ORG>@<ORG_ID>/<IAC_REPO>@<REPO_ID>:...` 형태로 들어오고 있었습니다.

`StringLike` 문자열 매칭에서 `<GITHUB_ORG>` 바로 다음 글자가 `/`가 아니라 `@<ORG_ID>`이다 보니 기존의 조직 와일드카드조차 새 토큰을 통과시키지 못했고, 옛 저장소 이름 문자열만 새 이름으로 바꾼 패턴을 넣어도 똑같이 거절되는 구조였습니다.

두 번째로 주의해야 했던 지점은 `sub`의 맨 뒤에 붙는 실행 문맥 접미사였습니다. 막힌 워크플로는 수동 실행 입력으로 `inputs.environment: stage`를 받아 `TF_VAR_environment` 환경변수로 넘기고 있었습니다. 입력 파라미터 이름만 보고 신뢰 정책의 허용 조건을 `:environment:stage`로 적었다면 정책을 수정한 뒤에도 인증은 계속 실패했을 것입니다.

GitHub Actions OIDC JWT의 `sub` 접미사는 워크플로 입력 변수나 셸 환경변수 이름과는 무관하며, 오직 YAML의 **해당 Job 블록에 GitHub `environment:` 속성이 직접 선언되어 있는지**에 따라 결정되기 때문입니다.

* Job에 `environment: stage`가 바인딩되어 있으면 `sub` 끝부분이 `:environment:stage`로 발급됩니다.
* Job에 `environment:` 속성이 없으면 입력 변수 이름이 무엇이든 실행된 Git 참조를 기준으로 `:ref:refs/heads/<브랜치>`가 발급됩니다.

실제 Stage 워크플로의 Job에는 `environment:` 속성이 선언되어 있지 않았으므로, AWS STS로 넘어간 토큰의 끝부분은 `:ref:refs/heads/main`이었습니다.

## 기존 파이프라인을 끊지 않는 신뢰 정책 보강

당시 이 공용 IAM Role은 다른 저장소 워크플로들도 함께 수임하고 있었기 때문에 기존 허용 패턴을 즉석에서 지우면 연쇄 인증 실패가 날 수 있었습니다. 반대로 `repo:<GITHUB_ORG>@<ORG_ID>/*`처럼 숫자 ID가 붙은 조직 전체 와일드카드를 열어 주면 공용 역할의 노출 범위가 불필요하게 넓어집니다. 보안 감사 후속 조치로 장기 자격 증명을 줄여 가던 시점이라 임시방편으로 정적 AWS Access Key를 발급해 시크릿에 넣는 선택지도 배제했습니다.

기존 `aud` 일치 조건과 레거시 패턴은 그대로 유지한 채, 숫자 ID가 포함된 새 인프라 저장소의 브랜치 참조 패턴만 신뢰 정책에 추가했습니다.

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

정책을 반영한 직후 워크플로 YAML은 한 줄도 건드리지 않고 아까 실패했던 것과 동일한 `plan_only=true` 조건으로 Stage 워크플로를 다시 실행했습니다. 막혔던 자격 증명 획득 단계를 바로 통과했고, 이어지는 Stage DB와 애플리케이션 두 Terraform `plan` 스텝까지 리소스 변경 없이 정상 종료되는 것을 확인했습니다.

다만 이번 장애를 수습하면서 여러 워크플로가 공유하는 배포용 IAM Role의 신뢰 정책이 Terraform 코드 바깥에 남아 있어 저장소 개편 때 함께 검증되지 못했다는 한계도 분명히 드러났습니다. 당장 기존 파이프라인을 끊지 않기 위해 남겨 둔 레거시 패턴은 연결된 저장소 의존성을 전수 확인한 뒤 걷어내고, 역할 자체도 워크플로 목적별로 쪼개어 Terraform 선언 안으로 옮기는 작업을 후속 정비 과제로 분리해 두었습니다.
