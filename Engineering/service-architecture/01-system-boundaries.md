---
description: 서비스 개수가 아니라 변경과 실패의 경계로 애플리케이션을 나누어보자
---

# 서비스 경계는 어떻게 나눌까?

## 처음부터 MSA가 필요할까?

system을 설계할 때 서비스를 먼저 여러 개로 나누면 구조가 좋아 보인다. 하지만 네트워크 호출, 배포 단위, 설정, 모니터링과 장애 지점도 함께 늘어난다. 경계가 불분명한 상태에서의 분리는 복잡성을 없애지 않고 위치만 바꾼다.

서비스 분리는 "MSA를 만들자"는 선언보다 서로 다른 변경 이유를 한 애플리케이션에서 다루기 어려워지는 지점에서 검토하는 편이 낫다.

예를 들어 도메인 정책과 외부 provider의 서명 규격은 같은 요청 안에 존재하지만 바뀌는 이유는 완전히 다르다.

* 도메인 정책은 제품 요구사항 때문에 바뀐다.
* request format은 외부 계약 때문에 바뀐다.
* 인증과 라우팅은 보안·운영 정책 때문에 바뀐다.
* read model은 데이터 공급 방식 때문에 바뀐다.

따라서 하나의 요청 흐름을 기능 목록이 아니라 **변경 이유**로 나눌 수 있다.

## 역할별 경계 예시

예시 system은 다음 역할로 나눌 수 있다.

| 서비스 | 주된 책임 | 소유하지 않는 것 |
| --- | --- | --- |
| Gateway | 외부 진입, 라우팅, 얕은 요청 검사, timeout, fallback | 도메인 규칙과 데이터 |
| Domain Service | command validation, 정책과 상태 전이 | 외부 provider의 세부 protocol |
| Integration Adapter | 외부 API adapter와 contract translation | 도메인별 정책 |
| Read Service | query model 생성과 조회 | command 처리와 외부 인증 규칙 |

요청 흐름을 단순화하면 아래와 같다.

```mermaid
flowchart LR
    Client["Client"] --> ALB["Load Balancer"]
    ALB --> Gateway["Gateway"]
    Gateway --> Domain["Domain Service"]
    Domain --> Read["Read Service"]
    Domain --> Integration["Integration Adapter"]
    Integration --> External["External APIs"]
```

Gateway가 요청을 받고, Domain Service가 도메인 결정을 내린다. Read Service는 query model을, Integration Adapter는 외부 시스템과의 계약을 담당한다. 이 방향을 정해두면 "어디에 구현할까?"라는 질문을 매번 처음부터 논의하지 않아도 된다.

## 데이터 소유권부터 확인해보자

서비스 경계를 정할 때 가장 강한 기준은 데이터 소유권이다.

command가 허용되는지와 최종 상태가 무엇인지는 Domain Service가 판단한다. Integration Adapter가 외부 요청에 성공했더라도 도메인 상태까지 소유하지는 않는다. Read Service도 조회 결과를 반환할 뿐 command의 허용 여부를 결정하지 않는다.

이를 요청 하나로 풀어보자.

```text
1. Domain Service가 command와 현재 상태를 검증한다.
2. Domain Service가 중복 실행을 막기 위한 처리 상태를 만든다.
3. Integration Adapter가 외부 API의 인증, 서명과 응답 mapping을 처리한다.
4. Domain Service가 외부 결과를 도메인 상태에 반영한다.
```

여기서 중요한 것은 외부 호출의 성공이 곧 전체 command의 성공은 아니라는 점이다. 반대로 domain state 저장이 성공했더라도 외부 처리가 실패할 수 있다. 서비스가 나뉘면 로컬 트랜잭션 하나로 모든 상태를 원자적으로 묶을 수 없으므로, 중복 요청과 부분 실패를 별도로 설계해야 한다.

## 호출 방향을 단순하게 유지하기

서비스가 서로를 자유롭게 호출하게 두면 곧 순환 의존이 생긴다.

