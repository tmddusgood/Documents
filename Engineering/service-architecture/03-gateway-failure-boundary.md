---
description: Gateway의 책임을 라우팅과 경계 정책에 한정하고 도메인 판단을 분리해보자
---

# Gateway는 어디까지 책임져야 할까?

## Gateway가 비대해지는 이유

Gateway는 모든 외부 요청이 지나는 위치에 있다. 공통 처리를 넣기 쉽기 때문에 인증, 권한, 데이터 변환과 도메인 규칙까지 모이기 쉽다. 하지만 공통 진입점이라는 사실이 모든 책임을 가져야 한다는 의미는 아니다.

Gateway의 기본 책임은 **edge policy**다.

* route 선택
* 요청 크기와 header 형식 검사
* CORS와 rate limit
* request ID 생성과 전파
* upstream timeout
* circuit breaker와 fallback
* 접근 로그와 실패 관측

사용자 상태와 도메인 권한은 해당 정보를 소유한 서비스가 판단해야 한다.

## 인증은 어디까지 검사할까?

Gateway에서 `Authorization` header가 존재하는지, `Bearer` 형식인지 확인하는 것은 비교적 안전하다. 반면 token의 claim을 해석해 사용자를 확정하면 인증 정책의 소유권이 Gateway로 이동한다.

다음과 같은 토큰 체계에서는 특히 주의해야 한다.

* 도메인마다 signing key가 다르다.
* issuer와 audience가 서비스별로 다르다.
* 사용자 식별자가 claim이 아니라 subject에 들어간다.
* token 검증 뒤 데이터베이스에서 사용자 상태를 확인해야 한다.

이런 조건에서 Gateway가 깊은 검증을 수행하면 인증 규칙이 Gateway와 Domain Service에 중복된다.

```text
권장 흐름

Gateway
  -> Authorization 존재와 기본 형식 확인
  -> 원본 token을 그대로 전달

Domain Service
  -> signature, issuer, audience, expiration 검증
  -> 사용자 상태와 도메인 권한 확인
  -> Authentication context 구성
```

반대로 중앙 인증 서버와 공개 key 기반의 단일 access token 계약이 있다면 Gateway가 signature와 공통 claim을 검증하는 구조도 가능하다. 이 경우에도 세부 권한은 도메인 서비스가 다시 판단해야 한다.

## 신뢰 header를 조심하자

Gateway가 token에서 사용자 ID를 꺼내 `X-User-Id` 같은 header로 전달하면 downstream은 그 값을 신뢰하게 된다. 이때 외부 클라이언트가 같은 이름의 header를 직접 보내지 못하도록 반드시 제거하거나 덮어써야 한다.

```text
Client supplied X-User-Id
  -> Gateway에서 제거
  -> 검증된 인증 정보로 새 값 생성
  -> 내부 네트워크에서만 신뢰
```

더 안전한 선택은 원본 token을 전달하고 각 서비스가 공통 인증 라이브러리나 중앙 JWKS를 사용해 검증하는 방식이다. 중복 계산과 정책 일관성 사이에서 시스템 규모에 맞는 선택이 필요하다.

## Route는 도메인 경계를 드러내야 한다

route 규칙은 단순한 URL 매핑이 아니라 외부에 공개된 시스템 경계다.

```yaml
routes:
  - id: public-domain-api
    path: /api/**
    upstream: domain-service

  - id: external-integration-api
    path: /external/**
    upstream: integration

  - id: internal-api
    path: /internal/**
    public: false
```

`/internal/**` 경로는 public listener에 연결하지 않는다. 내부 호출은 service discovery, private network와 별도 signature 같은 방어층을 사용한다.

route 이름도 운영에 사용된다. metric과 log에 raw path 대신 낮은 cardinality의 route ID를 기록하면 동적 path parameter 때문에 시계열 수가 폭증하는 일을 피할 수 있다.

## Timeout은 하나의 숫자가 아니다

Gateway의 timeout은 사용자 요청이 기다릴 수 있는 전체 시간 예산 안에서 정해야 한다.

```text
client deadline
  > gateway timeout
    > upstream HTTP timeout
      > database / external API timeout
```

