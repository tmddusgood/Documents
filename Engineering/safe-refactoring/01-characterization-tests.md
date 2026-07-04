---
description: 명세가 불완전한 레거시 코드의 Observable Behavior를 Test Contract로 고정해보자
---

# Characterization Test로 현재 동작 고정하기

## 무엇이 올바른 동작인지 모를 때 어떻게 테스트할까?

레거시 시스템에는 문서보다 오래 살아남은 규칙이 있다. 특정 field가 비어 있을 때의 default, error를 변환하는 방식, 정렬 순서와 외부 system 호출 조건이 코드 안에만 남아 있을 수 있다.

이 상태에서 먼저 코드를 정리하면 의도하지 않은 behavior change와 구조 개선을 구분하기 어렵다. characterization test는 바람직한 동작을 새로 정의하기 전에 **현재 관찰되는 동작을 실행 가능한 형태로 기록**한다.

```text
unknown behavior
  -> representative input
  -> legacy execution
  -> observable output capture
  -> stable normalization
  -> regression contract
```

test가 통과한다는 사실은 현재 동작이 이상적이라는 뜻이 아니다. 구조 변경 중 같은 동작을 유지하고 있다는 뜻이다.

## 어디를 관찰할까?

private method를 모두 test하는 것보다 소비자가 의존하는 boundary를 먼저 선택한다.

* HTTP status, header와 response body
* application use case의 return value와 domain event
* database에 남는 state transition
* message payload와 routing key
* 외부 API에 전달되는 request contract
* error type과 retry 가능 여부

너무 바깥에서만 관찰하면 실패 원인을 찾기 어렵고, 너무 안쪽 구현을 고정하면 refactoring 자유가 사라진다. public contract와 중요한 side effect를 중심으로 시작하고 필요한 경우 좁은 component test를 더한다.

## 먼저 Dependency를 통제한다

같은 input에서 같은 output을 얻으려면 실행 환경의 변동 요소를 교체할 수 있어야 한다.

* system clock
* random value와 identifier generator
* external HTTP client
* database와 transaction boundary
* queue producer
* filesystem과 environment variable
* thread scheduling과 timeout

예를 들어 application code가 `now()`를 직접 호출하면 fixture가 계속 달라진다. `Clock`을 주입하면 시간 자체가 아니라 시간에 따른 규칙을 test할 수 있다.

```kotlin
@Test
fun `same request keeps the observable contract`() {
    val clock = Clock.fixed(Instant.EPOCH, ZoneOffset.UTC)
    val gateway = RecordingGateway()
    val service = LegacyService(clock, gateway)

    val result = service.handle(RequestFixture.valid())

    assertThat(normalize(result))
        .isEqualTo(ResponseFixture.approved())
    assertThat(gateway.recordedRequests())
        .containsExactly(ExternalRequestFixture.approved())
}
```

production code 전체를 dependency injection 구조로 바꾸기 어려우면 가장 가까운 adapter부터 감싼다. 목표는 완벽한 설계가 아니라 deterministic execution을 확보하는 것이다.

## Assertion과 Golden Master

### 명시적인 Assertion

business rule이 알려져 있고 contract가 작으면 field 단위 assertion이 가장 읽기 쉽다.

```text
status is accepted
result type is reusable
external request is not emitted
```

실패했을 때 어떤 규칙이 달라졌는지 바로 알 수 있다.

### Golden Master

response가 크거나 규칙이 많이 얽혀 있으면 현재 결과를 fixture로 저장하고 전체를 비교할 수 있다.

```json
{
  "state": "AVAILABLE",
  "items": [
    {
      "key": "<stable-key>",
      "type": "STANDARD"
    }
  ]
}
```

golden file은 빠르게 넓은 behavior를 고정하지만 변경 이유를 가릴 수 있다. fixture를 그대로 승인하기 전에 민감 정보와 비결정적 field를 제거하고, 중요한 rule에는 별도 assertion을 둔다.

## Normalization은 무엇을 지워야 할까?

모든 차이를 무시하면 test가 의미를 잃고, 모든 byte를 비교하면 사소한 변화에 계속 깨진다.

제거하거나 canonical form으로 바꿀 후보는 다음과 같다.

* request마다 달라지는 identifier
* timestamp와 elapsed time
* 의미 없는 object field 순서
* trace와 correlation metadata
* volatile signature
* 환경마다 다른 host와 path prefix

