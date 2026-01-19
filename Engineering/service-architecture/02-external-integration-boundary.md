---
description: 외부 시스템의 변화와 장애를 업무 도메인 안으로 그대로 들이지 않는 방법
---

# 외부 API를 Integration 경계로 모으는 이유

## 외부 API 호출은 단순한 HTTP 요청일까?

포인트 적립이나 쿠폰 발급 API를 처음 연결할 때 필요한 코드는 단순해 보인다.

```text
request 생성 -> HTTP 호출 -> response 변환
```

하지만 운영 단계에서는 더 많은 책임이 따라온다.

* 파트너별 서명과 암호화
* timeout과 connection pool
* 오류 코드 해석
* 재시도 가능 여부 판단
* 요청·응답 감사 기록
* 중복 지급 방지
* 개발·스테이지 환경의 mock 전환
* 계약 버전 변경

이 로직을 Business의 미션이나 구매 서비스 안에 직접 넣으면 업무 규칙과 외부 프로토콜이 함께 굳어진다. 외부 연동은 별도의 Integration adapter 경계로 모을 수 있다.

## Business와 Integration이 나누어 가진 책임

업무 흐름을 포인트 적립 예시로 나누어보자.

| 질문 | 책임 서비스 |
| --- | --- |
| 사용자가 보상을 받을 자격이 있는가 | Business |
| 이미 같은 보상을 받았는가 | Business |
| 지급할 포인트는 얼마인가 | Business |
| 외부 API는 어떤 signature를 요구하는가 | Integration |
| 외부 오류 코드를 어떻게 표준 오류로 바꿀 것인가 | Integration |
| timeout 이후 다시 호출해도 안전한가 | Business와 Integration이 계약으로 합의 |
| 최종 보상 상태를 무엇으로 저장할 것인가 | Business |

Integration이 모든 것을 대신 처리하는 것이 아니다. Integration은 외부 시스템의 언어를 내부에서 사용할 수 있는 계약으로 번역한다.

```mermaid
flowchart LR
    UseCase["Business Use Case"] --> Port["Reward Port"]
    Port --> Adapter["Integration Adapter"]
    Adapter --> Sign["Sign / Encrypt"]
    Sign --> Vendor["External API"]
    Vendor --> Map["Response Mapping"]
    Map --> Result["Internal Result"]
```

이 구조는 Domain-Driven Design에서 말하는 Anti-Corruption Layer와 닮아 있다. 외부 모델을 내부 도메인 모델로 직접 사용하지 않고 번역 계층을 둔다.

## 내부 계약은 작게 만들자

외부 응답 전체를 Business로 넘기면 Integration을 분리한 의미가 약해진다. Business가 외부 필드명과 오류 코드에 의존하기 때문이다.

단순화한 계약은 아래처럼 표현할 수 있다.

```kotlin
interface RewardPort {
    suspend fun grant(command: GrantRewardCommand): GrantRewardResult
}

data class GrantRewardCommand(
    val requestId: String,
    val memberKey: String,
    val amount: Long
)

sealed interface GrantRewardResult {
    data class Succeeded(val externalTransactionId: String) : GrantRewardResult
    data object AlreadyProcessed : GrantRewardResult
    data class Rejected(val reason: String) : GrantRewardResult
    data class TemporarilyUnavailable(val retryAfterMillis: Long?) : GrantRewardResult
}
```

이 예시에서 Business는 외부 HTTP status와 원본 response body를 알지 않는다. 대신 업무 판단에 필요한 결과만 받는다.

## 오류를 예외 하나로 뭉치지 않기

외부 연동 실패를 모두 `ExternalApiException`으로 바꾸면 호출자는 무엇을 해야 할지 알 수 없다.

오류는 최소한 다음 기준으로 나눌 필요가 있다.

| 오류 | 의미 | 기본 대응 |
| --- | --- | --- |
| 요청 거절 | 입력이나 자격이 계약에 맞지 않음 | 재시도하지 않음 |
| 인증·서명 실패 | 설정 또는 계약 불일치 | 즉시 알림, 재시도하지 않음 |
| 일시적 timeout | 결과를 확정할 수 없음 | 멱등성 확인 후 제한적 재시도 |
| rate limit | 호출량 초과 | 서버가 제시한 시간 이후 재시도 |
| 외부 5xx | 외부 시스템 장애 가능성 | backoff와 circuit breaker 검토 |
| 응답 파싱 실패 | 계약 변경 또는 비정상 응답 | 원문을 안전하게 보존하고 즉시 확인 |

