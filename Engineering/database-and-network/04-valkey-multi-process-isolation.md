---
description: 단일 프로세스의 논리 DB(SELECT)가 메모리 한도와 eviction 정책을 공유하는 한계를 피하려고 t4g.small 한 대에 네 개의 독립 Valkey 프로세스를 띄워 분리하고, Redis 6.2와 Valkey 간 DUMP 직렬화 차이를 해결한 기록입니다.
---

# EC2 한 대에 Valkey 네 프로세스를 띄워 인증 키와 캐시를 분리한 방법

계정 안에 CPU와 메모리 사용량이 아주 낮은 Redis `6.2` EC2 세 대가 흩어져 돌고 있었습니다. 보안 그룹과 연결된 클라이언트를 모두 확인해 상시 비용을 절반 이하로 줄이려고 Private 서브넷의 ARM 기반 인스턴스 한 대로 합치기로 했는데, 가장 먼저 걸린 문제는 모일 데이터들의 성격이 정반대라는 점이었습니다.

로그아웃하거나 재발급되어 폐기한 토큰을 막아 두는 **인증 블랙리스트 키**는 만료 시각이 지나기 전에 지워지면 폐기된 토큰이 다시 살아나는 보안 결함으로 이어지므로 메모리가 부족해도 절대 삭제되면 안 됩니다(`noeviction`). 반면 원본 DB 조회로 다시 채울 수 있는 **일반 응답 캐시**는 공간이 찰 때 만료 시간이 걸린 오래된 키부터 자동으로 비워 내야 합니다(`volatile-lru`).

## 논리 DB 번호(`SELECT 0..15`)와 `1GiB` 이하 인스턴스를 쓰지 않은 이유

가장 간단한 통합 방법은 Valkey 프로세스를 하나만 띄우고 역할별로 논리 DB 번호(`0번` 인증, `1번` 캐시 등)만 나누는 것입니다. 하지만 Redis와 Valkey에서 논리 DB 번호는 키 이름 공간만 나눌 뿐 단일 스레드 이벤트 루프와 `maxmemory`, `maxmemory-policy`, 디스크 저장 설정, 재시작 범위를 모두 프로세스 전체에서 공유합니다. 한 프로세스 안에서는 역할별로 `noeviction`과 `volatile-lru`를 따로 줄 수 없어 캐시 데이터가 갑자기 늘어나는 날 인증 블랙리스트 저장이 막히거나 키가 밀려날 위험이 남습니다.

인스턴스 크기 역시 네 역할의 데이터 메모리 한도 합계(`192 + 256 + 96 + 96 = 640MiB`)만 보고 `1GiB` 이하인 `t4g.micro`로 잡을 수는 없었습니다. OS 커널과 컨테이너 런타임이 쓰는 기본 메모리에 더해, RDB 스냅샷이나 AOF 파일을 다시 쓸 때 백그라운드 자식 프로세스를 `fork()`하면서 늘어나는 Copy-on-Write 메모리 여유분까지 감당해야 OOM을 피할 수 있기 때문입니다.

그래서 `2GiB` 메모리를 가진 `t4g.small` 한 대 위에서 네 역할을 별도 Valkey 컨테이너 프로세스와 포트, 비밀번호, 보안 그룹 인바운드 규칙, Linux `cgroup` 메모리 상한(`systemd MemoryMax`), 암호화 EBS 볼륨 경로로 나눴습니다.

![단일 Private EC2 내부 네 프로세스와 볼륨 격리](../../.gitbook/assets/valkey-four-processes.svg)

| 프로세스 역할 (포트) | `maxmemory` (`MemoryMax`) | 키 정리 정책 및 디스크 저장 | 분리한 이유 |
| --- | ---: | --- | --- |
| 운영 인증 (`6379`) | `192MiB` (`320M`) | `noeviction`, 전용 암호화 EBS에 AOF(`everysec`) + RDB | 캐시 증가나 디스크 쓰기와 상관없이 토큰 차단 키 보호 |
| 운영 캐시 (`6380`) | `256MiB` (`384M`) | `volatile-lru`, 별도 공유 암호화 EBS에 AOF + RDB | 메모리가 차면 TTL이 걸린 오래된 캐시부터 정리 |
| Stage (`6381`) | `96MiB` (`160M`) | `volatile-lru`, 공유 EBS 아래 별도 폴더에 RDB | 부하 테스트 트래픽이 운영 메모리를 침범하지 못하게 차단 |
| 개발 (`6382`) | `96MiB` (`160M`) | `volatile-lru`, 공유 EBS 아래 별도 폴더에 RDB | 개발 스택 보안 그룹의 접근 포트를 운영 포트와 분리 |

Valkey 설정의 `maxmemory` 외에도 클라이언트 출력 버퍼나 `fork()` 메모리 증가가 호스트 전체를 위협하지 못하도록 각 `systemd` 유닛에 `MemoryMax` 상한을 한 겹 더 걸었습니다.

## `/dev/shm` 메모리 설정 주입과 위험 명령 막기

