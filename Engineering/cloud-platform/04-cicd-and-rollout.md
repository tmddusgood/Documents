---
description: Image build부터 ECS rollout과 rollback까지 하나의 검증 가능한 흐름으로 만들어보자
---

# 배포를 반복 가능한 절차로 바꾸기

## 배포의 완료 시점은 언제일까?

CI가 성공하고 image가 registry에 올라갔다고 배포가 끝난 것은 아니다. 새 task가 생성되고 health check를 통과해 traffic을 받은 뒤, 실제 기능이 동작하는지 확인해야 한다.

```text
test
  -> build
  -> image scan
  -> registry push
  -> digest 확인
  -> task definition 등록
  -> service update
  -> deployment 안정화
  -> smoke test
  -> 결과 기록
```

각 단계는 실패했을 때 다음 단계로 넘어가지 않아야 한다.

## Image를 식별 가능하게 만들기

`latest` 같은 mutable tag만 사용하면 현재 task가 어떤 source를 실행하는지 추적하기 어렵다.

image에는 source commit을 식별할 수 있는 tag를 붙이고, 배포 시 registry가 반환한 digest를 확인한다.

```text
repository:source-revision
repository@sha256:digest
```

tag는 사람이 찾기 쉽고 digest는 내용이 바뀌지 않는 식별자다. Task Definition에는 digest URI를 반영하면 같은 revision의 재현성을 높일 수 있다.

## 기존 Task Definition을 안전하게 갱신하기

image rollout만 필요한데 task definition 전체를 새로 조립하면 environment, role, secret 또는 health check가 누락될 수 있다.

일반적인 흐름은 현재 revision을 읽고 배포 대상 container의 image만 교체한 뒤 ECS가 허용하는 field만 남겨 새 revision을 등록하는 것이다.

```text
describe current task definition
  -> read-only metadata 제거
  -> target container image 교체
  -> register new revision
  -> update service
```

script가 이 일을 수행한다면 service와 container 이름, image digest, 이전·새 revision을 log에 남긴다.

## Rolling Deployment의 조건

새 task를 먼저 준비하고 기존 task를 유지하려면 deployment configuration과 cluster spare capacity가 함께 맞아야 한다.

* 배포 중 유지할 최소 healthy task 비율
* 동시에 허용할 최대 task 비율
* 새 task가 배치될 CPU, memory, ENI와 subnet IP
* container와 load balancer health check
* health check grace period
* target deregistration delay
* application shutdown grace period

설정만으로 무중단이 보장되지는 않는다. 새 task가 실제로 준비되기 전에 healthy로 판정되거나, 기존 task가 진행 중인 요청을 끝내기 전에 종료될 수 있다.

## Health Endpoint를 분리하기

배포 판단에는 적어도 두 종류의 신호가 필요하다.

```text
liveness
  process가 복구 불가능한 상태인가

readiness
  지금 새 요청을 받을 준비가 되었는가
```

JVM application은 process가 시작된 뒤 class loading, cache와 connection pool 준비 시간이 필요할 수 있다. readiness는 이 준비가 끝난 뒤 성공해야 한다.

모든 외부 시스템을 readiness에 넣으면 외부 장애가 새 배포를 막거나 기존 task 교체를 유발할 수 있다. traffic을 받기 위한 필수 의존성과 기능별 의존성을 구분한다.

## Stable 상태만 기다리면 충분할까?

ECS Service가 stable하다는 것은 scheduler 관점에서 원하는 task 수와 deployment 상태에 도달했다는 뜻이다. 핵심 업무 기능의 정상 동작까지 보장하지는 않는다.

배포 검증을 계층별로 나눈다.

```text
ECS service stable
  -> load balancer target healthy
  -> application health
  -> public route smoke
  -> downstream을 포함한 synthetic transaction
```

health endpoint만 반복 호출하면 service 간 내부 호출이 깨져도 발견하지 못할 수 있다. 읽기 전용이거나 멱등성이 보장된 synthetic transaction을 별도로 둔다.

## Deployment Circuit Breaker와 Rollback

ECS rolling deployment에서는 deployment circuit breaker를 사용해 steady state에 도달하지 못한 deployment를 실패로 전환하고 이전 완료 상태로 rollback하도록 구성할 수 있다.

자동 rollback 전에 다음을 정해야 한다.

* 어떤 health 실패를 deployment 실패로 볼 것인가
* application 오류율을 별도 alarm으로 연결할 것인가
* database migration이 backward compatible한가
* 이전 image가 새 schema에서 동작하는가
* rollback 뒤 어떤 smoke를 다시 실행할 것인가

database를 되돌릴 수 없다면 image rollback만으로 복구되지 않는다. expand-and-contract migration으로 이전·새 version이 함께 동작하는 구간을 만든다.

## 서비스 배포 순서

여러 서비스의 API 계약이 바뀔 때는 consumer와 provider의 호환성을 기준으로 순서를 정한다.

```text
호환 가능한 provider 먼저 배포
  -> consumer가 새 기능 사용
  -> 이전 계약 사용 중단 확인
  -> 오래된 provider 코드 제거
```

고정된 전체 서비스 배포 순서에 의존하기보다 각 변경이 독립적으로 배포 가능한 backward-compatible contract를 유지하는 편이 낫다.

## Workflow 권한과 환경 경계

CI와 CD의 권한을 분리한다.

* CI는 test, build와 image push를 담당한다.
* CD는 특정 환경의 ECS service update 권한을 가진다.
* production 배포는 environment approval과 별도 role을 사용한다.
* secret 값은 workflow output과 log에 노출하지 않는다.
* OIDC 기반의 단기 credential을 우선 검토한다.

workflow input으로 environment와 image를 받을 때 allowlist로 검증한다. 임의의 cluster나 role을 문자열 입력만으로 선택하게 두지 않는다.

## 배포 증거를 남기기

배포 기록에는 다음 관계가 남아야 한다.

```text
source revision
  -> workflow run
  -> image digest
  -> task definition revision
  -> ECS deployment
  -> smoke result
```

장애가 발생했을 때 "언제 무엇이 바뀌었는가"를 빠르게 찾고 같은 artifact로 rollback할 수 있다.

## 결론을 내려보자

반복 가능한 배포는 shell command를 자동 실행하는 것보다 넓은 개념이다.

* source와 image digest를 연결한다.
* Task Definition을 immutable revision으로 관리한다.
* rolling 조건과 spare capacity를 함께 확인한다.
* scheduler 안정화와 실제 기능 smoke를 분리한다.
* 실패 시 자동 rollback이 가능한 계약을 만든다.
* 배포 결과와 artifact 관계를 증거로 남긴다.

### 참고

* [Amazon ECS deployment circuit breaker](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/deployment-circuit-breaker.html)
