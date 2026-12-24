---
description: 공용 Gateway 안에서의 Kafka 전송 격리, 오토스케일링용 Prometheus 분리와 SLO 시차 보정, 부하 테스트 숫자의 함정을 다룬 기록입니다.
---

# 장애 격리와 관측, 부하 검증

한쪽의 지연이나 수집 타이밍 차이가 다른 API나 오토스케일링, 대시보드 판정까지 흔들지 않도록 경계를 나누고 측정 기준을 다듬은 기록입니다.

* [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](01-gateway-kafka-log-isolation.md): WebFlux Gateway 안에서 Kafka 로그 전송을 분리하고, 첫 요청 워밍업과 Argo CD Server-Side Apply 충돌, 4노드 롤링 업데이트 병목을 해결한 과정
* [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 SLO 수집 시차 해결](02-prometheus-federation-and-scale-down-slo.md): 무거운 대시보드 조회 때문에 오토스케일링이 멈추지 않게 수집기를 나누고, 정상 스케일 인 뒤에 뜨던 잘못된 수집 실패 경고를 잡은 이야기
* [여러 파드의 p95를 합산하는 방법과 중단된 부하 테스트의 착시](03-histogram-buckets-and-load-test-pitfalls.md): 파드가 여러 개일 때 히스토그램 버킷으로 꼬리 지연을 계산한 이유와, 도중에 멈춘 배포 부하 테스트의 `p95`가 오히려 더 낮게 나왔던 까닭
