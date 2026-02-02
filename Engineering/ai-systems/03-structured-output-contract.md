---
description: LLM의 JSON 응답을 애플리케이션이 검증할 수 있는 schema 계약으로 바꾸어보자
---

# Structured Output을 신뢰 가능한 계약으로 만들기

## JSON으로 답해달라고 하면 충분할까?

prompt에 "JSON으로 응답해줘"라고 적으면 대부분 JSON처럼 보이는 결과를 받을 수 있다. 하지만 애플리케이션 계약으로 사용하기에는 부족하다.

* 필수 field가 빠질 수 있다.
* enum에 없는 값이 들어올 수 있다.
* 숫자가 문자열로 반환될 수 있다.
* 설명 문장이 JSON 앞뒤에 붙을 수 있다.
* object 대신 array가 올 수 있다.

유효한 JSON과 원하는 schema를 만족하는 JSON은 다르다.

## Structured Outputs와 JSON mode의 차이

OpenAI API의 Structured Outputs는 지원되는 JSON Schema와 `strict` 설정을 사용해 응답이 schema를 따르도록 제한한다. JSON mode는 유효한 JSON 생성을 목표로 하지만 schema 일치까지 보장하지는 않는다.

Structured Outputs는 두 상황에서 사용할 수 있다.

* 모델의 최종 응답 자체를 구조화할 때
* 모델이 애플리케이션 function을 호출할 arguments를 구조화할 때

외부 도구를 실행하려면 function calling이 맞고, 사용자에게 반환할 답변 형식을 고정하려면 structured response format이 맞다.

## Schema가 곧 API 계약이다

예를 들어 분류 결과를 반환하는 schema를 생각해보자.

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

field 이름과 설명은 모델이 의미를 구분할 수 있도록 명확하게 작성한다. `data`, `value`, `result`처럼 의미가 넓은 이름은 피한다.

strict schema에는 지원되는 JSON Schema 범위가 있다. 지원하지 않는 keyword를 사용하면 요청이 거절될 수 있으므로 공식 문서의 supported schema 목록을 확인해야 한다.

## Go generic으로 type과 호출을 묶기

Go에서는 반환 type을 generic 함수로 받을 수 있다. 아래 코드는 구조를 설명하기 위해 단순화한 예시다.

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

generic은 parsing 중복을 줄이지만 type safety를 자동으로 완성하지는 않는다. Go type과 전송한 JSON Schema가 서로 다르면 compile 시점에 알 수 없다. schema 생성기를 사용하거나 같은 source에서 type과 schema를 만들고 contract test로 일치 여부를 확인해야 한다.

## Function Calling은 실행이 아니라 제안이다

모델이 function call을 반환했다고 해서 함수가 자동 실행되는 것은 아니다. 애플리케이션이 arguments를 검증하고 권한을 확인한 뒤 실제 코드를 실행한다.

```text
도구 정의와 함께 모델 호출
  -> tool call 수신
  -> arguments schema 검증
  -> 인증과 권한 확인
  -> 애플리케이션 함수 실행
  -> tool output을 모델에 전달
  -> 최종 응답 수신
```

모델이 생성한 arguments는 사용자 입력과 같은 수준으로 취급한다.

* 데이터베이스 query 범위를 제한한다.
* 파일 경로와 URL을 allowlist로 검증한다.
* 금액, 수량과 대상 ID의 권한을 다시 확인한다.
* side effect가 있는 도구는 사용자 확인이나 idempotency key를 요구한다.
* tool call과 실행 결과를 audit event로 남긴다.

## Schema를 만족해도 의미는 틀릴 수 있다

Structured Output은 구조를 보장하지만 사실성을 보장하지 않는다. `category`가 enum 안에 있다는 것과 그 분류가 올바르다는 것은 다른 문제다.

따라서 애플리케이션 검증을 추가한다.

```text
schema validation
  -> domain validation
  -> reference validation
  -> policy validation
```

예를 들어 `evidenceIds`가 실제 검색 결과 안에 존재하는지, 합계가 business rule을 만족하는지, timestamp가 허용된 범위인지 확인할 수 있다.

## 실패를 어떻게 분류할까?

구조화 응답의 실패는 원인이 다르다.

| 실패 | 의미 | 대응 |
| --- | --- | --- |
| provider request 실패 | network, rate limit, server error | 정책에 따른 제한적 retry |
| refusal | 안전 정책 등에 따라 응답 거부 | 별도 사용자 응답 |
| incomplete response | token 또는 실행 제한으로 응답 중단 | 원인 확인 후 재요청 판단 |
| schema request 오류 | 지원하지 않는 schema | 개발 오류로 즉시 수정 |
| domain validation 실패 | 구조는 맞지만 의미가 잘못됨 | 결과 폐기 또는 재생성 |
| reference validation 실패 | 존재하지 않는 근거를 참조 | 답변 보류와 관측 |

모든 실패를 JSON parsing 오류로 기록하면 개선할 지점을 찾을 수 없다.

## Schema version을 관리하자

응답 구조가 바뀌면 producer와 consumer가 동시에 영향을 받는다.

```json
{
  "schemaVersion": "version-id",
  "category": "SUPPORTED",
  "summary": "...",
  "evidenceIds": []
}
```

schema 변경 시 golden prompt와 대표 입력을 다시 실행하고, 이전 consumer가 새 응답을 처리할 수 있는지 확인한다. field를 제거하거나 type을 바꾸는 변경은 새 version으로 분리하는 편이 안전하다.

## 결론을 내려보자

Structured Output은 prompt formatting 기법이 아니라 애플리케이션 경계의 계약이다.

* JSON 유효성과 schema 일치를 구분한다.
* 최종 응답과 tool arguments의 용도를 나눈다.
* type과 JSON Schema를 같은 source에서 관리한다.
* 모델 arguments를 신뢰하지 않고 권한과 도메인 규칙을 검증한다.
* refusal, incomplete, schema와 의미 오류를 따로 관측한다.
* schema version과 contract test를 운영한다.

### 참고

* [OpenAI Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs)
* [OpenAI Function Calling](https://developers.openai.com/api/docs/guides/function-calling)