```text
나쁜 예
Domain -> Integration -> Domain -> Read -> Integration

권장 방향
Gateway -> Domain -> Integration
                  -> Read
```

외부에 공개할 계약을 Integration Adapter가 소유하는 특수한 경우에는 `Gateway -> Integration -> Domain` 흐름도 존재할 수 있다. 이때도 Integration Adapter가 Domain Service의 정책을 가져가는 것은 아니다. Integration Adapter는 외부 계약의 façade이고, Domain Service는 도메인 결정의 owner로 남는다.

호출 방향은 다음 기준으로 정할 수 있다.

* 도메인 상태와 정책이 필요하면 Domain Service를 거친다.
* 외부 protocol과 서명을 소유한 API라면 Integration Adapter가 진입점이 될 수 있다.
* `/internal/**` 계약은 외부 Gateway에 공개하지 않는다.
* Read Service는 command 정책을 역으로 소유하지 않는다.

## 서비스 분리로 무엇을 얻을 수 있을까?

### 변경 범위의 축소

외부 API의 서명 방식이나 response mapping이 바뀌어도 Domain Service를 직접 수정하지 않는다. query model의 공급 방식이 바뀌어도 Gateway route와 command 정책은 유지할 수 있다.

### 독립적인 배포와 확장

read-heavy query와 transaction write는 자원 사용 패턴이 다르다. 실행 단위가 나뉘면 병목이 있는 서비스만 별도로 확장하거나 배포할 수 있다.

### 실패 원인의 분리

Gateway timeout인지, Domain Service의 정책 실패인지, Integration Adapter의 외부 연동 실패인지 구분할 수 있다. 다만 이를 실제로 얻으려면 request ID, 구조화 로그, 서비스별 metric이 함께 있어야 한다.

## 대신 어떤 비용을 감수해야 할까?

서비스 분리는 공짜가 아니다.

* 메서드 호출이 네트워크 호출로 바뀐다.
* timeout, retry, circuit breaker를 명시해야 한다.
* 배포 순서와 API 호환성을 관리해야 한다.
* 여러 서비스의 로그를 하나의 요청으로 연결해야 한다.
* 로컬 트랜잭션 대신 멱등성과 compensation flow가 필요해진다.
* 서비스 수만큼 실행 환경과 운영 표면이 늘어난다.

이 비용을 감당할 운영 체계가 없다면 모듈형 모놀리스가 더 나은 선택일 수 있다. 서비스 분리의 가치는 서비스 개수가 아니라 **독립적으로 변경하고 복구할 수 있는가**에서 나온다.

## 경계가 잘못되었다는 신호

다음 현상이 반복되면 경계를 다시 봐야 한다.

* 기능 하나를 배포할 때 항상 여러 서비스를 동시에 수정한다.
* 같은 도메인 규칙이 여러 서비스에 복제된다.
* 한 서비스가 다른 서비스의 DB를 직접 조회한다.
* 내부 DTO가 모든 서비스의 공통 모델이 된다.
* 장애가 발생했을 때 어느 서비스가 최종 책임자인지 알 수 없다.
* 독립 배포가 가능하다고 했지만 항상 정해진 순서로 전체 배포한다.

이런 신호를 숨기기 위해 공통 모듈을 계속 키우면 서비스는 물리적으로만 분리되고 논리적으로는 더 강하게 결합된다.

## 결론을 내려보자

서비스 경계는 기술 스택보다 변경 이유와 데이터 소유권에서 출발해야 한다.

* Gateway는 외부 진입 정책을 소유한다.
* Domain Service는 command와 도메인 상태를 소유한다.
* Integration Adapter는 외부 시스템과의 계약을 소유한다.
* Read Service는 query model과 조회를 소유한다.

이 분리의 가치는 독립 배포와 관측 체계가 같은 경계를 따를 때 드러난다. 코드 경계와 운영 경계가 같은 방향을 바라보지 않으면 MSA는 디렉터리가 여러 개인 모놀리스에 그치기 때문이다.