특히 timeout은 실패와 성공을 구분하기 어렵다. 요청은 외부에서 처리됐지만 응답만 유실되었을 수 있기 때문이다. 이런 요청을 무조건 다시 보내면 중복 지급이 발생한다.

## 멱등성은 어디에서 보장할까?

가장 좋은 방법은 외부 API가 idempotency key를 지원하는 것이다. 지원하지 않는다면 내부에서 업무 키를 만들고 상태 전이를 제한해야 한다.

```text
READY -> REQUESTED -> SUCCEEDED
                   -> FAILED_RETRYABLE
                   -> FAILED_FINAL
```

여기서 `requestId`는 단순 로그 ID가 아니라 동일한 업무 요청을 식별하는 키가 된다.

1. Business가 업무 키로 기존 이력을 확인한다.
2. 처리 중 상태를 먼저 기록한다.
3. Integration 호출에 같은 요청 키를 전달한다.
4. 결과가 불명확하면 즉시 새 키로 재호출하지 않는다.
5. 조회 API나 운영 확인을 통해 결과를 조정한다.

데이터베이스 unique constraint도 마지막 방어선으로 사용한다. 애플리케이션의 선조회만으로는 동시 요청을 완전히 막을 수 없다.

## Retry는 Integration이 알아서 하면 될까?

재시도 위치는 요청의 의미를 아는 계층과 프로토콜을 아는 계층이 함께 결정해야 한다.

Integration은 다음을 알 수 있다.

* 어떤 HTTP status가 일시적인가
* `Retry-After`가 있는가
* connection timeout과 read timeout 중 무엇인가

Business는 다음을 안다.

* 이 작업을 다시 해도 되는가
* 사용자에게 즉시 결과를 보여줘야 하는가
* 보상이나 정산처럼 중복이 치명적인가

따라서 공통 HTTP client에 무제한 retry를 넣지 않는다. 조회성 요청과 지급성 요청은 같은 정책을 사용할 수 없다.

## Secret과 개인정보 경계

외부 연동 경계에는 민감정보가 집중된다.

* API key와 signature secret은 Parameter Store나 Secret Manager에서 주입한다.
* 로그에는 Authorization, signature 원문, 전화번호, token을 남기지 않는다.
* 운영 추적이 필요하면 원문 대신 HMAC 기반 식별자를 사용한다.
* request와 response 전체를 저장하기 전에 개인정보 필드를 명시적으로 제거한다.
* secret 변경은 코드 배포와 분리하고, 변경 후 재기동 절차를 문서화한다.

단순히 값을 마스킹하는 것만으로는 부족하다. 예외 메시지와 HTTP client debug log에도 요청 body가 남을 수 있기 때문이다.

## Mock은 왜 계약의 일부일까?

외부 API를 부하 테스트나 로컬 테스트에서 그대로 호출할 수는 없다. 비용, 호출 제한, 실제 지급 위험 때문이다. 따라서 mock은 편의를 위한 임시 서버가 아니라 외부 계약을 재현하는 테스트 구성 요소로 다룬다.

좋은 mock은 다음을 재현해야 한다.

* 성공 response의 필수 필드
* 대표적인 4xx와 5xx
* timeout과 지연
* 중복 요청 응답
* 잘못된 signature
* 응답 schema 변경

항상 성공만 반환하는 mock으로는 circuit breaker와 retry를 검증할 수 없다.

## 결론을 내려보자

외부 API를 Integration 경계로 모으는 이유는 코드를 보기 좋게 나누기 위해서가 아니다.

* 외부 계약의 변화를 Business 도메인에서 격리한다.
* 오류를 업무가 판단할 수 있는 결과로 번역한다.
* signature, timeout, 관측과 mock 정책을 한곳에서 관리한다.
* 중복 지급과 부분 실패를 명시적인 상태로 다룬다.

결국 adapter의 역할은 HTTP client를 감싸는 것이 아니라, 통제할 수 없는 외부 시스템을 내부의 예측 가능한 계약으로 바꾸는 것이다.