역할마다 다른 네 개의 비밀번호가 Terraform state나 EC2 `user_data`, 혹은 디스크 위의 평문 설정 파일에 남지 않도록 기동 방식을 분리했습니다. 각 프로세스의 `ExecStartPre` 스크립트가 시작 직전에 AWS SSM `SecureString`에서 해당 역할의 비밀번호만 읽어 메모리 기반 파일시스템(`tmpfs`)인 `/dev/shm` 아래에 `0400` 권한으로 `valkey.conf`를 만들고, 프로세스가 내려갈 때(`ExecStopPost`) 바로 지우는 구조입니다.

```bash
runtime_dir="/dev/shm/redis-platform/$role"
install -d -o 999 -g 999 -m 0700 "$runtime_dir"

password="$(aws ssm get-parameter \
  --region "$AWS_REGION" \
  --name "$PASSWORD_PARAMETER" \
  --with-decryption \
  --query 'Parameter.Value' \
  --output text)"

config_file="$(mktemp "$runtime_dir/valkey.conf.XXXXXX")"
cat >"$config_file" <<EOF
bind 0.0.0.0
protected-mode yes
port $PORT
dir /data
appendonly $APPENDONLY
maxmemory $MAXMEMORY
maxmemory-policy $MAXMEMORY_POLICY
requirepass $password
rename-command FLUSHALL ""
rename-command FLUSHDB ""
rename-command KEYS ""
rename-command CONFIG ""
rename-command SHUTDOWN ""
rename-command REPLICAOF ""
EOF

unset password
chown 999:999 "$config_file"
chmod 0400 "$config_file"
mv -f "$config_file" "$runtime_dir/valkey.conf"
```

설정 파일을 만들 때 `FLUSHALL`, `FLUSHDB`, `KEYS`, `CONFIG`, `SHUTDOWN`, `REPLICAOF` 같은 위험한 관리 명령은 빈 문자열로 바꿔 놓아 접속 권한이 있는 클라이언트라도 데이터를 한꺼번에 날리거나 설정을 바꿀 수 없게 막았습니다.

## Redis `6.2`와 Valkey 사이에서 `DUMP` 바이트 비교가 실패한 이유

운영 중이던 서버에는 이미 만료 시간이 살아 있는 인증 키와 캐시 키가 실시간으로 읽히고 쓰이고 있었습니다. 클라이언트를 넘기기 전에 첫 복사본이 똑같이 들어갔는지 확인하려고 기존 Redis `6.2`와 새 Valkey 양쪽에서 `DUMP` 명령으로 바이트 값을 뽑아 비교했는데, 캐시 키 `100여 개` 전부가 불일치로 나왔습니다. 이어서 인증 키를 옮길 때는 Redis `6.2`에서 뽑은 `DUMP` 데이터를 새 Valkey의 `RESTORE` 명령이 버전 차이로 거부하며 복사가 멈췄습니다.

원인은 `DUMP` 결과물의 내부 구조에 있었습니다. Redis 계열 엔진의 `DUMP` 출력은 키에 담긴 순수 데이터만 내보내는 게 아니라 맨 끝에 엔진 내부의 RDB 직렬화 버전 번호와 `CRC64` 체크섬을 함께 붙여 돌려줍니다. 원본이 Redis `6.2`이고 옮겨 갈 곳이 상위 포맷을 쓰는 Valkey이다 보니 저장된 실제 값이 똑같아도 직렬화 버전 표시와 체크섬 바이트가 달라질 수밖에 없었고, `DUMP` 바이트 비교로는 데이터가 제대로 넘어갔는지 확인할 수 없었습니다.

아직 클라이언트 연결을 넘기기 전이었기에 복사하고 비교하는 방식을 바이트 덤프 대신 실제 저장된 값 기준으로 바꿨습니다.

* 키마다 `TYPE`을 먼저 읽어 자료형(`string`, `set`, `hash`, `list`, `zset`)에 맞는 명령으로 실제 값을 읽고 새로 쓴 뒤 `PEXPIRE`로 남은 만료 시간을 다시 걸어 주었습니다.
* 비교할 때는 자료형별 값이 똑같은지 확인한 뒤, 두 서버를 차례로 조회할 때 생기는 시간차를 감안해 양쪽의 남은 만료 시간(`PTTL`) 차이가 `3초` 이내인지 모두 대조했습니다.
* 운영 인증(`6379`)은 전환 도중 토큰 차단 공백이 생기지 않도록 양쪽 동시 쓰기부터 먼저 적용한 뒤 키 복사와 읽기 전환을 거쳐 옮겼습니다.

최종 전환 시점에 운영 인증 키 `600여 개`와 캐시 키 `100여 개`가 빠진 것 없이 값과 남은 만료 시간 모두 일치하는 것을 확인한 뒤, 기존 EC2 세 대의 연결 클라이언트가 `0`으로 내려간 것을 보고 이전 인스턴스를 종료했습니다.

프로세스와 볼륨을 나눴더라도 EC2 한 대와 단일 가용 영역 위에 네 프로세스를 함께 올린 이상, 호스트를 재부팅하거나 가용 영역 자체에 문제가 생기면 네 역할이 함께 멈추는 물리적 한계는 남습니다. 이 타협점을 전제로 개발 프로세스 하나만 재시작했을 때 나머지 세 프로세스의 연결이 끊기지 않는지 확인하고, 암호화 EBS 스냅샷을 다른 가용 영역에서 볼륨으로 살려 내는 복구 절차까지 미리 테스트해 두었습니다.
