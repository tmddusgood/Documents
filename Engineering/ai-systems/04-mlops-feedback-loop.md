---
description: 모델 학습과 API 배포 사이에 평가와 승급, 관측의 고리를 만들어보자
---

# 모델도 배포하고 관측해야 한다

## 모델 파일을 서버에 넣으면 끝일까?

모델을 학습해 API에서 호출할 수 있으면 기능은 동작한다. 하지만 어떤 데이터와 코드로 학습했는지, 현재 서버가 어떤 artifact를 사용하고 있는지, 새 모델이 이전 모델보다 나은지 설명할 수 없다면 운영 가능한 상태라고 보기 어렵다.

MLOps의 기본 흐름은 다음과 같다.

```mermaid
flowchart LR
    Data["Data"] --> Train["Train"]
    Train --> Evaluate["Evaluate"]
    Evaluate --> Registry["Artifact Registry"]
    Registry --> Promote["Promotion Gate"]
    Promote --> Serve["Serving"]
    Serve --> Events["Serving Events"]
    Events --> Drift["Quality / Drift"]
    Drift --> Data
```

도구보다 중요한 것은 각 단계의 입력과 출력이 재현 가능하게 연결되는 것이다.

## 데이터부터 version을 남기기

학습 결과만 저장하면 성능 변화의 원인을 찾기 어렵다. dataset manifest에 최소한 다음 정보를 남긴다.

* source inventory
* 전처리 코드 version
* feature schema version
* label 생성 방식
* quality rejection 이유
* train, validation, holdout 분리 기준
* dataset hash

데이터가 작거나 label이 규칙 기반이라면 그 한계를 명시한다. 복잡한 모델을 쓰는 것보다 평가가 무엇을 의미하는지 정확히 설명하는 편이 중요하다.

## 학습 run의 단위

각 training run은 입력과 결과를 묶는다.

```text
run
  - source commit
  - dataset hash
  - feature schema
  - parameters
  - metrics
  - artifact URI
  - artifact checksum
  - evaluation report
```

random seed만 고정한다고 완전히 재현되는 것은 아니다. library version, hardware와 비결정적 연산도 영향을 줄 수 있다. 재현 가능성의 목표는 bit 단위 동일성보다 어떤 입력과 환경에서 결과가 만들어졌는지 추적할 수 있게 하는 것이다.

## Serving image와 model artifact 분리

모델을 container image 안에 넣으면 application code 배포와 model 승급이 하나로 묶인다.

분리 구조에서는 serving image가 시작될 때 승인된 artifact를 내려받는다.

```text
Serving Image
  + Model URI
  + Expected Checksum
  -> init step에서 artifact 다운로드
  -> checksum 검증
  -> model load
  -> readiness 통과
```

이 구조의 장점은 다음과 같다.

* 같은 serving code로 model version을 바꿀 수 있다.
* code rollback과 model rollback을 분리할 수 있다.
* checksum으로 artifact 무결성을 확인할 수 있다.
* `/version` endpoint에서 실제 로드된 model 정보를 반환할 수 있다.

반면 시작 시간이 길어지고 artifact storage가 가용성 의존성이 된다. node 또는 volume cache, timeout과 이전 artifact fallback 정책이 필요하다.

## 평가 통과와 Production 승급은 다르다

offline metric이 좋아졌다는 이유만으로 새 모델을 자동 승급하면 위험하다.

promotion gate는 여러 조건을 함께 본다.

* holdout 평가가 기준을 만족하는가
* 특정 class의 성능이 크게 나빠지지 않았는가
* feature schema가 serving과 호환되는가
* artifact와 report가 완전한가
* latency와 memory 사용이 허용 가능한가
* shadow 또는 canary 결과가 기준을 만족하는가
* 사람이 검토해야 하는 정책 영역인가

데이터와 label의 신뢰도가 충분하지 않다면 manual approval을 기본값으로 두는 편이 안전하다.

## Shadow와 Canary의 차이

Shadow는 실제 요청을 새 모델에도 복제하지만 새 결과를 사용자에게 반환하지 않는다. 기존 모델과 결과 차이, latency와 오류를 비교하는 데 적합하다.

Canary는 일부 요청에 새 모델 결과를 실제로 사용한다. 사용자 영향이 있으므로 빠른 rollback과 비교 metric이 필요하다.

```text
Shadow
  production response -> current model
  copied request       -> candidate model

Canary
  most traffic -> current model
  limited traffic -> candidate model
```

random 분배만 사용하면 사용자나 session별 결과가 흔들릴 수 있다. 안정적인 key로 cohort를 나누고 동일 사용자는 같은 model을 보도록 한다.

## Serving Event에는 무엇을 남길까?

model request와 결과를 전부 저장하면 개인정보와 저장 비용 문제가 생긴다. 관측 목적에 필요한 구조를 먼저 정의한다.

```json
{
  "requestId": "request-id",
  "modelVersion": "model-version",
  "featureSchema": "schema-version",
  "predictionSummary": "non-sensitive-summary",
  "confidenceBucket": "bucket",
  "latencyBucket": "bucket",
  "result": "SUCCESS"
}
```

raw image, prompt와 개인정보는 별도 동의와 보존 정책 없이 event log에 넣지 않는다. 고카디널리티 값은 metric label이 아니라 log 또는 trace field에 둔다.

## Drift는 하나의 숫자가 아니다

운영 데이터 분포가 달라졌다고 바로 모델 품질이 떨어졌다고 단정할 수는 없다.

* input drift: feature 분포가 변함
* prediction drift: 예측 label 분포가 변함
* concept drift: 입력과 정답의 관계가 변함
* quality drift: 실제 정답 기준 성능이 변함

정답 label이 늦게 도착하거나 존재하지 않는 시스템에서는 proxy signal과 sample review를 사용한다. drift alert는 자동 재학습 명령이 아니라 조사와 후보 생성의 시작점으로 보는 편이 안전하다.

## 재학습도 일반 배포처럼 다루기

재학습 pipeline은 다음 경계를 가져야 한다.

```text
candidate data selection
  -> label review
  -> training job
  -> evaluation job
  -> artifact registration
  -> promotion decision
  -> serving rollout
  -> post-deploy observation
```

각 단계는 실패해도 이전 production model을 건드리지 않아야 한다. pipeline 실행 실패와 serving 장애를 분리하고, 중간 artifact는 immutable하게 저장한다.

## 결론을 내려보자

모델 운영의 핵심은 자동화 도구의 수가 아니다.

* 데이터와 feature 계약을 version으로 추적한다.
* training run과 artifact를 checksum으로 연결한다.
* serving image와 model artifact의 생명주기를 분리한다.
* offline 평가와 production promotion 사이에 gate를 둔다.
* shadow, canary와 rollback으로 영향을 통제한다.
* serving event와 drift를 다시 데이터 검수로 연결한다.

학습부터 관측까지의 연결이 있어야 모델 결과가 왜 달라졌는지 설명하고, 문제가 생겼을 때 이전 상태로 안전하게 돌아갈 수 있다.
