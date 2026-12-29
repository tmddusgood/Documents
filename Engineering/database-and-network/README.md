---
description: MySQL 스키마 변경 락과 디스크 I/O 포화, 과거 NULL 행 하위 호환 배포, RDS 버퍼 풀 보존과 스위치오버 잔류 소켓, 단일 호스트 다중 프로세스 Valkey 격리, S3 Gateway Endpoint 라우팅 기록입니다.
---

# 데이터베이스와 네트워크 운영

운영 데이터베이스의 스키마와 인스턴스 규격, 캐시 프로세스, 네트워크 경로를 조정하면서 옵션 문구나 평균 지표 뒤에 숨어 있던 내부 동작을 확인한 기록입니다.

* [MySQL CHECK 제약과 LOCK=NONE 온라인 DDL이 각각 쓰기를 멈추게 한 이유](01-mysql-ddl-lock-and-disk-io.md): `ALGORITHM=COPY`로 강제된 메타데이터 락 대기와, `LOCK=NONE`인데도 디스크 대기열 포화로 커넥션 풀 고갈과 오토스케일링 역축소를 부른 두 장애 추적
* [운영 DB에 남은 NULL을 읽지 못한 배포와 단계적 스키마 변경](02-nullable-rollout-and-phased-migration.md): 개발 DB와 운영 DB의 데이터 분포 차이로 발생한 R2DBC non-null 생성자 매핑 장애와, 롤링 배포 과도기를 전제로 나눈 5단계 변경 절차
* [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 스위치오버 뒤 남은 옛 연결](03-rds-downsizing-and-stale-pool.md): InnoDB 버퍼 풀 캐시를 보존한 `db.r7g.large` 선택 근거와, Blue/Green 스위치오버 직후 드러난 `/32` 네트워크 정책 차단 및 `read_only` 구 인스턴스 잔류 소켓 원리
* [EC2 한 대에 Valkey 네 프로세스를 띄워 인증 키와 캐시를 분리한 방법](04-valkey-multi-process-isolation.md): 단일 프로세스 논리 DB의 전역 정책 공유를 피하기 위한 4프로세스 및 볼륨 분리, `/dev/shm` 비밀값 주입, Redis `6.2`와 Valkey 간 `DUMP` 직렬화 포맷 차이 해결
* [S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유](05-s3-snapshot-restore-and-nat-routing.md): 동일 리전 S3 복원 응답이 타 가용 영역 NAT를 경유하며 일일 처리량이 15배 뛴 경로 분해와 Prefix List 기반 Gateway Endpoint 구성 원리
