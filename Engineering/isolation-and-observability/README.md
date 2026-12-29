---
description: WebFlux Gateway의 Kafka 블로킹 격리와 SSA 필드 충돌, Prometheus /federate 분리와 스냅샷 시차, 히스토그램 백분위수 및 부하 시험 생존 편향을 다룬 기록입니다.
---

# 장애 격리와 관측, 부하 검증

한 경로의 지연이나 수집 주기 차이가 다른 API와 오토스케일링 루프, SLO 판정, 부하 시험 해석을 왜곡하지 않도록 격리하고 검증한 기록입니다.

* [공용 Gateway로 클라이언트 로그를 옮기며 겪은 Kafka 격리와 배포 충돌](01-gateway-kafka-log-isolation.md): `KafkaProducer` 초기 메타데이터 동기 블로킹 격리와 Kubernetes Server-Side Apply 필드 소유권 충돌, 4노드 강제 확장 시험 실패를 거친 단계적 이전 기록
* [오토스케일링용 내부 Prometheus 분리와 KEDA 축소 시 수집 시차](02-prometheus-federation-and-scale-down-slo.md): 백프레셔 역류를 막는 `/federate` Pull 분리와, 스냅샷 기반인 `kube-state-metrics`에서 정상 축소 파드의 삭제 시각이 빠지던 `15초` 시차 보정
* [파드가 여러 개일 때 평균 응답 시간과 개별 p95 평균이 틀리는 이유](03-multi-pod-latency-histogram-buckets.md): 빠른 `503` 폴백의 산술 평균 왜곡과 백분위수 비가산성을 짚고, 명시적 `slo` 히스토그램 버킷과 카디널리티 한도를 설계한 원리
* [같은 피크에서 배포 시험의 p95가 더 낮았는데도 실패로 처리한 이유](04-aborted-rollout-load-test-p95-illusion.md): 로컬 트리거 단절로 겪은 가짜 무오류 완주 시행착오와, 조기 중단된 부하 시험의 생존 편향 및 적은 가상 계정이 과장한 DB 행 잠금을 분리해 해석한 실험기
