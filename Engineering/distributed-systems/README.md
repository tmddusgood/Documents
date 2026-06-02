---
description: 분산 환경의 실패를 전달, 지연, 격리와 복구의 관점으로 살펴보자
---

# Distributed Systems

서비스가 network를 사이에 두고 통신하면 timeout, 중복, 순서 변경과 부분 실패를 피할 수 없다. 안정적인 분산 시스템은 실패를 없애기보다 실패의 의미와 전파 범위를 명확히 한다.

## 목차

1. [Kafka로 로그 쓰기 경로 분리하기](01-kafka-log-pipeline.md)
2. [Retry가 장애를 키우지 않게 만들기](02-retry-and-backpressure.md)
3. [Circuit Breaker를 실패 격리 장치로 사용하기](03-circuit-breaker.md)
