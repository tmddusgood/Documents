---
description: Private 서브넷의 외부 패킷이 NAT를 타는 원리와 라우팅 테이블의 경로 우선순위 규칙을 바탕으로, 일일 NAT 처리량을 급증시킨 S3 스냅샷 복구 경로와 Gateway Endpoint 구성을 다룹니다.
---

# S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유

지나간 애플리케이션 로그를 다시 조회할 일이 생겨 S3에 보관해 두었던 여러 달 치 Elasticsearch 스냅샷을 클러스터로 한꺼번에 복원한 적이 있습니다. 복원 작업 자체는 별다른 오류 없이 끝났는데, 다음 날 AWS 청구 내역을 열어 보니 평소 잠잠하던 `EC2-Other` 일일 비용이 두 배 넘게 뛰어 있었습니다.

백업 데이터를 디스크에 대량으로 풀어 넣은 작업 직후였기 때문에 처음에는 당연히 EBS `gp3` 볼륨 사용량이 늘어난 결과라고 생각했습니다. 하지만 Cost Explorer에서 전날과 복원 당일의 `EC2-Other`를 세부 `USAGE_TYPE`별로 쪼개 비교해 보니 불필요한 볼륨을 정리한 EBS `gp3` 비용은 오히려 줄어 있었고, 늘어난 요금의 약 `90%`가 **NAT Gateway 데이터 처리량(`NatGateway-Bytes`)** 한 줄에서 나오고 있었습니다.

평소 하루 `30GB` 남짓이던 NAT 통과 데이터양이 스냅샷을 복원한 날 약 `470GB`로 `15배` 가까이 뛰었고, 가용 영역 간 데이터 전송량 역시 `240GB`대에서 `1TB` 넘게 함께 불어나 있었습니다.

> **목차**
> 1. 같은 리전 S3인데 왜 다른 가용 영역의 NAT를 거쳤을까?
> 2. Interface Endpoint 대신 Gateway Endpoint를 고른 이유
> 3. 빠지는 서브넷이 없도록 묶은 라우팅 테이블 연결 코드

## 1. 같은 리전 S3인데 왜 다른 가용 영역의 NAT를 거쳤을까?

### 1-1. 공인 IP 대역을 쓰는 S3와 Private 서브넷의 기본 경로

스냅샷 원본이 들어 있던 S3 버킷과 Elasticsearch 노드는 모두 같은 서울 리전(`ap-northeast-2`)에 있었습니다. 그런데도 수백 기가바이트가 외부 인터넷으로 나갈 때 쓰는 NAT Gateway를 거친 이유는 S3의 주소 체계와 Private 서브넷의 라우팅 구조에 있었습니다.

보안을 위해 데이터베이스나 검색 노드가 들어가는 **Private 서브넷**에는 외부에서 직접 접근할 수 있는 공인 IP를 부여하지 않습니다. 공인 IP가 없는 내부 서버가 바깥의 공인 IP 서버와 통신할 때는 Public 서브넷에 떠 있는 **NAT Gateway**가 중간에서 출발지 주소를 자신의 공인 IP로 바꿔 패킷을 내보내고 응답을 다시 내부 서버로 전달해 줍니다.

여기서 핵심은 Amazon S3가 VPC 안쪽의 내부 서비스가 아니라 **리전별 공인 IP 대역을 쓰는 외부 엔드포인트**라는 점입니다. 서브넷의 라우팅 테이블에는 기본적으로 VPC 내부 대역(`10.x.x.x` 등)을 제외한 나머지 모든 목적지(`0.0.0.0/0`)를 NAT Gateway로 보내라는 규칙이 적혀 있으므로, S3로 가는 별도 경로를 적어 두지 않으면 같은 서울 리전 S3로 가는 패킷이라도 전부 `0.0.0.0/0` 규칙에 걸려 NAT Gateway로 향하게 됩니다.

