---
description: 비식별화한 실제 Request Shape를 재현해 Legacy와 New Implementation의 의미적 동등성을 검증해보자
---

# Production Traffic으로 동등성 검증하기

## Test Fixture만으로 충분하지 않은 이유

작성자가 예상한 input만 test하면 production에 존재하는 조합을 놓치기 쉽다. optional header, 오래된 client의 payload, 중복 query parameter와 예상하지 못한 null처럼 schema에는 드러나지 않는 behavior가 남아 있을 수 있다.

traffic parity는 실제 request의 **구조와 분포를 안전하게 추출**해 legacy와 new implementation에 같은 input을 주고 observable result를 비교하는 방법이다.

```mermaid
flowchart LR
    Capture["Sanitized Request Corpus"] --> Replay["Replay Runner"]
    Replay --> Legacy["Legacy Implementation"]
    Replay --> New["New Implementation"]
    Legacy --> Normalize["Semantic Normalizer"]
    New --> Normalize
    Normalize --> Diff["Parity Report"]
```

production traffic을 그대로 복사한다는 뜻은 아니다. 수집 단계부터 개인정보, credential과 business identifier를 제거하고 재현에 필요한 shape만 남겨야 한다.

## 먼저 비교할 Contract를 정한다

byte equality는 간단하지만 실제 compatibility와 같지 않을 수 있다.

* HTTP status와 error category
* response field의 존재와 type
* business state
* collection content와 ordering
* pagination cursor의 의미
* outbound call 여부와 payload shape
* persisted state transition
* emitted event contract

JSON field 순서는 의미가 없을 수 있지만 array 순서는 consumer에게 중요할 수 있다. timestamp 문자열은 달라도 같은 business window를 의미할 수 있다. endpoint마다 semantic equality rule을 명시한다.

## Traffic Corpus 수집 원칙

수집기는 application log보다 앞에서 다음 처리를 수행하는 편이 안전하다.

```text
request observation
  -> allowlist field selection
  -> secret and identifier redaction
  -> body size and content policy
  -> request shape classification
  -> encrypted storage
  -> retention expiration
```

denylist만 사용하면 새 field가 추가될 때 민감 값이 유출될 수 있다. replay에 필요한 field를 allowlist로 선택하고 원본 credential은 test용 value로 대체한다.

수집 대상과 저장 기간, 접근 권한, 삭제 절차는 code와 같은 수준으로 review한다. payload를 저장하지 않고 schema fingerprint나 parameter combination만 수집하는 방식도 고려한다.

## 대표성을 어떻게 확보할까?

무작위 request만 모으면 traffic이 많은 happy path에 치우친다. corpus를 shape와 behavior 기준으로 나눈다.

* endpoint와 method
* client capability와 protocol version
* success와 error category
* optional field 조합
* payload shape
* dependency outcome
* cache hit과 miss
* retry와 duplicate

각 category에서 대표 input을 보존한다. 실제 빈도는 load model에 사용하고 parity corpus는 드문 contract variation까지 포함하도록 구성한다.

## 세 가지 실행 방식

### Offline Replay

비식별화한 request를 격리된 environment에서 두 구현에 재생한다.

장점은 side effect와 부하를 통제하기 쉽다는 점이다. 단점은 production data와 dependency state를 완전히 재현하기 어렵다는 점이다.

### Shadow Traffic

실제 request를 primary와 shadow implementation에 동시에 전달하되 shadow response는 사용자에게 반환하지 않는다.

production state를 읽을 수 있어 현실성이 높지만, shadow가 write나 외부 호출을 만들지 않도록 강한 격리가 필요하다.

### Synthetic Probe

정해진 test identity와 data를 사용해 두 경로를 계속 호출한다.

안전하고 반복 가능하지만 실제 input 다양성을 대신하지는 못한다. offline replay와 shadow를 보완하는 signal로 사용한다.

## Shadow는 Read-only여야 할까?

동일한 request를 두 번 처리하면 payment, notification, inventory와 message 발행 같은 side effect가 중복될 수 있다. shadow path는 기본적으로 다음 중 하나를 사용한다.

* read-only use case만 실행
* outbound adapter를 recording sink로 교체
* 별도 database schema에 write
* transaction을 rollback-only로 실행
* event producer를 test topic으로 격리
* idempotency namespace 분리

단순 header 하나로 shadow mode를 전달하면 깊은 dependency가 이를 무시할 수 있다. side effect boundary 자체를 다른 implementation으로 wiring하는 편이 안전하다.

## Dependency Response도 같아야 한다

