---
description: ECS 시절 배포 때마다 몇 건씩 찍히던 5xx 에러의 원인을 TCP Keep-Alive 타임아웃 역전과 디스커버리 전파 시차에서 찾고, EKS의 ClusterIP와 종료 유예 순서로 해결한 기록입니다.
---

# ECS 배포 때마다 나던 5xx가 EKS 전환 뒤 사라진 이유

ECS로 서비스를 운영하던 시절에는 롤링 배포를 돌릴 때마다 매번 `5xx` 에러가 몇 건씩 찍혔습니다. 장애 경보가 울릴 만큼 큰 숫자는 아니었지만 배포가 지나간 자리에 습관처럼 남는 에러였습니다.

EKS로 트래픽을 모두 옮긴 뒤부터는 배포 구간에서 이 에러가 더 이상 보이지 않았습니다. 단순히 쿠버네티스로 옮겼다고 저절로 사라진 것은 아니었습니다. 기존 ECS 설정을 뜯어보며 찾아낸 연결 종료 시차와 Keep-Alive 타임아웃 역전 문제를 EKS 워크로드 기본 설정에 맞춰 순서대로 메운 결과였습니다.

## ECS 배포 구간에서 연결이 끊기던 두 지점

기존 ECS 환경에서 배포 중 요청이 실패할 만한 틈은 내부 서비스 호출 구간과 외부 ALB 진입 구간 양쪽에 모두 열려 있었습니다.

가장 직접적인 원인은 **내부 API 서비스들의 디스커버리 방식과 너무 빠른 `SIGTERM`**이었습니다. 외부 진입점인 공용 Gateway만 ALB 뒤에 있었고, 뒤쪽 내부 API 서비스들은 ALB 없이 AWS Cloud Map 프라이빗 DNS(`A` 레코드, `TTL 10초`)로만 연결되어 있었습니다.

```mermaid
sequenceDiagram
    participant GW as 공용 Gateway
    participant DNS as Cloud Map DNS (TTL 10초)
    participant Old as 종료 중인 구 ECS 태스크
    Note over Old: 배포 교체 시작과 동시에 즉시 SIGTERM 수신
    Old->>Old: Graceful shutdown 진입 (신규 연결 거절)
    GW->>DNS: 내부 서비스 조회 (남은 DNS TTL 및 기존 Keep-Alive 연결 유지)
    GW->>Old: 구 태스크 IP로 신규 요청 전송
    Old-->>GW: 연결 거절로 클라이언트에 5xx 반환
```

내부 서비스 자체에는 Spring의 `graceful shutdown(30초)`이 켜져 있었지만, 그건 이미 받아 둔 요청을 마저 처리해 줄 뿐 `SIGTERM`을 받은 순간부터 새로 들어오는 연결은 거절합니다. 앞단에 ALB가 없는 ECS 서비스에는 타깃 등록 해제 대기(`deregistration_delay`)도, 쿠버네티스의 `preStop` 같은 전파 유예 훅도 없었습니다. 구 태스크는 즉시 문을 닫는데 호출자인 Gateway 쪽에는 Cloud Map DNS의 `10초` 캐시와 이미 맺어 둔 Keep-Alive TCP 소켓이 살아 있었으니, 그 시차 동안 구 태스크로 날아간 요청들이 매번 `5xx`로 떨어졌습니다.

외부 ALB와 공용 Gateway 사이에도 **Keep-Alive 유휴 타임아웃 역전**이 숨어 있었습니다.

외부 ALB의 `idle_timeout`은 `60초`였는데 Gateway의 `server.netty.idle-timeout`은 `30초`로 잡혀 있었습니다. HTTP Keep-Alive 구간에서는 항상 뒤쪽 서버의 유휴 타임아웃이 앞단 로드밸런서보다 길어야 합니다. 뒤쪽 Netty가 `30초` 만에 먼저 `TCP FIN`을 보내 소켓을 닫는 바로 그 찰나에 앞단 ALB가 아직 살아 있는 유휴 연결인 줄 알고 새 요청을 밀어 넣으면 연결이 리셋(`RST`)되면서 ALB가 자체적으로 `502 Bad Gateway`를 반환합니다.