```mermaid
flowchart LR
    S3["같은 리전 S3 스냅샷 버킷 (공인 IP 대역)"] -->|"복원 데이터 유입 (일 약 470GB)"| NAT["AZ-b 단일 NAT Gateway (GB당 처리 과금)"]
    NAT -->|"가용 영역 간 전송 과금 포함"| Node["AZ-a / AZ-b Private 서브넷 검색 노드"]
    S3 -.->|"Prefix List(pl-*) 경로로 우회 (처리 요금 없음)"| EP["S3 Gateway VPC Endpoint"]
    EP -.-> Node
```

*별도 엔드포인트 경로가 없으면 같은 리전 S3에서 내려받는 대용량 응답 데이터도 공인 IP 기본 경로를 따라 단일 NAT Gateway를 통과하며 과금됩니다.*

### 1-2. 응답 데이터 과금과 단일 NAT Gateway의 가용 영역 교차

검색 노드가 스냅샷 조각을 달라고 S3로 보낸 HTTP 요청 패킷 자체는 아주 작았습니다. 요금을 키운 건 그 응답으로 쏟아져 내려온 수백 기가바이트짜리 스냅샷 데이터였습니다. NAT Gateway는 밖으로 나가는 바이트뿐 아니라 그 연결을 타고 밖에서 안으로 들어오는 응답 바이트에도 똑같이 기가바이트당 처리 요금을 매깁니다.

CloudWatch에서 바깥에서 NAT로 들어온 시간별 데이터양(`BytesInFromDestination`)을 뽑아 복원 작업 로그와 맞춰 보니, 인덱스를 연달아 끌어오던 몇 시간 동안만 시간당 `130~170GB`씩 들어왔고 복원이 끝나자마자 시간당 수 `GB` 수준으로 바로 내려와 있었습니다. 게다가 당시 비용을 아끼려고 `AZ-b` 한 곳에만 단일 NAT Gateway를 두고 있었기 때문에, `AZ-a`에 떠 있던 검색 노드로 들어오는 복원 데이터와 노드 간 샤드 복제 트래픽이 겹치며 가용 영역 간 전송량까지 함께 늘어난 구조였습니다.

## 2. Interface Endpoint 대신 Gateway Endpoint를 고른 이유

### 2-1. 기존 제휴사 고정 IP 유지 조건과 두 엔드포인트 비교

원인을 찾은 뒤 경로를 손보려 할 때 먼저 고려한 것은 외부 제휴사 연동이었습니다. 외부 제휴사 방화벽 허용 목록에 이미 기존 NAT Gateway의 고정 공인 IP(EIP)가 등록되어 있었기 때문에 바깥으로 나가는 기본 인터넷 경로는 그대로 유지하는 편이 안전했습니다. 또한 어쩌다 한 번 도는 대량 복원 요금을 아끼겠다고 매달 고정비가 새로 나가는 구성을 보태는 것도 맞지 않았습니다.

VPC 내부 서버가 인터넷을 거치지 않고 AWS 서비스와 통신하게 해 주는 두 가지 VPC Endpoint를 이 기준으로 비교했습니다.

* **Interface VPC Endpoint(PrivateLink) 제외**: 서브넷 안에 가상 네트워크 카드(ENI)와 내부 Private IP를 새로 만들고 DNS가 그 내부 IP를 가리키게 바꾸는 방식입니다. 온프레미스 망에서 경유해 부를 때는 유용하지만, 가용 영역별 ENI 시간당 유지비와 통과 데이터양에 따른 PrivateLink 요금이 따로 붙어 같은 리전 S3 조회 용도에는 맞지 않았습니다. (가용 영역마다 NAT Gateway를 추가하는 안도 고정비만 늘리고 GB당 처리 요금은 그대로 남으므로 제외했습니다.)
* **Gateway VPC Endpoint 선택**: 서브넷에 ENI를 만들지 않고 시간당 유지비와 GB당 데이터 처리 요금이 모두 무료입니다. 연결한 라우팅 테이블에 해당 리전 S3의 공인 IP 대역 묶음(**AWS 관리형 Prefix List, `pl-*`**)을 목적지로 하는 경로를 한 줄 추가하는 방식으로 동작합니다.

