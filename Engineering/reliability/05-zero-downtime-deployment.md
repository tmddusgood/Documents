---
description: Application readiness와 traffic 전환, graceful shutdown을 연결해 배포 중 오류를 줄여보자
---

# JVM Warm-up 구간을 배포에서 격리하기

## Process 시작과 준비 완료는 다르다

JVM process가 port를 열었다고 정상 traffic을 처리할 준비가 끝난 것은 아니다.

시작 과정에는 다음 작업이 포함될 수 있다.

* class loading과 JIT compilation
* Spring context 초기화
* database와 HTTP connection pool 생성
* cache loading
* configuration 검증
* message consumer 준비

Load Balancer가 너무 일찍 traffic을 보내면 배포 직후에만 latency와 timeout이 증가한다.

## Startup, Liveness와 Readiness

세 신호는 질문이 다르다.

| 신호 | 질문 |
| --- | --- |
| Startup | 초기화가 끝났는가 |
| Liveness | process를 재시작해야 하는가 |
| Readiness | 지금 새 traffic을 받을 수 있는가 |

ECS에서는 container health check와 target group health check가 이 의미를 나누어 맡을 수 있다. Kubernetes에서는 startup, liveness와 readiness probe로 명시한다.

health endpoint가 단순히 고정 문자열을 반환하면 application 초기화 실패를 놓칠 수 있다. 반대로 모든 downstream을 포함하면 외부 장애가 task 재시작으로 번질 수 있다. traffic을 받기 위한 필수 조건만 readiness에 포함한다.

## Rolling Update의 안전 조건

무중단 rolling update에는 다음 조건이 필요하다.

* 복수 replica
* 새 replica를 먼저 만들 spare capacity
* 새 replica가 준비될 때까지 기존 replica 유지
* readiness 통과 뒤 target 등록
* 종료 대상에서 새 traffic 제거
* 진행 중인 요청을 마칠 graceful period
* 실패 rollout을 멈출 기준

```mermaid
sequenceDiagram
    participant Scheduler
    participant New as New Task
    participant LB as Load Balancer
    participant Old as Old Task
    Scheduler->>New: start
    New->>New: initialize and warm up
    New-->>LB: ready
    LB->>New: begin traffic
    LB-->>Old: deregister
    Old->>Old: drain in-flight requests
    Scheduler->>Old: stop
```

순서가 바뀌면 capacity gap이 생긴다.

## Warm-up은 Traffic으로만 해야 할까?

첫 사용자 요청이 class loading과 cache miss 비용을 모두 부담하지 않게 warm-up을 고려할 수 있다.

* application startup runner에서 필수 cache 준비
* 대표 query의 connection과 plan 준비
* 제한된 내부 warm-up endpoint 호출
* 낮은 비율의 canary traffic

warm-up이 실제 데이터를 변경하지 않도록 읽기 전용이거나 멱등성을 보장한다. 모든 endpoint를 미리 호출하는 방식은 시작 시간을 길게 만들고 불필요한 side effect를 만들 수 있다.

## Graceful Shutdown

종료 시에는 새 요청을 받지 않고 진행 중인 요청을 마친 뒤 process를 끝내야 한다.

```text
termination signal
  -> readiness false
  -> target deregistration
  -> new request 중단
  -> in-flight request 완료
  -> consumer와 connection 정리
  -> process exit
```

application graceful timeout, load balancer deregistration delay와 orchestrator stop timeout이 서로 맞아야 한다. 바깥 계층이 먼저 강제 종료하면 application 설정은 효과가 없다.

긴 비동기 작업은 HTTP 요청과 다른 종료 정책이 필요하다. 새 message 수신을 멈추고 현재 작업을 완료하거나 lease를 반환해 다른 worker가 다시 처리하게 한다.

## Connection도 함께 교체된다

Load Balancer target이 healthy여도 내부 service discovery, keep-alive connection과 client DNS cache가 오래된 endpoint를 가리킬 수 있다.

* connection max lifetime
* DNS TTL과 cache
* connection retry
* target deregistration
* service registry health

배포 직후 특정 내부 호출만 timeout이라면 새 task의 readiness와 caller connection 재사용을 함께 확인한다.

## Health Smoke와 Functional Smoke

`/health`만 성공하면 process와 기본 dependency는 확인할 수 있지만 service 간 실제 호출은 검증하지 못할 수 있다.

두 종류를 나눈다.

```text
Health Smoke
  -> 모든 replica가 traffic을 받을 준비가 되었는가

Functional Smoke
  -> gateway부터 downstream까지 대표 경로가 동작하는가
```

Functional smoke는 실제 사용자 데이터에 영향을 주지 않는 synthetic fixture를 사용한다. 쓰기가 필요하면 별도 namespace와 cleanup을 포함한다.

## Continuous Smoke

배포 전후 한 번씩 확인하면 짧은 interruption을 놓칠 수 있다. rollout window 동안 일정한 간격으로 smoke를 보내고 결과를 timestamp와 함께 남긴다.

하지만 health endpoint만 연속 호출하면 업무 route 장애를 놓칠 수 있다. edge health와 내부 의존성을 포함한 synthetic request를 병행한다.

## Rollback 가능한 Database 변경

application은 이전 version으로 돌아갈 수 있어도 database schema가 호환되지 않으면 rollback이 실패한다.

expand-and-contract 흐름을 사용한다.

```text
새 column 또는 table 추가
  -> 이전·새 application 모두 호환
  -> data backfill
  -> 새 경로 사용
  -> 이전 경로 사용 중단 확인
  -> 오래된 schema 제거
```

한 배포에서 column rename과 application 전환을 동시에 수행하지 않는다.

## 배포 완료 조건

배포 완료는 workflow success 하나가 아니다.

* 새 revision 식별 가능
* desired replica 안정
* 모든 target healthy
* continuous smoke 성공
* error와 latency 악화 없음
* dependency 호출 정상
* 이전 task 정상 종료
* rollback artifact 확인

완료 조건을 machine-readable check로 만들면 사람이 여러 console을 오가며 판단하는 일을 줄일 수 있다.

## 결론을 내려보자

무중단 배포는 replica를 여러 개 두는 것만으로 완성되지 않는다.

* process 시작과 readiness를 분리한다.
* warm-up이 끝난 뒤 traffic을 보낸다.
* 기존 task는 target에서 제거한 뒤 graceful하게 종료한다.
* health와 functional smoke를 나눈다.
* rollout 동안 continuous smoke로 짧은 오류를 찾는다.
* database 변경도 이전 version과 호환되게 단계화한다.