legacy와 new implementation이 서로 다른 시점에 외부 API를 호출하면 dependency state가 달라져 output도 달라질 수 있다.

공정한 비교를 위해 dependency response를 capture해 두 경로에 같은 값으로 공급할 수 있다.

```text
request fixture
  + dependency fixture
  + stable clock
  + isolated state
  = comparable execution
```

외부 호출 순서 자체가 behavior라면 recording adapter가 call graph를 함께 남긴다. 값만 같고 호출 횟수나 retry 방식이 크게 달라지는 문제를 발견할 수 있다.

## Semantic Normalization

비교 전에 volatile value를 canonical form으로 바꾼다.

```json
{
  "requestId": "<volatile>",
  "processedAt": "<timestamp>",
  "state": "READY",
  "items": ["A", "B"]
}
```

normalizer는 endpoint마다 다를 수 있다.

* object key ordering 정규화
* identifier와 timestamp placeholder
* 허용된 numeric tolerance
* 순서가 무관한 collection 정렬
* environment-specific URL 치환
* equivalent error category mapping

tolerance를 넓게 잡아 모든 diff를 숨기지 않는다. consumer가 구분할 수 있는 차이는 parity report에 남겨야 한다.

## Diff를 어떻게 읽을까?

단순 match와 mismatch만 표시하면 원인을 찾기 어렵다. diff를 compatibility 관점으로 분류한다.

| Diff Type | 의미 |
| --- | --- |
| Missing field | consumer가 읽는 field가 사라질 가능성 |
| Additional field | 보통 compatible하지만 strict parser 확인 필요 |
| Type change | serialization contract 변경 |
| Ordering change | UI, signature 또는 pagination 영향 가능 |
| Error mapping | retry와 fallback behavior 변경 가능 |
| Side effect change | 중복 처리 또는 누락 가능 |
| Timing-only | normalization 또는 clock control 검토 |

같은 원인의 diff를 fingerprint로 묶으면 반복되는 문제와 새로운 문제를 구분하기 쉽다.

## Stateful Request는 어떻게 재생할까?

request 하나가 독립적이지 않을 수 있다.

```text
create
  -> query
  -> update
  -> cancel
```

sequence를 session 단위 fixture로 묶고 각 단계의 state를 함께 준비한다. 순서가 중요한 workflow를 개별 request로 섞으면 존재하지 않는 error를 만들 수 있다.

idempotency와 retry를 검증하려면 같은 logical request를 반복했을 때의 state와 response를 비교한다.

## Parity와 Performance를 분리한다

동일 output은 동일 performance를 보장하지 않는다. 반대로 timeout이 발생한 request를 contract mismatch로만 분류해서도 안 된다.

두 report를 분리한다.

* semantic parity: status, body, side effect와 state
* execution behavior: latency class, timeout, resource와 dependency call

parity runner 자체가 병목이 되거나 두 구현을 순차 실행해 뒤쪽 경로에 불리한 조건을 만들지 않는지 확인한다.

## 운영 중 비교 Pipeline

```text
sanitized capture
  -> schema validation
  -> replay queue
  -> isolated dual execution
  -> normalization
  -> structured diff
  -> fingerprint and triage
  -> accepted contract update or regression fix
```

raw payload를 일반 log로 남기지 않는다. report에는 재현 가능한 fixture reference와 diff path를 남기고 민감 값은 포함하지 않는다.

## 전환 판단

traffic parity는 모든 request가 영원히 byte-for-byte 같아야 한다는 gate가 아니다. 다음 질문에 답할 수 있어야 한다.

* 주요 contract shape가 모두 실행되었는가?
* 남은 diff는 의도와 영향이 분류되었는가?
* error와 retry behavior도 비교했는가?
* side effect가 격리되고 검증되었는가?
* 새 input shape를 계속 발견할 수 있는가?
* rollback에 필요한 routing과 state가 유지되는가?

## 결론을 내려보자

production traffic parity는 test case 수를 늘리는 작업이 아니다.

* 실제 request에서 schema 밖의 variation을 발견한다.
* 수집 전에 identifier와 credential을 제거한다.
* byte equality보다 semantic contract를 비교한다.
* shadow side effect를 adapter 수준에서 격리한다.
* dependency, clock과 state를 같은 조건으로 통제한다.
* diff를 compatibility category로 구조화한다.
* parity와 performance signal을 분리해 판단한다.

### 참고

* [WireMock Record and Playback](https://wiremock.org/docs/record-playback/)
* [Pact Contract Testing](https://docs.pact.io/)
