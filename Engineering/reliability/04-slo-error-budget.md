---
description: 가용성과 latency를 측정 가능한 SLI로 정의하고 Error Budget으로 운영해보자
---

# SLA와 SLO를 운영 언어로 바꾸기

## 용어부터 구분하자

SLA, SLO와 SLI는 비슷하게 들리지만 역할이 다르다.

| 용어 | 의미 |
| --- | --- |
| SLI | 실제로 측정하는 신뢰성 지표 |
| SLO | 일정 기간 동안 달성하려는 내부 목표 |
| SLA | 고객과 합의한 서비스 수준과 위반 시 책임 |

SLO는 일반적으로 SLA보다 엄격하게 잡아 계약 위반 전에 대응할 여지를 만든다. 하지만 숫자보다 먼저 측정 범위와 실패 정의를 합의해야 한다.

## 어디에서 관측할 것인가

같은 요청도 client, load balancer와 application에서 결과가 다르게 보일 수 있다.

```text
Client -> Edge -> Gateway -> Business -> Dependency
```

application이 성공 log를 남겼더라도 응답이 client에 도달하지 않을 수 있다. 반대로 client가 잘못된 요청을 보내 받은 4xx는 서비스 가용성 실패로 보지 않을 수 있다.

SLI 정의에는 다음을 적는다.

* 관측 지점
* 대상 route와 요청
* 성공으로 분류할 status와 business outcome
* timeout과 무응답 처리
* 제외할 traffic
* 측정 window
* 데이터 source와 결측 처리

## Availability SLI

요청 기반 availability는 다음처럼 표현할 수 있다.

```text
availability = good events / valid events
```

여기서 `valid events`를 정의하는 일이 핵심이다.

```text
valid events
  = total observed requests
  - explicitly excluded requests
```

`good events`는 HTTP status만으로 정하지 않을 수 있다. HTTP 응답은 성공이지만 body가 업무 실패를 나타내거나 fallback data를 반환할 수 있기 때문이다.

## 제외 조건을 넓게 잡지 않기

외부 시스템 장애, 계획 점검과 비정상 traffic을 모두 제외하면 가용성이 실제 사용자 경험과 멀어진다.

제외 조건은 다음 원칙을 따른다.

* 사전에 명시되고 검증 가능해야 한다.
* 사후에 결과를 좋게 만들기 위해 추가하지 않는다.
* 외부 의존성 장애라도 사용자가 기능을 쓸 수 없었다는 사실은 별도 SLI에 남긴다.
* 내부 운영 SLO와 계약상 SLA의 제외 범위가 다를 수 있다.

원인 귀속과 사용자 영향을 별도로 기록하면 외부 장애를 숨기지 않으면서 책임 범위를 구분할 수 있다.

## Latency SLI

평균 latency는 일부 느린 요청을 숨긴다. "유효 요청 중 latency budget 안에 완료된 비율"로 표현할 수 있다.

```text
latency SLI
  = requests completed within budget
  / valid requests
```

route 성격이 다르면 같은 budget을 사용하지 않는다.

* 가벼운 조회
* 인증과 session
* database write
* 외부 API를 포함한 작업
* 비동기 작업 접수

비동기 API는 전체 작업 완료 시간과 접수 API latency를 분리한다.

## Error Budget

Error Budget은 목표에서 허용한 실패 여유다.

```text
error budget = valid events - required good events
```

또는 기간 비율로 표현할 수 있다.

```text
allowed failure ratio = 1 - SLO target
```

Error Budget은 장애를 허용한다는 뜻이 아니다. 신뢰성과 변경 속도 사이의 결정을 같은 언어로 만들기 위한 도구다.

* budget이 충분하면 위험을 통제한 변경을 진행한다.
* 빠르게 소진되면 reliability 작업을 우선한다.
* budget이 소진되면 고위험 release를 제한한다.
* 반복 원인을 제거할 action item을 추적한다.

## Burn Rate

Burn Rate는 현재 속도로 Error Budget을 얼마나 빠르게 쓰는지 나타낸다.

```text
burn rate
  = observed failure ratio
  / allowed failure ratio
```

짧은 window의 높은 burn rate는 급격한 장애를 빠르게 찾고, 긴 window는 천천히 누적되는 문제를 찾는다. 두 window를 함께 사용하면 순간 noise와 지속 장애를 구분할 수 있다.

## SLO Data Source

가능하면 사용자가 보는 경계에 가까운 metric을 1차 SLI로 사용한다.

* edge 또는 load balancer request metric
* gateway access event
* client telemetry
* synthetic monitoring

application, JVM와 database metric은 원인 분석에 사용한다. 원인 metric을 사용자 영향 SLI로 대신하면 실제 실패를 놓칠 수 있다.

데이터 source 사이의 차이도 정기적으로 대조한다.

```text
edge request count
  vs gateway access event
  vs application request metric
```

차이가 크면 logging loss, sampling, retry와 route 누락을 확인한다.

## 월간 Report에는 무엇을 넣을까?

Report는 목표 달성 여부만 보여주는 표가 아니다.

* SLI와 SLO 정의 version
* valid, good와 excluded event
* availability와 latency 결과
* Error Budget 소비
* 주요 incident와 사용자 영향
* 제외 항목과 근거
* 데이터 품질 이슈
* 다음 기간 action item

정의가 바뀌면 이전 기간과 직접 비교할 수 있는지 명시한다. 계산 SQL이나 query도 version으로 관리한다.

## SLO가 나쁜 목표가 되는 경우

다음 SLO는 행동을 잘못 유도할 수 있다.

* 측정하기 쉬운 metric만 선택한다.
* 모든 API를 하나의 평균으로 묶는다.
* fallback을 성공으로 집계한다.
* 제외 범위가 너무 넓다.
* 목표를 달성해도 사용자가 문제를 겪는다.
* budget 소진이 release 의사결정과 연결되지 않는다.

SLO는 dashboard 장식이 아니라 운영 판단 규칙이어야 한다.

## 결론을 내려보자

신뢰성 목표는 숫자를 정하는 것보다 측정 계약을 만드는 일이 먼저다.

* SLI의 관측 경계와 valid event를 명확히 한다.
* HTTP 성공과 business 성공을 구분한다.
* availability와 latency를 요청 기반으로 정의한다.
* 제외 조건과 원인 귀속을 투명하게 관리한다.
* Error Budget과 Burn Rate를 release 판단에 연결한다.
* 계산 방식과 데이터 source를 version으로 보존한다.