안쪽 timeout이 바깥쪽보다 길면 Gateway는 먼저 연결을 끊지만 downstream 작업은 계속 실행될 수 있다. 사용자가 요청을 다시 보내면 같은 작업이 겹칠 수도 있다.

시간 예산을 설계할 때는 다음을 함께 본다.

* connection과 read timeout을 구분한다.
* 재시도 횟수와 backoff 시간도 전체 예산에 포함한다.
* 쓰기 요청은 client disconnect 이후 계속 처리할지 결정한다.
* 외부 호출에는 별도의 시간 예산을 둔다.
* timeout 발생 시 멱등성 키를 보존한다.

## Circuit Breaker의 위치

Gateway의 circuit breaker는 upstream 연결 실패가 전체 진입점의 자원을 고갈시키는 것을 막는다. 하지만 이것만으로 충분하지 않을 수 있다.

Domain Service가 여러 외부 시스템을 호출한다면 Gateway는 어느 의존성이 실패했는지 알지 못한다. 이때 의존성별 circuit breaker는 실제 호출을 수행하는 Integration Adapter나 domain client에 두는 편이 정확하다.

```text
Gateway Circuit Breaker
  -> 서비스 단위 장애 격리

Integration Circuit Breaker
  -> 외부 의존성 단위 장애 격리
```

같은 요청에 여러 circuit breaker를 겹쳐 쓸 때는 상태와 오류 코드가 서로를 가리지 않게 해야 한다. 안쪽에서 발생한 원인을 바깥쪽 fallback이 모두 동일한 오류로 바꾸면 진단이 어려워진다.

## Fallback은 성공 응답이 아니다

fallback은 장애를 숨기는 장치가 아니라 실패를 빠르고 일관되게 반환하는 장치다.

좋은 fallback은 다음 정보를 제공한다.

* 안정적인 HTTP status
* 클라이언트가 분기할 수 있는 error code
* request ID
* 재시도 가능 여부
* 내부 예외를 노출하지 않는 메시지

```json
{
  "code": "UPSTREAM_UNAVAILABLE",
  "message": "요청을 처리할 수 없습니다.",
  "requestId": "correlation-id",
  "retryable": true
}
```

fallback response를 정상 응답으로 집계하면 가용성이 실제보다 좋아 보일 수 있다. HTTP status가 무엇이든 circuit breaker fallback은 별도의 실패 metric으로 기록해야 한다.

## 실패 발생 위치와 관측 위치를 나누기

Integration Adapter에서 timeout이 발생하고 Domain Service와 Gateway가 차례로 같은 실패를 관측할 수 있다. 단순히 서비스별 오류 건수를 더하면 하나의 장애가 여러 번 집계된다.

구조화 이벤트에 다음 두 필드를 두면 의미를 구분할 수 있다.

```json
{
  "failureOrigin": "integration",
  "observedBy": "gateway",
  "failureType": "UPSTREAM_TIMEOUT"
}
```

알림과 SLO는 `failureOrigin` 또는 사용자 관측 결과를 기준으로 집계하고, `observedBy`는 요청 경로를 추적하는 데 사용한다.

## Gateway에 두지 않을 것

다음 로직은 Gateway에 넣기 전에 다시 생각해야 한다.

* 사용자 데이터베이스 조회
* 도메인별 권한과 상태 판단
* 외부 API response의 도메인 해석
* 도메인 객체 생성과 저장
* 서비스마다 다른 token 발급 규칙
* 실패를 정상 데이터로 바꾸는 도메인 fallback

Gateway가 이 책임까지 가지면 모든 도메인 변경이 진입점 배포로 이어지고, 장애 영향 범위도 커진다.

## 결론을 내려보자

Gateway는 시스템의 진입점이지만 도메인 정책의 owner는 아니다.

* 공통 edge policy와 route를 관리한다.
* 인증 정보의 얕은 검사는 가능하지만 도메인 권한은 소유 서비스가 판단한다.
* timeout과 circuit breaker를 시간 예산과 실패 경계에 맞게 둔다.
* fallback을 숨겨진 성공으로 취급하지 않는다.
* request ID와 구조화 실패 이벤트로 downstream 원인을 보존한다.

Gateway의 책임을 작게 유지할수록 새로운 서비스와 인증 방식이 추가되어도 진입점 전체를 다시 설계할 필요가 줄어든다.
