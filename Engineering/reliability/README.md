---
description: 부하를 만들고 관측하며 신뢰성 기준과 자동 제어로 연결해보자
---

# 신뢰성 엔지니어링

신뢰성은 장애가 전혀 없는 상태가 아니라, 실패를 정의하고 관측하며 허용 범위 안에서 복구할 수 있는 능력이다.

이 시리즈는 워크로드 모델부터 병목, 런타임 관측, SLO, 배포와 자동 확장을 하나의 흐름으로 다룬다.

## 목차

1. [부하 테스트는 RPS를 올리는 일이 아니다](01-load-test-strategy.md)
2. [병목은 어느 계층에 있을까?](02-bottleneck-diagnosis.md)
3. [JVM과 컨테이너 지표를 함께 읽기](03-jvm-container-observability.md)
4. [SLA와 SLO를 운영 언어로 바꾸기](04-slo-error-budget.md)
5. [JVM 워밍업 구간을 배포에서 격리하기](05-zero-downtime-deployment.md)
6. [자동 확장은 왜 늦게 반응할까?](06-autoscaling-control-loop.md)
