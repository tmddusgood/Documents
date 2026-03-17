---
description: DNS resolution과 실제 연결 성공을 분리해 Service Discovery 문제를 진단해보자
---

# DNS가 되는데 요청은 왜 실패할까?

## Service Discovery의 역할

분산 환경에서 task의 IP는 배포와 장애 복구에 따라 바뀐다. 호출자가 IP를 직접 저장하지 않고 논리적인 service name으로 endpoint를 찾게 하는 것이 service discovery다.

ECS Service Discovery는 AWS Cloud Map과 private DNS namespace를 사용해 task endpoint를 등록할 수 있다.

```text
integration.service.local
  -> private DNS
  -> running task endpoint
```

DNS 이름이 resolve된다는 사실은 endpoint를 찾았다는 뜻이다. 실제 요청이 성공한다는 뜻은 아니다.

## 연결은 여러 단계를 지난다

```mermaid
flowchart LR
    App["Caller"] --> DNS["DNS Resolution"]
    DNS --> Route["Route"]
    Route --> SG["Security Group"]
    SG --> Port["Listening Port"]
    Port --> AppHealth["Application"]
```

각 단계는 다른 증상을 만든다.

| 증상 | 먼저 볼 계층 |
| --- | --- |
| 이름을 찾을 수 없음 | namespace, DNS, resolver, record |
| IP는 나오지만 connect timeout | route, security group, NACL |
| connection refused | 잘못된 port, process 미기동 |
| 연결 후 read timeout | application, downstream, timeout budget |
| HTTP error response | 인증, route, domain logic |

`curl`이 멈춘다는 표현만으로는 계층을 구분하기 어렵다. DNS, TCP와 HTTP를 따로 검사해야 한다.

## DNS부터 확인하기

같은 VPC 또는 연결된 network 안에서 조회한다.

```bash
getent hosts integration.service.local
dig integration.service.local
```

확인할 내용은 다음과 같다.

* 기대한 private namespace를 조회하는가
* 현재 실행 중인 task endpoint가 반환되는가
* A record와 SRV record 중 어떤 형태인가
* DNS cache와 TTL이 변경을 늦추고 있지 않은가
* caller가 사용하는 resolver가 private hosted zone을 볼 수 있는가

로컬 노트북에서 private DNS를 조회할 수 없다고 해서 service discovery가 고장 난 것은 아니다. VPC resolver에 접근 가능한 실행 환경에서 확인해야 한다.

## TCP 연결을 분리해 확인하기

DNS가 정상이라면 application path보다 port 연결부터 확인한다.

```bash
nc -vz integration.service.local service-port
curl --connect-timeout timeout-value http://integration.service.local:service-port/health
```

connect timeout은 packet이 목적지까지 도달하지 못하거나 응답이 돌아오지 않는 상황에 가깝다. security group inbound source와 port, subnet route, NACL을 확인한다.

connection refused는 endpoint까지 도달했지만 해당 port를 듣는 process가 없을 가능성이 크다. container port, application bind address와 task definition port mapping을 확인한다.

## Security Group은 양쪽에서 읽기

Security Group은 stateful이므로 허용된 outbound 요청의 return traffic은 자동으로 허용된다. 하지만 최초 연결에는 source의 outbound와 destination의 inbound가 모두 맞아야 한다.

```text
Caller task security group
  outbound -> Destination port

Destination task security group
  inbound <- Caller security group
```

IP CIDR보다 source security group을 참조하면 task IP가 바뀌어도 정책을 유지하기 쉽다. 단, 서로 다른 VPC나 network 연결 방식에 따라 security group reference 지원 조건을 확인해야 한다.

## Health와 DNS 등록의 관계

Service Discovery record가 있다는 이유만으로 application이 준비되었다고 단정할 수 없다. container health와 ECS task state를 기반으로 Cloud Map health가 갱신되도록 구성하고, application이 traffic을 받을 수 있는 시점을 health check에 반영한다.

DNS cache 때문에 deregister된 endpoint가 잠시 남을 수 있다. client는 하나의 IP에 영구적으로 연결하지 않고 connection 재생성과 실패 처리를 고려해야 한다.

## Load Balancer와 Service Discovery의 차이

Service Discovery는 endpoint를 찾는다. Load Balancer는 요청을 받아 healthy target으로 분배한다.

```text
Service Discovery
  caller -> task endpoint 직접 연결

Load Balancer
  caller -> load balancer -> healthy target
```

내부 호출에 DNS discovery를 사용하면 중간 load balancer 비용과 hop을 줄일 수 있지만, client-side timeout, retry와 endpoint 변화에 대한 책임이 커진다. L7 routing, 인증서 종료와 중앙 health 분배가 필요하면 internal load balancer나 service mesh를 검토할 수 있다.

## 진단 순서를 고정하자

문제가 발생할 때 다음 순서로 좁힌다.

```text
record 존재
  -> 현재 task endpoint와 일치
  -> network route
  -> security group / NACL
  -> port listening
  -> health endpoint
  -> application route와 인증
  -> downstream dependency
```

처음부터 application log만 보면 connect 이전에 막힌 문제를 찾을 수 없다. 반대로 DNS 조회 성공만 보고 network가 정상이라고 판단해서도 안 된다.

## 결론을 내려보자

Service Discovery 장애는 DNS 문제로만 볼 수 없다.

* DNS는 endpoint 발견만 담당한다.
* TCP 연결은 route와 접근 제어를 통과해야 한다.
* HTTP 응답은 application 준비와 인증에 달려 있다.
* health와 DNS cache 사이에는 시간 차가 있을 수 있다.
* 진단은 DNS, L3/L4, application 순서로 분리한다.

### 참고

* [Amazon ECS Service Discovery](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-discovery.html)
