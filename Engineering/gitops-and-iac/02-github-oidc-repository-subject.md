---
description: 장기 IAM Access Key 없이 운영하던 GitHub Actions OIDC 환경에서, 저장소 이름을 바꾼 뒤 달라진 sub 클레임과 GitHub Environment 조건 오해를 찾아 복구한 기록입니다.
---

# GitHub 저장소 이름을 바꾼 뒤 AWS OIDC 인증이 막힌 이유

GitHub Actions에 장기 IAM Access Key를 시크릿으로 박아 두는 대신, 워크플로가 돌 때마다 OIDC 토큰을 받아 AWS IAM Role을 잠시 빌려 쓰는(AssumeRole) 구성을 사용하고 있었습니다.

그러다 인프라 코드를 모아 둔 IaC 저장소의 이름을 정리해 바꾼 직후 문제가 생겼습니다. 잘 돌던 Stage 워크플로가 Terraform 명령은 시작도 못 해 본 채 맨 앞단인 AWS 자격 증명 획득 단계에서 막혀 멈춰 버린 것입니다. 언뜻 보면 DB나 애플리케이션 리소스를 읽을 IAM 권한이 모자란 것처럼 보일 수도 있었지만, 실제로는 두 Terraform 스텝 모두에 도달하기 전이었습니다.

## 토큰은 잘 나왔는데 왜 AWS STS에서 거절했을까?

실행 로그를 단계별로 쪼개 보니 워크플로의 `id-token: write` 설정에는 아무 문제가 없었고, GitHub OIDC 공급자로부터 JWT 토큰을 받아 오는 단계까지는 멀쩡히 성공하고 있었습니다. 막힌 곳은 그 토큰을 건네받은 AWS STS가 IAM Role의 신뢰 정책(`AssumeRolePolicyDocument`)과 대조해 권한 발급을 거절한 지점이었습니다.

토큰 원문을 로그에 찍어 노출하는 대신, 누구에게 발급된 토큰인지를 나타내는 `sub`(subject) 클레임 구조와 IAM 신뢰 정책 조건을 나란히 놓고 비교해 보니 두 가지가 어긋나 있었습니다.

### 워크플로 입력값 `environment`와 실제 `sub` 클레임의 차이

막힌 워크플로는 수동 실행할 때 입력값(`workflow_dispatch`의 `inputs.environment`)으로 `stage`를 고르게 되어 있었습니다. 이 입력 이름만 보면 발급되는 OIDC 토큰의 `sub` 뒤쪽에도 당연히 `environment:stage`가 찍혀 나올 것처럼 생각하기 쉽습니다.

하지만 GitHub OIDC 토큰의 `sub`가 환경 형식을 가지려면 단순 입력 변수가 아니라 워크플로 YAML의 해당 Job 블록에 직접 GitHub `environment:` 속성이 걸려 있어야 합니다. 실제 Job에는 그 속성이 없었기 때문에 AWS로 넘어간 `sub`의 뒷부분은 환경명이 아니라 실행한 브랜치를 가리키는 `ref:refs/heads/...` 모양이었습니다.

### 저장소 이름을 바꾼 뒤 `sub`에 끼어든 고유 식별 번호

저장소 이름을 바꾼 뒤 코드와 워크플로 파일 안에 적혀 있던 옛 저장소 이름은 빠짐없이 새 이름으로 고쳐 둔 상태였습니다. 그런데도 매칭이 안 됐던 건, 기존 IAM 신뢰 정책이 조직 이름과 저장소 이름 문자열만으로 이루어진 패턴을 기대하고 있었기 때문입니다.

이름을 바꾼 뒤 실제로 발급된 `sub` 클레임을 확인해 보니 문자열 이름 옆에 조직과 저장소의 숫자 ID가 함께 붙은 형식이 들어오고 있었습니다.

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
        "repo:<GITHUB_ORG>/<IAC_REPO>:ref:refs/heads/*",
        "repo:<GITHUB_ORG>@<ORG_ID>/<IAC_REPO>@<REPO_ID>:ref:refs/heads/*"
      ]
    }
  }
}
```

문제가 이렇다 보니 IAM Role 뒤에 아무리 많은 DB나 네트워크 권한을 붙여 줘 봤자 소용이 없었습니다. 그 권한을 쓸 임시 출입증 자체를 받지 못하는 상태였으니까요. 저장소 이름만 보고 토큰 문자열을 머릿속으로 짐작하는 대신, 실제 실패한 실행에서 넘어온 `sub` 형식에 맞춰 신뢰 정책의 허용 패턴을 업데이트했습니다.

## `plan-only`로 다시 돌려 보고 남은 숙제

신뢰 정책을 고친 뒤에는 실제 인프라를 건드리지 않는 똑같은 Stage `plan-only` 워크플로를 그대로 다시 실행해 봤습니다. 아까 막혔던 AssumeRole 단계를 깔끔하게 통과했고, 뒤에 이어지는 DB와 애플리케이션 두 Terraform plan 단계까지 끝까지 도는 것을 확인했습니다.

다만 복구 과정에서 돌아보니 하나의 CI용 IAM Role을 여러 저장소가 함께 빌려 쓰는 구조가 남아 있었습니다. 당장 막힌 파이프라인을 뚫는 일과 별개로, 각 저장소와 환경이 꼭 필요한 IAM Role만 좁게 바라보도록 신뢰 범위를 쪼개는 작업은 후속 보안 과제로 챙기고 있습니다.