이 `502`는 요청이 Gateway 프로세스에 닿기도 전에 ALB에서 끊긴 실패입니다. 그래서 애플리케이션이 직접 응답한 횟수만 세는 Prometheus의 `http_server_requests_seconds_count` 대시보드에는 `5xx`가 `0건`으로 보였고, CloudWatch의 ALB 자체 `5xx`와 접근 로그를 열어야만 잡을 수 있었습니다.

ECS 안에서도 Service Connect 사이드카를 붙이거나 내부 ALB를 따로 두고, 엔트리포인트 래퍼 스크립트로 `SIGTERM` 전달을 늦추면 같은 문제를 줄일 수는 있었습니다. 다만 이미 커스텀 배치 Lambda와 스무 개가 넘는 배포 셸 스크립트가 얽혀 있던 ECS 위에 회사 전용 래퍼를 한 겹 더 얹기보다, 전환을 앞둔 EKS의 표준 생명주기 설정으로 한 번에 정리하는 쪽을 택했습니다.

## `ClusterIP` 전환 뒤에 마주친 L4 Keep-Alive 편중

EKS로 옮기면서 내부 서비스 디스커버리는 Cloud Map DNS 대신 고정 가상 IP를 갖는 쿠버네티스 `ClusterIP` Service로 바꿨습니다. 그런데 전환 전 `105 RPS` 부하 시험에서 내부 서비스 파드를 `2개`에서 `4개`로 스케일 아웃해 보았더니, 새로 뜬 파드 두 개에는 요청이 거의 들어가지 않고 기존 파드 두 개만 계속 바쁘게 도는 현상이 나타났습니다.

원인은 쿠버네티스 `ClusterIP`의 동작 계층에 있었습니다. `kube-proxy`(iptables/IPVS)가 관리하는 `ClusterIP`는 L7 HTTP 프록시가 아니라 **L4 TCP 연결이 처음 맺어질 때(`SYN`)만** 뒤쪽 파드 중 하나를 골라 연결해 줍니다. 한 번 열린 TCP 연결을 Gateway의 Netty 커넥션 풀이 Keep-Alive로 계속 재사용하면, 새 파드가 추가되어 EndpointSlice에 등록되더라도 새 TCP 연결을 맺지 않는 한 기존 파드로만 요청이 계속 흘러갑니다.

이 특성은 배포할 때도 똑같이 문제가 됩니다. 파드가 종료 절차에 들어가 서비스 엔드포인트 목록에서 빠지더라도 이미 맺어져 있던 TCP 연결이 살아 있으면 그 소켓으로 요청이 더 들어올 수 있습니다.

Gateway의 내부 호출용 Netty 커넥션 풀에 최대 수명(`maxLifeTime=5s`)과 정리 주기(`evictionInterval=1s`)를 걸어 해결했습니다. 처음 `30초` 수명으로 시험해 새 파드로 트래픽이 퍼지는 것을 확인한 뒤 편중을 더 줄이기 위해 `5초`까지 낮췄습니다. 이렇게 두면 스케일 아웃 직후 `5초` 안에 새 파드로 요청이 고르게 나뉠 뿐 아니라, 배포 시에도 뒤쪽 파드의 `preStop` 대기 시간 안에 옛 파드를 향하던 Keep-Alive 소켓이 모두 자연스럽게 닫히고 새 파드 쪽으로 재연결됩니다.

## 종료 신호와 타임아웃이 서로 앞지르지 않게 맞춘 순서

내부 커넥션 수명을 맞춘 뒤 외부 ALB부터 컨테이너 종료까지 이어지는 시간 값들이 서로 역전되지 않도록 순서를 고정했습니다.

