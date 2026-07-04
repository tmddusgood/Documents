---
description: Routing과 Data Ownership을 분리해 Legacy를 작은 단위로 대체하는 Migration 전략을 살펴보자
---

# Strangler Migration으로 점진 전환하기

## Rewrite가 위험한 이유

기존 system을 새로 작성하는 동안 legacy에는 bug fix와 요구 변화가 계속 들어온다. 마지막에 한 번에 전환하면 application logic, data, network와 operation의 차이가 동시에 드러난다.

strangler migration은 외부 contract 앞에 routing boundary를 두고 기능 단위를 새 implementation으로 점진 이동한다.

```mermaid
flowchart LR
    Client["Client"] --> Router["Gateway / Router"]
    Router --> Legacy["Legacy System"]
    Router --> New["New System"]
    Legacy --> Data["Current Data Owner"]
    New --> Data
```

핵심은 두 system을 오래 유지하는 것이 아니라 **작은 전환 단위와 명확한 종료 조건**을 만드는 것이다.

## Migration Unit을 어떻게 고를까?

package나 table 하나보다 사용자 관점의 vertical capability가 적합하다.

* 독립적으로 routing 가능한 endpoint group
* 명확한 input과 output contract
* data ownership을 설명할 수 있는 use case
* side effect와 dependency가 식별된 workflow
* rollback 시 영향 범위가 제한된 기능

read path는 write ownership 충돌이 적어 첫 단위로 선택하기 쉽다. 여러 domain을 동시에 갱신하는 workflow는 뒤로 미루거나 더 작은 command로 분해한다.

## Boundary Map부터 그린다

code dependency만 보면 runtime coupling을 놓친다.

```text
Inbound
  API / batch / message

Application
  use case / validation / policy

Outbound
  database / cache / external API / event

Operation
  auth / observability / deployment / rollback
```

각 migration unit에 대해 current owner, new owner와 compatibility adapter를 표시한다. owner가 둘인 상태를 가능한 짧게 유지한다.

## Routing Boundary

client가 legacy와 new endpoint를 직접 선택하게 만들면 migration detail이 외부 contract로 새어 나온다. gateway, reverse proxy 또는 facade가 안정적인 entry point를 제공한다.

routing key는 예측 가능하고 rollback하기 쉬워야 한다.

* path와 method
* tenant 또는 account cohort
* feature flag
* header capability
* weighted traffic

business identifier 전체를 routing config에 노출하지 않는다. cohort는 별도 policy layer에서 계산하고 router에는 제한된 decision만 전달한다.

## Compatibility Adapter

새 domain model을 legacy payload에 맞추려고 내부까지 오염시키지 않는다. boundary adapter가 양쪽 표현을 변환한다.

```text
Legacy Contract
  -> inbound translator
  -> New Domain Model
  -> outbound translator
  -> Legacy-compatible Response
```

adapter가 처리할 수 있는 차이는 다음과 같다.

* field rename과 default
* enum mapping
* date와 timezone representation
* error code mapping
* pagination contract
* legacy identifier format

business rule을 adapter에 계속 쌓으면 두 번째 legacy가 된다. 변환과 policy를 분리하고 adapter 제거 조건을 기록한다.

## Data Ownership이 가장 어렵다

request routing은 즉시 되돌릴 수 있지만 data write는 그렇지 않을 수 있다. 먼저 source of truth를 하나로 정한다.

### Legacy가 Write Owner

new system은 legacy API나 replicated read model을 통해 data를 읽는다. migration 초기에 단순하지만 legacy dependency가 남는다.

### New System이 Write Owner

해당 capability의 command를 new system으로 옮기고 legacy가 필요한 projection을 공급받는다. ownership은 명확하지만 downstream compatibility를 준비해야 한다.

### Dual Write

한 request가 두 storage에 write하면 부분 실패와 순서 문제가 생긴다.

```text
new write success
  + legacy write failure
  = ambiguous ownership and recovery
```

가능하면 single writer와 asynchronous replication을 사용한다. dual write가 불가피하면 idempotency, reconciliation, retry와 operator recovery를 먼저 설계한다.

## Data Synchronization

data copy는 한 번의 batch로 끝나지 않을 수 있다.

```text
initial snapshot
  -> change capture
  -> lag observation
  -> consistency validation
  -> ownership switch
  -> residual reconciliation
```

