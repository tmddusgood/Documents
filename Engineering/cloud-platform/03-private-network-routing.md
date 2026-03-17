---
description: Private Subnet의 task가 내부망과 인터넷으로 나가는 경로를 계층별로 추적해보자
---

# Private Subnet의 Outbound 경로 추적하기

## Private Subnet은 인터넷을 사용할 수 없을까?

Subnet이 private이라는 말은 보통 Internet Gateway로 직접 향하는 route가 없다는 뜻이다. Private Subnet의 resource도 NAT Gateway 또는 proxy를 통해 인터넷의 API를 호출할 수 있다.

```mermaid
flowchart LR
    Task["Private Task"] --> RT["Private Route Table"]
    RT --> NAT["NAT Gateway"]
    NAT --> IGW["Internet Gateway"]
    IGW --> API["Public API"]
```

같은 task라도 목적지에 따라 다른 route를 사용할 수 있다.

```text
VPC CIDR          -> local
connected network -> peering / transit gateway / VPN
public destination -> NAT gateway
```

가장 구체적인 prefix가 우선되므로 default route만 보고 모든 traffic이 NAT를 지난다고 판단하면 안 된다.

## Outbound 경로를 구성하는 요소

| 계층 | 확인 내용 |
| --- | --- |
| DNS | 목적지가 public IP인지 private IP인지 |
| Task ENI | 실제 source private IP와 security group |
| Subnet | ENI가 속한 subnet |
| Route Table | 목적지 CIDR과 next hop |
| NAT | public egress address와 상태 |
| Security Group | task outbound 허용 |
| NACL | 양방향 ephemeral traffic 허용 |
| Remote | allowlist, firewall, TLS와 application 정책 |

요청 실패를 application 문제로 보기 전에 이 경로를 한 단계씩 확인한다.

## 목적지 IP부터 확인하기

같은 hostname이 환경에 따라 public 또는 private IP를 반환할 수 있다. split-horizon DNS를 사용하면 VPC 안과 밖의 결과도 다를 수 있다.

```bash
getent hosts api.example.com
```

private IP가 반환되면 NAT가 아니라 peering, VPN 또는 Transit Gateway route를 사용할 가능성이 있다. public IP라면 private route table의 default route를 확인한다.

## 실제 Task ENI를 추적하기

`awsvpc` network mode에서는 task마다 ENI가 할당된다. container instance의 security group이나 subnet만 확인해서는 실제 경로를 놓칠 수 있다.

```text
ECS Service
  -> Running Task
  -> Attachment
  -> Task ENI
  -> Private IP / Subnet / Security Group
```

문제가 특정 task에서만 발생한다면 task가 서로 다른 subnet에 배치되었는지, subnet별 route와 NAT 구성이 같은지 비교한다.

## NAT Allowlist는 무엇을 전달해야 할까?

외부 API가 source IP allowlist를 사용하면 task private IP가 아니라 NAT의 public egress IP가 보인다. 여러 private subnet이 서로 다른 NAT를 사용한다면 task placement에 따라 egress IP도 달라질 수 있다.

운영 정책은 다음 중 하나를 택해야 한다.

* 가능한 NAT egress IP를 모두 allowlist에 등록한다.
* egress를 중앙 NAT 또는 proxy로 고정한다.
* workload가 사용하는 subnet을 제한한다.
* private connectivity를 별도로 구성한다.

한 번의 `curl`에서 관측한 IP 하나만 전달하면 다른 subnet에 배치된 task가 실패할 수 있다.

## Security Group과 NACL의 차이

Security Group은 stateful이고 ENI에 연결된다. NACL은 subnet 경계에서 stateless하게 동작하므로 요청과 응답 규칙을 각각 확인해야 한다.

대부분의 단순 환경에서는 Security Group이 주요 제어 지점이지만, 특정 subnet에서만 timeout이 발생하면 NACL의 ephemeral port 범위도 확인한다.

## Inbound와 Outbound를 섞지 않기

내부 진단 instance에서 task로 직접 연결하는 경로와 task가 외부 API로 나가는 경로는 별개다.

```text
진단 instance -> task
  destination task security group inbound 필요

task -> public API
  task security group outbound와 NAT route 필요
```

내부 `curl`이 timeout이라고 해서 task의 인터넷 outbound도 실패한다고 결론 내릴 수 없다. 서로 다른 방향과 정책을 따로 검증한다.

## 안전한 진단 위치

private service를 확인하기 위해 임시로 public inbound를 열 필요는 없다.

다음 위치를 사용할 수 있다.

* ECS Exec로 task 내부에서 실행
* 같은 security boundary의 debug task
* SSM으로 접속한 private instance
* 제한된 source security group을 가진 진단 host

진단이 끝난 뒤 임시 rule과 resource를 제거하는 절차도 함께 둔다.

## Flow Log와 Application Log를 함께 보기

VPC Flow Logs는 network interface 사이의 허용·거부 흐름을 확인하는 데 유용하다. 하지만 HTTP path나 application error는 알 수 없다.

```text
DNS result
  + VPC Flow Log
  + NAT metric
  + load balancer / proxy log
  + application log
```

계층별 시간을 맞춰보면 packet이 도착하지 않은 것인지, 도착했지만 application이 늦게 응답한 것인지 구분할 수 있다.

## 결론을 내려보자

Private Subnet의 network 문제는 "인터넷이 된다/안 된다"로 단순화하기 어렵다.

* destination IP에 따라 가장 구체적인 route가 선택된다.
* `awsvpc`에서는 task ENI를 기준으로 subnet과 security group을 본다.
* 외부 allowlist에는 실제 egress 지점을 반영한다.
* inbound 진단과 outbound 호출을 별개의 흐름으로 검증한다.
* network log와 application log를 같은 시간축에서 비교한다.

### 참고

* [AWS NAT Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
* [Amazon ECS task networking with awsvpc](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking-awsvpc.html)