| 구간 | 과거 ECS 설정 | 변경한 EKS 설정 |
| --- | --- | --- |
| 내부 디스커버리와 풀 수명 | Cloud Map DNS (`TTL 10초`), 풀 수명 무제한 | `ClusterIP` Service + Netty 풀 `maxLifeTime=5s`, `evictionInterval=1s` |
| 종료 전 전파 유예 | 없음 (즉시 `SIGTERM`) | 모든 서비스 공통 `preStop: sleep 10` |
| 앱 종료 대기와 파드 유예 | Gateway `20초`, 컨테이너 기본 `30초` | 앱 `graceful`(`610초` / `120초` / `30초`)보다 파드 유예(`660초` / `150초` / `60초`)를 더 길게 배치 |
| 외부 ALB와 Gateway 유휴 연결 | ALB `60초`, Gateway `30초` (역전) | ALB `60초`, Gateway `SERVER_NETTY_IDLE_TIMEOUT=75s` |
| ALB 타깃 등록과 해제 | `deregistration_delay 30초`, `minReadySeconds` 없음 | `deregistration_delay 630초`, `PodReadinessGate`, `minReadySeconds: 30` |

파드가 내려갈 때는 `preStop: sleep 10`이 먼저 실행됩니다. EndpointSlice 제거와 ALB 타깃 해제 신호가 비동기로 전파되고 앞단의 `5초` 수명 Keep-Alive 연결이 빠져나가는 `10초` 동안 컨테이너는 `SIGTERM`을 받지 않은 채 정상 응답을 유지합니다. 그 뒤에야 `SIGTERM`이 들어가 이미 진행 중인 요청만 마무리합니다. 최대 `600초`가 걸리는 외부 연동 경로가 중간에 잘리지 않도록 ALB 해제 대기(`630초`), Spring 종료 대기(`610초`), 쿠버네티스 강제 종료 유예(`660초`) 순으로 여유를 두었고, 클러스터 내부에서 `90초` 걸리는 요청을 흘려보내는 도중 파드를 내리는 시험으로 응답이 `200`으로 끝난 뒤 종료되는 것을 확인했습니다.

반대로 새 파드가 올라올 때는 네임스페이스에 `elbv2.k8s.aws/pod-readiness-gate-inject=enabled`를 켜서 쿠버네티스의 컨테이너 준비 완료만이 아니라 **외부 ALB 타깃 그룹에서 실제로 `healthy` 등록이 끝난 시점**까지 기다리게 했습니다. 거기에 `minReadySeconds: 30`을 더해 새 파드가 `30초` 동안 안정적으로 요청을 받은 뒤에야 다음 구 파드를 내리도록 묶었습니다.

## 타협한 비용과 여전히 따로 봐야 하는 지표

전환 이후 네 서비스를 차례로 교체하는 운영 배포 구간에서 CloudWatch ALB 자체 `5xx`와 `TargetConnectionError`는 `0건`으로 안정됐습니다.

물론 공짜로 얻은 것은 아닙니다. 내부 커넥션 풀의 최대 수명을 `5초`로 줄인 만큼 서비스 간 TCP 핸드셰이크를 이전보다 자주 치르는 약간의 오버헤드를 감수하고 빠른 부하 분산과 안전한 드레이닝을 택한 타협입니다. 또한 이 구조가 막아 주는 것은 어디까지나 **정상 롤링 교체 과정의 연결 단절**뿐입니다. 배포 직후 애플리케이션 코드나 DB 문제로 나는 `Target 500`이나, 파드가 기동 직후 readiness를 통과했다 실패하기를 반복(flapping)하며 만드는 오류까지 막아 주지는 못하므로 배포 뒤에는 항상 애플리케이션 메트릭과 CloudWatch ALB `5xx`를 함께 대조하고 있습니다.
