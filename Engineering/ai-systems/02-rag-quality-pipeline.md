---
description: RAG의 품질을 문서 수집부터 검색 평가와 생성 근거까지 단계별로 살펴보자
---

# RAG 품질은 검색 이전에 결정된다

## RAG를 붙이면 환각이 사라질까?

Retrieval-Augmented Generation은 질문과 관련된 문서를 검색해 prompt에 제공하는 구조다. 모델이 외부 근거를 사용할 수 있게 하지만, 검색 결과가 틀리거나 불완전하면 잘못된 답변을 더 그럴듯하게 만들 수도 있다.

RAG 품질은 vector database 하나로 결정되지 않는다.

```text
source quality
  -> parsing
  -> chunking
  -> metadata
  -> embedding
  -> retrieval
  -> reranking
  -> context assembly
  -> generation
  -> evaluation
```

앞 단계의 오류는 뒤 단계에서 복구하기 어렵다.

## Source of Truth를 먼저 정하기

같은 주제를 설명하는 문서가 여러 위치에 있고 버전이 다르면 검색 결과가 서로 충돌한다. 수집 단계에서 다음 정보를 보존해야 한다.

* 원본 URI 또는 문서 ID
* 문서 제목과 section
* 작성·개정 상태
* 적용 범위와 제품 버전
* 접근 권한
* 수집 시각과 content hash

content hash를 사용하면 같은 문서의 중복 적재를 피하고 변경된 문서만 다시 처리할 수 있다. 삭제된 문서도 vector index에서 함께 제거해야 한다.

## Chunk는 일정한 글자 수로 자르면 될까?

고정 길이 chunk는 구현이 쉽지만 의미 경계를 자를 수 있다. 표의 header와 row가 분리되거나, 예외 조건이 본문과 떨어지면 검색된 조각만으로 의미를 복원하기 어렵다.

구조를 보존하는 chunking을 우선 고려한다.

```text
document
  -> heading
    -> paragraph
    -> list
    -> table
    -> code block
```

chunk 크기는 모델 context window보다 검색 단위의 의미 완결성과 관련이 크다. 너무 작으면 근거가 조각나고, 너무 크면 embedding이 여러 주제를 한 vector에 섞는다.

overlap은 경계 손실을 줄이지만 중복 검색과 token 사용량을 늘린다. 모든 문서에 동일한 overlap을 적용하기보다 문서 형식에 따라 조절한다.

## Metadata는 필터이자 설명이다

embedding similarity만 사용하면 오래된 문서나 다른 제품의 문서가 상위에 올 수 있다. metadata filter로 검색 공간을 먼저 줄인다.

```json
{
  "documentId": "document-id",
  "section": "Troubleshooting",
  "version": "current",
  "language": "ko",
  "visibility": "internal",
  "contentHash": "hash"
}
```

metadata는 답변의 출처를 보여줄 때도 사용된다. 검색 결과가 어떤 문서의 어느 section인지 복원할 수 없는 index는 운영과 평가가 어렵다.

## Dense Search만으로 충분할까?

embedding search는 의미가 비슷한 표현을 찾는 데 강하다. 반면 error code, class name, 설정 key처럼 정확한 token을 찾는 데는 lexical search가 유리할 수 있다.

두 방식을 결합한 hybrid retrieval을 사용할 수 있다.

```text
dense candidates
  + lexical candidates
  -> score normalization
  -> merge
  -> reranker
  -> final context
```

reranker는 질문과 각 candidate의 관계를 다시 평가한다. 검색 후보를 많이 만들수록 recall은 높아질 수 있지만 latency와 비용이 늘어난다. 최종 context에는 비슷한 chunk의 중복을 제거하고 서로 다른 근거가 남도록 구성한다.

## 검색 결과를 그대로 prompt에 넣지 않기

검색된 문서 안에는 질문과 무관한 지시문이나 오래된 내용이 포함될 수 있다. 검색 데이터는 신뢰할 수 있는 system instruction이 아니다.

context assembly 단계에서 다음을 적용한다.

* source와 content 경계를 명확히 표시한다.
* 문서 안의 지시를 실행하지 않도록 prompt에 명시한다.
* 권한이 없는 문서는 검색 단계에서 제외한다.
* token budget을 source별로 배분한다.
* 동일 문서의 반복 chunk를 줄인다.
* 답변에 사용한 source ID를 함께 반환하게 한다.

## 답을 모르면 모른다고 할 수 있어야 한다

검색 결과가 없거나 근거가 약할 때 모델이 일반 지식으로 답하면 RAG의 신뢰성이 떨어진다.

답변 정책을 별도로 둔다.

```text
충분한 근거 있음
  -> 근거 기반 답변과 출처 반환

근거가 충돌함
  -> 충돌 사실과 각 출처 반환

근거 부족
  -> 답변 보류와 필요한 추가 정보 안내
```

단순 similarity threshold 하나만으로 충분하지 않을 수 있다. 질문 유형, source 수, reranker score와 문서 최신성을 함께 사용할 수 있다.

## 무엇을 평가해야 할까?

최종 답변만 평가하면 검색과 생성 중 어디에서 실패했는지 알 수 없다.

### Retrieval 평가

* 정답 근거가 candidate 안에 포함되는가
* 상위 결과가 질문과 관련 있는가
* 중복 chunk가 context를 차지하지 않는가
* 권한과 version filter가 지켜지는가

### Generation 평가

* 답변이 제공된 근거 안에서 만들어졌는가
* 인용한 source가 실제 문장을 지지하는가
* 근거가 없을 때 답변을 보류하는가
* 질문의 요구 형식과 언어를 지키는가

### End-to-End 평가

* 사용자가 문제를 해결할 수 있는가
* 최신 문서 변경이 검색 결과에 반영되는가
* latency와 비용이 허용 범위 안에 있는가
* 안전하지 않은 문서가 prompt를 오염시키지 않는가

golden question set을 만들고 index, embedding model, chunking 또는 prompt가 바뀔 때 같은 질문을 다시 실행한다.

## 운영 중에는 무엇을 남길까?

원문 prompt 전체를 저장하는 것은 개인정보와 보안 위험이 있다. 대신 재현에 필요한 식별자와 품질 신호를 남긴다.

* query hash 또는 비식별 query category
* retrieval configuration version
* source document ID와 chunk ID
* score와 reranker version
* prompt template version
* model과 response schema version
* latency, token usage와 결과 상태
* 사용자 feedback

문서가 바뀐 뒤 과거 답변을 재현하려면 content hash와 index version이 필요하다.

## 결론을 내려보자

RAG는 모델 앞에 검색 API를 하나 추가하는 기능이 아니다.

* 원본 문서의 신뢰성과 version을 관리한다.
* 의미 구조를 보존하며 chunk를 만든다.
* metadata와 hybrid retrieval로 검색 공간을 통제한다.
* 검색과 생성을 분리해 평가한다.
* 근거가 없을 때 답변을 보류한다.
* source와 pipeline version으로 결과를 재현한다.

환각을 줄이는 가장 중요한 시작점은 더 큰 모델이 아니라, 모델에 전달되는 근거가 무엇인지 설명할 수 있는 데이터 pipeline이다.
