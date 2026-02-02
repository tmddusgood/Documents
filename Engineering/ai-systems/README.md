---
description: LLM 기능을 요청 처리부터 품질 평가와 운영까지 하나의 시스템으로 바라보자
---

# AI Systems

LLM API를 한 번 호출하는 코드는 짧다. 하지만 응답 시간이 길어지거나, schema가 흔들리거나, 검색 결과의 품질이 낮거나, 특정 요청만 반복 실패하기 시작하면 애플리케이션 문제로 바뀐다.

AI 기능을 운영하려면 모델뿐 아니라 다음 경계를 함께 설계해야 한다.

* 요청과 작업 처리의 분리
* queue와 worker의 부하 제어
* 검색 데이터와 생성 결과의 품질 관리
* 구조화 응답의 계약과 검증
* model artifact의 평가·승급·배포
* 실패 이벤트와 drift 관측

## 목차

1. [LLM 요청을 비동기 작업으로 분리하기](01-async-llm-pipeline.md)
2. [RAG 품질은 검색 이전에 결정된다](02-rag-quality-pipeline.md)
3. [Structured Output을 신뢰 가능한 계약으로 만들기](03-structured-output-contract.md)
4. [모델도 배포하고 관측해야 한다](04-mlops-feedback-loop.md)
