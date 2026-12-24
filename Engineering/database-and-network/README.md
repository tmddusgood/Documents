---
description: MySQL 온라인 DDL 중 커넥션 풀 고갈, NULL 하위 호환 배포, RDS와 Valkey 비용 최적화, S3 복원 트래픽의 NAT 요금 추적 기록입니다.
---

# 데이터베이스와 네트워크 운영

운영 DB의 테이블 구조를 바꾸거나 인스턴스 스펙과 네트워크 경로를 조정할 때, 겉으로 보이는 평균 지표나 옵션 이름 뒤에 숨어 있던 실제 동작을 확인한 기록입니다.

* [MySQL CHECK 제약 대기와 LOCK=NONE인데도 HikariCP 풀이 꽉 찬 이유](01-mysql-ddl-lock-and-disk-io.md): 메타데이터 락이 `INSERT`를 줄 세운 장애와, 온라인 DDL의 디스크 쓰기 부하 때문에 애플리케이션 커넥션 풀이 말라버린 과정을 비교한 글
* [운영 DB에 남은 NULL을 읽지 못한 배포와 단계적 스키마 변경](02-nullable-rollout-and-phased-migration.md): 개발 DB에서는 안 보이던 옛 `NULL` 행이 운영 배포 직후 `500` 에러를 낸 원인과, 언제든 롤백할 수 있게 바꾼 5단계 스키마 변경 순서
* [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 Valkey 멀티 프로세스 분리](03-rds-memory-sizing-and-valkey-isolation.md): 버퍼 풀 캐시를 지키려고 CPU만 줄인 RDS 스펙 선택과 스위치오버 재연결 이슈, 그리고 EC2 한 대에서 인증과 캐시용 Valkey를 프로세스별로 쪼갠 이유
* [S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유](04-s3-snapshot-restore-and-nat-routing.md): 같은 리전 S3에서 백업을 읽었는데 다른 가용 영역의 NAT Gateway 요금이 뛴 라우팅 경로 추적과 Gateway Endpoint 구성