반대로 status, business state, collection ordering, currency와 error mapping처럼 소비자가 관찰하는 값은 남겨야 한다. normalization rule 자체도 code review 대상이다.

```text
raw result
  -> redact sensitive field
  -> replace volatile field
  -> canonical ordering where order is irrelevant
  -> compare stable contract
```

## Input Space를 어떻게 고를까?

happy path 한 종류만 고정하면 숨어 있는 분기를 놓친다. input을 business dimension으로 분류한다.

| Dimension | 살펴볼 Variation |
| --- | --- |
| 존재 여부 | 있음, 없음, 빈 값 |
| 상태 | 허용, 보류, 종료, 알 수 없음 |
| boundary | 최소, 최대, 경계 바깥 |
| dependency | success, timeout, invalid response |
| collection | 비어 있음, 중복, 순서 변화 |
| retry | 최초 요청, 중복 요청, 재처리 |

branch coverage 수치만 높이는 것보다 실제 contract를 바꾸는 분기를 찾는 편이 중요하다. log, support case, API schema와 caller code를 함께 읽으면 representative input을 찾기 쉽다.

## 외부 연동은 어떻게 고정할까?

test가 실제 외부 API를 호출하면 상대 상태와 network에 따라 결과가 달라진다. client adapter에서 request를 기록하고 준비된 response를 반환한다.

```mermaid
flowchart LR
    Test["Characterization Test"] --> App["Legacy Application"]
    App --> Adapter["Client Adapter"]
    Adapter --> Stub["Recorded Response / Stub"]
    Adapter --> Capture["Outbound Request Capture"]
```

inbound response만 stub하면 application이 잘못된 outbound request를 보내도 test가 통과할 수 있다. method, path, header, body와 호출 횟수 중 실제 contract에 해당하는 항목을 함께 검증한다.

## Database Behavior

repository mock만 사용하면 query, transaction과 schema behavior를 놓칠 수 있다. database 의존성이 핵심이면 실제 engine을 격리된 test container에서 실행하는 component test를 둔다.

검증 대상은 단순 row count가 아니다.

* transaction commit과 rollback
* unique constraint와 duplicate 처리
* nullable field와 default
* optimistic lock
* query ordering
* legacy data shape 읽기

각 test가 독립적인 data set을 사용하고 실행 후 state를 정리할 수 있어야 한다.

## Error도 Contract다

정상 response만 고정하면 migration 중 error semantics가 달라진다.

```text
dependency timeout
  -> internal error classification
  -> retry decision
  -> public status and body
  -> metric and log signal
```

새 구현이 더 자세한 error를 반환하더라도 기존 consumer가 특정 status나 code에 의존한다면 compatibility 판단이 필요하다. error를 숨기라는 뜻이 아니라 변경을 명시적으로 선택하라는 뜻이다.

## Test가 실패했을 때의 분류

refactoring 뒤 diff를 발견하면 snapshot을 바로 갱신하지 않는다.

* 의도한 contract change
* 기존 bug의 수정
* normalization 부족
* nondeterministic dependency
* 실제 regression
* fixture가 표현하지 못한 environment 차이

의도한 change라면 먼저 새 contract와 migration 영향을 기록한 뒤 fixture를 변경한다. 원인을 모르는 상태에서 승인하면 characterization test가 단순한 output copier가 된다.

## Refactoring 순서

```text
boundary 선택
  -> representative fixture
  -> dependency 통제
  -> current behavior capture
  -> test 안정화
  -> 작은 구조 변경
  -> 동일 contract 확인
  -> 다음 boundary
```

한 번에 넓은 architecture를 바꾸지 않는다. test가 보호하는 범위와 code change 범위를 맞추면 failure localization이 쉬워진다.

## 결론을 내려보자

characterization test는 레거시를 영원히 보존하기 위한 장치가 아니다.

* 현재 observable behavior를 executable contract로 만든다.
* 시간, random과 external dependency를 통제한다.
* public output과 중요한 side effect를 함께 관찰한다.
* volatile field만 normalization하고 business semantics는 남긴다.
* 정상, boundary와 error input을 분류한다.
* behavior change와 structure change를 서로 다른 단계로 다룬다.

### 참고

* [JUnit User Guide](https://junit.org/junit5/docs/current/user-guide/)
* [Pact Contract Testing](https://docs.pact.io/)
