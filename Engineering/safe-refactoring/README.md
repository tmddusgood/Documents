---
description: 레거시 시스템의 동작을 보존하면서 구조를 바꾸는 검증과 점진 전환 전략을 살펴보자
---

# Safe Refactoring

레거시 전환의 핵심은 새 코드의 우아함보다 기존 시스템이 제공하던 observable behavior를 잃지 않는 데 있다. characterization test로 현재 계약을 고정하고, traffic parity로 숨은 입력을 발견하며, strangler migration으로 변경 범위와 rollback 단위를 작게 유지하는 방법을 정리한다.

## 목차

1. [Characterization Test로 현재 동작 고정하기](01-characterization-tests.md)
2. [Production Traffic으로 동등성 검증하기](02-production-traffic-parity.md)
3. [Strangler Migration으로 점진 전환하기](03-strangler-migration.md)