snapshot과 change event 사이의 gap을 막고 event ordering과 duplicate를 처리한다. schema가 다르면 raw row 복제보다 domain event나 translation pipeline이 ownership을 더 잘 드러낼 수 있다.

## Event Contract 전환

legacy와 new system이 같은 event를 발행하면 consumer가 중복 처리할 수 있다. producer ownership을 하나로 둔다.

* 기존 topic과 schema를 유지하고 producer만 교체
* 새 event를 발행하고 compatibility bridge가 legacy schema로 변환
* consumer를 먼저 새 schema로 전환한 뒤 producer 이동

event name은 implementation이 아니라 business fact를 표현한다. consumer contract test와 replay로 schema뿐 아니라 의미를 확인한다.

## 단계별 Traffic 전환

```text
new path dark launch
  -> synthetic probe
  -> shadow comparison
  -> internal cohort
  -> limited external cohort
  -> broader routing
  -> default route switch
  -> legacy route removal
```

단계는 조직 일정이 아니라 risk boundary다. 각 단계에서 observation window, stop condition과 rollback command가 준비되어야 한다.

weighted routing은 전체 평균을 보기 쉽지만 특정 data shape가 new path에 도달했는지 보장하지 않는다. capability와 request shape를 기준으로 parity coverage를 함께 본다.

## Rollback Contract

rollback은 deployment version만 되돌리는 작업이 아니다.

* routing을 legacy로 복구할 수 있는가?
* new system이 만든 data를 legacy가 읽을 수 있는가?
* 이미 발행한 event를 중복 없이 처리할 수 있는가?
* schema migration이 backward compatible한가?
* cache와 session state가 양쪽에서 유효한가?
* config와 secret version이 함께 복구되는가?

irreversible write가 시작된 뒤에는 단순 route rollback이 불가능할 수 있다. write ownership switch 전에 forward recovery와 reverse translation을 test한다.

## Observability를 같은 언어로 맞춘다

legacy와 new system의 metric 이름이 완전히 다르면 전환 중 비교가 어렵다. 공통 service contract를 기준으로 signal을 맞춘다.

* request와 error category
* dependency outcome
* business state transition
* queue와 replication lag
* route decision
* parity diff fingerprint

같은 correlation context를 전달하되 민감한 business identifier를 label로 사용하지 않는다. route가 어느 implementation을 선택했는지 trace와 structured log에서 확인할 수 있어야 한다.

## Feature Delivery와 Migration을 섞을까?

새 system에만 새 기능을 추가하면 legacy와 parity 비교가 어려워진다. 반대로 migration이 끝날 때까지 모든 delivery를 멈출 수도 없다.

change를 세 종류로 분류한다.

* behavior-preserving migration
* intentional contract change
* new capability

동일 release에 포함될 수 있더라도 test, flag와 rollout decision은 분리한다. diff가 발견되었을 때 의도한 변화인지 regression인지 판단할 수 있어야 한다.

## Legacy 제거 조건

traffic이 더 이상 가지 않는다고 즉시 삭제할 수 있는 것은 아니다.

* inbound route와 scheduled job 제거
* message consumer와 producer ownership 확인
* read와 write dependency 제거
* fallback과 rollback window 종료
* data retention과 archive 결정
* dashboard, alert와 runbook 정리
* credential과 network permission 폐기
* compatibility adapter 제거

삭제 작업까지 migration backlog에 포함한다. 그렇지 않으면 사용되지 않는 path가 계속 보안과 운영 표면으로 남는다.

## 결론을 내려보자

strangler migration은 단순한 proxy pattern이 아니다.

* vertical capability를 migration unit으로 선택한다.
* stable entry point 뒤에서 routing을 바꾼다.
* compatibility adapter로 외부 contract와 새 domain을 분리한다.
* write owner와 source of truth를 하나로 유지한다.
* shadow와 parity test로 전환 전 behavior를 비교한다.
* route rollback뿐 아니라 data와 event rollback을 설계한다.
* legacy 제거를 완료 조건에 포함한다.

### 참고

* [Martin Fowler, Strangler Fig](https://martinfowler.com/bliki/StranglerFigApplication.html)
* [AWS Strangler Fig Pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/strangler-fig.html)