### 2-2. 기본 경로가 살아 있어도 S3 패킷만 엔드포인트로 빠지는 라우팅 규칙

그렇다면 라우팅 테이블에 기존 `0.0.0.0/0` 기본 경로(NAT Gateway)가 그대로 살아 있는데, 어떻게 제휴사로 가는 패킷은 NAT를 타고 S3로 가는 패킷만 엔드포인트로 빠질 수 있을까요?

> 네트워크 라우터는 한 목적지 주소에 여러 라우팅 규칙이 동시에 해당하면 주소 범위가 더 좁고 구체적인 규칙을 무조건 우선 선택합니다.

`0.0.0.0/0`은 모든 IP를 뜻하는 가장 넓은 규칙이고, `pl-*`에 담긴 S3 대역은 특정 IP 블록들만 지정한 훨씬 좁고 구체적인 규칙입니다. 따라서 목적지가 서울 리전 S3인 패킷은 두 규칙에 모두 해당하더라도 더 구체적인 `pl-*` 규칙을 따라 과금 없는 AWS 내부 망으로 곧장 빠지고, 그 밖의 외부 제휴사나 일반 인터넷으로 나가는 패킷만 기존대로 `0.0.0.0/0` 규칙을 타고 NAT 고정 IP로 나가게 됩니다.

## 3. 빠지는 서브넷이 없도록 묶은 라우팅 테이블 연결 코드

Gateway Endpoint를 붙일 때 자주 나오는 실수가 일부 서브넷의 라우팅 테이블만 손으로 적어 두어, 다른 가용 영역의 Private 서브넷에 뜬 노드가 여전히 `0.0.0.0/0` NAT 경로를 타게 남겨 두는 것입니다. 기존 VPC를 `data` 소스로 읽어 오는 네트워크 Terraform 모듈에서는 모든 Private 서브넷에 실제 연결된 라우팅 테이블 ID를 중복 없이 모아 한 번에 연결하도록 작성했습니다.

```hcl
data "aws_route_table" "existing_private" {
  for_each  = toset(local.discovered_private_subnet_ids)
  subnet_id = each.value
}

locals {
  private_route_table_ids = sort(distinct([
    for rt in data.aws_route_table.existing_private : rt.id
  ]))
}

resource "aws_vpc_endpoint" "s3" {
  count             = var.enable_s3_gateway_endpoint ? 1 : 0
  vpc_id            = data.aws_vpc.existing.id
  service_name      = "com.amazonaws.${var.aws_region}.s3"
  vpc_endpoint_type = "Gateway"
  route_table_ids   = local.private_route_table_ids
}
```

평소 하루 NAT 통과량은 `30GB` 안팎으로 크지 않고 이번처럼 수백 기가바이트짜리 스냅샷을 끌어올 때만 비용이 몰리는 구조였기 때문에, 코드를 작성한 당일 운영 VPC의 라우팅 테이블을 바로 바꾸지는 않고 활성화 변수(`enable_s3_gateway_endpoint`)를 기본 `false`로 두어 모듈에만 먼저 넣어 두었습니다. 실제 운영 VPC에서 줄어드는 폭은 다음 대량 스냅샷 복원 작업 전에 플래그를 켜고 NAT 유입량이 그대로 유지되는지 대조하는 단계로 남겨 두었습니다.

---

**이어서 읽으면 좋은 글**

* [운영 중인 VPC에 새 클러스터를 올릴 때와 콘솔 변경 뒤의 Terraform 정리](../gitops-and-iac/02-live-vpc-plan-and-terraform-drift.md): 기존 운영 VPC를 읽기 전용 `data` 소스로 참조해 변경 영향을 격리한 Terraform 운영 기준을 다룹니다.
* [평균 CPU 5%인 RDS의 메모리를 그대로 둔 이유와 스위치오버 뒤 남은 옛 연결](03-rds-downsizing-and-stale-pool.md): 클라우드 비용 내역을 지표와 대조해 안전하게 리소스 비용을 줄인 또 다른 사례를 다룹니다.
