---
description: LLM의 JSON 응답을 애플리케이션이 검증할 수 있는 스키마 계약으로 바꾸어보자
---

# Structured Outputs를 신뢰 가능한 계약으로 만들기

## JSON으로 답해달라고 하면 충분할까?

프롬프트에 "JSON으로 응답해줘"라고 적으면 대부분 JSON처럼 보이는 결과를 받을 수 있다. 하지만 애플리케이션 계약으로 사용하기에는 부족하다.

* 필수 필드가 빠질 수 있다.
* 열거형(enum)에 없는 값이 들어올 수 있다.
* 숫자가 문자열로 반환될 수 있다.
* 설명 문장이 JSON 앞뒤에 붙을 수 있다.
* 객체 대신 배열이 올 수 있다.

유효한 JSON과 원하는 스키마를 만족하는 JSON은 다르다.

## Structured Outputs와 JSON 모드의 차이

OpenAI API의 Structured Outputs는 지원되는 JSON 스키마와 `strict` 설정을 사용해 응답이 스키마를 따르도록 제한한다. JSON 모드는 유효한 JSON 생성을 목표로 하지만 스키마 일치까지 보장하지는 않는다.

Structured Outputs는 두 상황에서 사용할 수 있다.

* 모델의 최종 응답 자체를 구조화할 때
* 모델이 애플리케이션 함수를 호출할 인자를 구조화할 때

외부 도구를 실행하려면 함수 호출(function calling)이 맞고, 사용자에게 반환할 답변 형식을 고정하려면 구조화 응답 형식이 맞다.

## 스키마가 곧 API 계약이다

예를 들어 분류 결과를 반환하는 스키마를 생각해보자.

```json
{
  "type": "object",
  "properties": {
    "category": {
      "type": "string",
      "enum": ["SUPPORTED", "UNSUPPORTED", "UNCERTAIN"]
    },
    "summary": {
      "type": "string"
    },
    "evidenceIds": {
      "type": "array",
      "items": { "type": "string" }
    }
  },
  "required": ["category", "summary", "evidenceIds"],
  "additionalProperties": false
}
```

필드 이름과 설명은 모델이 의미를 구분할 수 있도록 명확하게 작성한다. `data`, `value`, `result`처럼 의미가 넓은 이름은 피한다.

`strict` 스키마에는 지원되는 JSON 스키마 범위가 있다. 지원하지 않는 키워드를 사용하면 요청이 거절될 수 있으므로 공식 문서의 지원 스키마 목록을 확인해야 한다.

## Go 제네릭으로 타입과 호출을 묶기

Go에서는 반환 타입을 제네릭 함수로 받을 수 있다. 아래 코드는 구조를 설명하기 위해 단순화한 예시다.

```go
func RequestStructured[T any](
    ctx context.Context,
    client *Client,
    prompt string,
    schema JSONSchema,
) (T, error) {
    var zero T

    response, err := client.Generate(ctx, Request{
        Prompt: prompt,
        Schema: schema,
        Strict: true,
    })
    if err != nil {
        return zero, fmt.Errorf("generate structured response: %w", err)
    }

    if response.Refusal != "" {
        return zero, ErrRefused
    }

    var result T
    if err := json.Unmarshal(response.Content, &result); err != nil {
        return zero, fmt.Errorf("decode structured response: %w", err)
    }

    return result, nil
}
```

제네릭은 파싱 중복을 줄이지만 타입 안전성을 자동으로 완성하지는 않는다. Go 타입과 전송한 JSON 스키마가 서로 다르면 컴파일 시점에 알 수 없다. 스키마 생성기를 사용하거나 같은 소스에서 타입과 스키마를 만들고 계약 테스트로 일치 여부를 확인해야 한다.

## 함수 호출은 실행이 아니라 제안이다

모델이 함수 호출을 반환했다고 해서 함수가 자동 실행되는 것은 아니다. 애플리케이션이 인자를 검증하고 권한을 확인한 뒤 실제 코드를 실행한다.

```text
도구 정의와 함께 모델 호출
  -> 도구 호출 수신
  -> 인자 스키마 검증
  -> 인증과 권한 확인
  -> 애플리케이션 함수 실행
  -> 도구 출력을 모델에 전달
  -> 최종 응답 수신
```

모델이 생성한 인자는 사용자 입력과 같은 수준으로 취급한다.

* 데이터베이스 쿼리 범위를 제한한다.
* 파일 경로와 URL을 허용 목록으로 검증한다.
* 금액, 수량과 대상 ID의 권한을 다시 확인한다.
* 부수 효과가 있는 도구는 사용자 확인이나 멱등성 키를 요구한다.
* 도구 호출과 실행 결과를 감사 이벤트로 남긴다.

## 스키마를 만족해도 의미는 틀릴 수 있다

Structured Outputs는 구조를 보장하지만 사실성을 보장하지 않는다. `category`가 열거형 안에 있다는 것과 그 분류가 올바르다는 것은 다른 문제다.

따라서 애플리케이션 검증을 추가한다.

```text
스키마 검증
  -> 도메인 검증
  -> 참조 검증
  -> 정책 검증
```

예를 들어 `evidenceIds`가 실제 검색 결과 안에 존재하는지, 합계가 비즈니스 규칙을 만족하는지, 타임스탬프가 허용된 범위인지 확인할 수 있다.

## 실패를 어떻게 분류할까?

구조화 응답의 실패는 원인이 다르다.

| 실패 | 의미 | 대응 |
| --- | --- | --- |
| 제공자 요청 실패 | 네트워크, 호출량 제한, 서버 오류 | 정책에 따른 제한적 재시도 |
| 거부 | 안전 정책 등에 따라 응답 거부 | 별도 사용자 응답 |
| 불완전 응답(incomplete) | 토큰 또는 실행 제한으로 응답 중단 | 원인 확인 후 재요청 판단 |
| 스키마 요청 오류 | 지원하지 않는 스키마 | 개발 오류로 즉시 수정 |
| 도메인 검증 실패 | 구조는 맞지만 의미가 잘못됨 | 결과 폐기 또는 재생성 |
| 참조 검증 실패 | 존재하지 않는 근거를 참조 | 답변 보류와 관측 |

모든 실패를 JSON 파싱 오류로 기록하면 개선할 지점을 찾을 수 없다.

## 스키마 버전을 관리하자

응답 구조가 바뀌면 프로듀서와 컨슈머가 동시에 영향을 받는다.

```json
{
  "schemaVersion": "version-id",
  "category": "SUPPORTED",
  "summary": "...",
  "evidenceIds": []
}
```

스키마 변경 시 기준 프롬프트와 대표 입력을 다시 실행하고, 이전 컨슈머가 새 응답을 처리할 수 있는지 확인한다. 필드를 제거하거나 타입을 바꾸는 변경은 새 버전으로 분리하는 편이 안전하다.

## 결론을 내려보자

Structured Outputs는 프롬프트 형식 지정 기법이 아니라 애플리케이션 경계의 계약이다.

* JSON 유효성과 스키마 일치를 구분한다.
* 최종 응답과 도구 인자의 용도를 나눈다.
* 타입과 JSON 스키마를 같은 소스에서 관리한다.
* 모델 인자를 신뢰하지 않고 권한과 도메인 규칙을 검증한다.
* 거부, 불완전 응답, 스키마와 의미 오류를 따로 관측한다.
* 스키마 버전과 계약 테스트를 운영한다.

### 참고

* [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
* [OpenAI Function Calling](https://developers.openai.com/api/docs/guides/function-calling)
