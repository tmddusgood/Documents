---
description: WebFlux Gateway의 Kafka 블로킹 분리와 SSA 필드 충돌, Prometheus /federate 분리와 수집 시차, 히스토그램 백분위수와 중간에 끊긴 부하 테스트 착시를 다룬 기록입니다.
---

# 2. 장애 격리와 관측, 부하 검증

한쪽의 지연이나 수집 주기 차이가 다른 API와 오토스케일링, SLO 대시보드, 부하 테스트 해석을 왜곡하지 않도록 나누고 확인한 기록입니다.

1. **[공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](01-gateway-kafka-log-isolation.md)**
   `KafkaProducer` 초기 메타데이터 블로킹 분리와 Kubernetes Server-Side Apply 필드 충돌, 4노드 강제 확장 실수를 거친 이전 기록입니다.
2. **[오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 수집 시차](02-prometheus-federation-and-scale-down-slo.md)**
   외부 모니터링 서버 장애가 넘어오지 않도록 `/federate` Pull로 나누고, `kube-state-metrics`에서 정상 축소 파드의 삭제 시각이 빠지던 `15초` 시차를 보완한 과정을 다룹니다.
3. **[파드가 여러 개일 때 평균 응답 시간과 개별 p95 평균이 틀리는 이유](03-multi-pod-latency-histogram-buckets.md)**
   빠른 `503` 폴백이 평균 응답 시간을 왜곡하는 이유와 파드별 백분위수를 다시 평균 낼 수 없는 한계를 짚고, 히스토그램 버킷과 수집 한도를 맞춘 기록입니다.
4. **[같은 피크에서 배포 테스트의 p95가 더 낮았는데도 실패로 처리한 이유](04-aborted-rollout-load-test-p95-illusion.md)**
   배포 명령이 빠졌던 가짜 완주 실수와, 중간에 끊겨 뒤쪽 피크가 빠진 테스트의 착시 및 적은 테스트 계정이 과장한 DB 행 잠금을 나눠 살펴본 기록입니다.
