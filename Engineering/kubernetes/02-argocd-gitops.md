---
description: Git을 Desired State의 기준으로 두고 Argo CD가 Cluster Drift를 조정하게 해보자
---

# Argo CD로 배포 상태를 선언하기

## CI가 Cluster를 직접 변경하면 안 될까?

CI workflow에서 `kubectl apply` 또는 `helm upgrade`를 실행하면 빠르게 배포할 수 있다. 하지만 cluster의 현재 상태가 Git과 다를 때 어느 쪽이 정답인지 모호해질 수 있다.

GitOps에서는 Git repository의 선언을 desired state로 보고 controller가 cluster를 그 상태에 맞춘다.

```mermaid
flowchart LR
    Code["Source"] --> CI["Test / Build"]
    CI --> Registry["Image Registry"]
    CI --> Config["Manifest Repository"]
    Config --> Argo["Argo CD"]
    Argo --> Cluster["Kubernetes Cluster"]
    Cluster --> Argo
```

CI는 artifact를 만들고 배포 선언을 변경한다. Argo CD는 선언과 실제 상태를 비교해 sync한다.

## 두 Repository를 나눌까?

### Application과 Manifest를 함께 관리

code와 deployment 변경을 한 pull request에서 볼 수 있다. 작은 팀과 단일 application에 단순하다.

### Application과 Environment Manifest 분리

CI가 image를 만든 뒤 manifest repository의 image reference를 변경한다. 환경 승급과 접근 권한을 분리하기 쉽다.

어느 구조든 다음 관계를 추적할 수 있어야 한다.

```text
source revision
  -> image digest
  -> manifest revision
  -> Argo CD sync
  -> running workload
```

## Tag보다 Digest

manifest에 mutable tag만 쓰면 Git에는 변화가 없는데 registry 내용이 바뀔 수 있다. GitOps controller는 drift를 알 수 없다.

image digest를 고정하거나 tag와 digest를 함께 관리한다.

```yaml
image: registry.example.com/service@sha256:image-digest
```

rollback은 이전 Git revision과 동일한 immutable artifact를 다시 가리켜야 한다.

## Automated Sync

자동 sync는 Git 변경을 cluster에 반영한다. 함께 검토할 옵션이 있다.

* `prune`: Git에서 제거된 resource를 cluster에서도 제거할지
* `selfHeal`: cluster에서 수동 변경된 drift를 Git 상태로 되돌릴지
* retry: 일시적인 sync 실패를 어떻게 재시도할지
* sync window: 배포 허용 시간을 제한할지

`prune`과 `selfHeal`은 강력하다. repository 권한, resource ownership과 삭제 보호를 먼저 정해야 한다.

## 수동 변경은 어떻게 다룰까?

장애 대응 중 `kubectl edit`로 긴급 수정할 수 있다. self-heal이 켜져 있으면 곧 Git 상태로 되돌아갈 수 있다.

운영 절차는 다음 중 하나를 명시해야 한다.

* Git에 긴급 patch를 먼저 반영한다.
* 제한된 시간 동안 해당 application의 sync를 중지한다.
* break-glass 변경 뒤 즉시 Git을 같은 상태로 맞춘다.

수동 변경을 금지한다는 문장보다 drift가 발생했을 때 누가 어떤 source를 정답으로 만들지 정하는 것이 중요하다.

## Secret은 Git에 어떻게 둘까?

평문 secret을 repository에 넣지 않는다.

선택지는 다음과 같다.

* External Secrets Operator로 외부 secret store 참조
* SOPS 등으로 암호화된 manifest 관리
* sealed secret
* platform이 namespace별 secret을 별도 공급

Git에는 secret의 값이 아니라 이름, key mapping과 version policy만 남기는 구조가 단순하다. controller가 secret을 동기화한 뒤 workload rollout이 필요한지 결정한다.

## Sync 순서와 Health

CRD, controller, configuration과 workload는 적용 순서가 필요할 수 있다. Argo CD sync wave와 hook을 사용할 수 있지만 application migration을 복잡한 hook script에 숨기지 않는다.

```text
namespace와 policy
  -> custom resource definition
  -> operator / controller
  -> configuration과 secret reference
  -> workload
  -> smoke job
```

Argo CD가 resource를 `Healthy`로 판단하는 기준과 실제 application readiness가 일치하는지 확인한다. Sync 성공과 기능 검증은 다른 신호다.

## Rollback은 Git Revert일까?

Git revert는 desired state를 이전 상태로 돌리는 가장 추적 가능한 방법이다. 하지만 빠른 장애 대응에는 cluster rollout undo가 먼저 필요할 수 있다.

두 방식을 섞으면 Git과 cluster가 다시 달라진다.

```text
긴급 runtime rollback
  -> 사용자 영향 완화
  -> 즉시 Git desired state도 동일하게 수정
  -> Argo sync 상태 복구
```

database schema와 irreversible operation은 Git revert만으로 복구되지 않는다. application contract와 migration 전략이 별도로 필요하다.

## Environment Promotion

같은 image digest를 환경 사이에서 승급한다.

```text
build once
  -> development manifest
  -> test와 승인
  -> stage manifest
  -> test와 승인
  -> production manifest
```

환경마다 다시 build하면 검증한 artifact와 production artifact가 달라질 수 있다. 환경 차이는 configuration으로 표현한다.

## Argo CD 자체도 운영 대상이다

GitOps controller가 멈춰도 running workload는 보통 계속 실행되지만 새 배포와 drift correction이 중단된다.

* controller와 repository connection health
* sync queue와 reconciliation error
* authentication과 RBAC
* repository credential rotation
* CRD와 version upgrade
* notification
* backup과 bootstrap 절차

cluster를 Git으로 복구하려면 Argo CD 자체를 어떻게 bootstrap할지도 문서화한다.

## 결론을 내려보자

GitOps의 목적은 배포 command를 없애는 것이 아니다.

* Git을 desired state의 명확한 기준으로 만든다.
* CI는 artifact를 만들고 CD controller는 cluster를 수렴시킨다.
* image digest로 선언과 binary를 고정한다.
* prune, self-heal과 수동 변경 정책을 명시한다.
* secret 값과 배포 선언을 분리한다.
* runtime rollback 뒤 Git도 같은 상태로 맞춘다.
* controller 자체의 가용성과 복구도 운영한다.

### 참고

* [Argo CD Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
* [Argo CD Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
