---
description: 같은 리전 S3에서 Elasticsearch 스냅샷을 복원한 날 일일 NAT 처리량이 30GB대에서 약 470GB로 급증한 네트워크 경로를 추적하고, Interface Endpoint 대신 Prefix List 기반 Gateway Endpoint로 분리한 원리를 다룹니다.
---

# S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유

자체 운영 중이던 Elasticsearch 클러스터에 여러 달 치 애플리케이션 로그 스냅샷을 복원한 다음 날, AWS 청구 내역의 `EC2-Other` 일일 비용이 평소의 두 배 넘게 뛰었습니다. 백업 데이터를 디스크에 대량으로 풀어 넣은 작업 직후였기 때문에 처음에는 EBS `gp3` 볼륨 사용량이 늘어난 것으로 생각했습니다.

하지만 Cost Explorer에서 전날과 복원 당일의 `EC2-Other`를 세부 `USAGE_TYPE`별로 쪼개 비교해 보니 결과는 반대였습니다. 불필요한 볼륨을 정리한 덕분에 EBS `gp3` 비용은 오히려 전날보다 줄어 있었고, 늘어난 요금의 약 `90%`가 **NAT Gateway 데이터 처리량(`NatGateway-Bytes`)** 한 줄에서 나오고 있었습니다. 평소 하루 `30GB` 남짓이던 NAT 통과 데이터양이 스냅샷을 복원한 날 약 `470GB`로 `15배` 가까이 뛰었고, 가용 영역 간 데이터 전송량 역시 `240GB`대에서 `1TB` 넘게 함께 불어나 있었습니다.

## 같은 리전 S3인데 왜 다른 가용 영역의 NAT를 거쳤을까?

스냅샷 원본이 들어 있던 S3 버킷과 Elasticsearch 노드는 모두 같은 서울 리전(`ap-northeast-2`)에 있었습니다. 그런데도 수백 기가바이트가 외부 인터넷으로 나갈 때 쓰는 NAT Gateway를 거친 이유는 S3의 주소 구조와 VPC 라우팅 테이블 설정에 있었습니다.

Amazon S3의 기본 API 엔드포인트는 VPC 내부 Private IP가 아니라 리전별 공인 IP 대역을 씁니다. 공인 IP가 없는 Private 서브넷의 검색 노드가 S3에 스냅샷을 요청할 때, 서브넷 라우팅 테이블에 S3 전용 경로가 등록되어 있지 않으면 패킷은 기본 경로(`0.0.0.0/0`)를 따라 NAT Gateway로 나갑니다.

```mermaid
flowchart LR
    S3["같은 리전 S3 스냅샷 버킷 (공인 IP 대역)"] -->|"복원 데이터 유입 (일 약 470GB)"| NAT["AZ-b 단일 NAT Gateway (GB당 처리 과금)"]
    NAT -->|"가용 영역 간 전송 과금 포함"| Node["AZ-a / AZ-b Private 서브넷 검색 노드"]
    S3 -.->|"Prefix List(pl-*) 경로로 우회 (처리 요금 없음)"| EP["S3 Gateway VPC Endpoint"]
    EP -.-> Node
```

검색 노드가 스냅샷 조각을 달라고 S3로 보낸 요청 크기 자체는 아주 작았습니다. 요금을 키운 건 그 응답으로 쏟아져 내려온 수백 기가바이트짜리 스냅샷 세그먼트 데이터였습니다. CloudWatch에서 바깥에서 NAT로 들어온 시간별 데이터양(`BytesInFromDestination`)을 뽑아 복원 작업 로그와 맞춰 보니, 인덱스를 연달아 끌어오던 몇 시간 동안만 시간당 `130~170GB`씩 들어왔고 복원이 끝나자마자 시간당 수 `GB` 수준으로 바로 내려와 있었습니다. 게다가 당시 비용을 아끼려고 `AZ-b` 한 곳에만 단일 NAT Gateway를 두고 있었기 때문에, `AZ-a`에 떠 있던 검색 노드로 들어오는 복원 데이터와 노드 간 샤드 복제 트래픽이 겹치며 가용 영역 간 전송량까지 함께 늘어난 구조였습니다.

## Interface Endpoint 대신 Gateway Endpoint를 고른 이유

해결 방법을 고를 때 반드시 지켜야 했던 조건은 외부 제휴사 방화벽 허용 목록에 등록된 **기존 NAT Gateway의 고정 공인 IP(EIP) 경로를 건드리지 않는 것**이었습니다. 동시에 가끔 도는 대량 복원 요금을 막겠다고 매달 상시 고정비가 새로 나가는 구성을 보탤 수도 없었습니다.

* **가용 영역별 NAT Gateway 추가 제외**: `AZ-a`에 두 번째 NAT를 띄우면 가용 영역을 건너다니는 구간은 줄지만 NAT 시간당 고정 요금이 매달 새로 붙고, 늘어난 비용의 대부분을 차지한 NAT GB당 데이터 처리 요금은 그대로 남습니다.
* **Interface VPC Endpoint(PrivateLink) 제외**: 서브넷 안에 ENI를 만드는 Interface 방식은 보안 그룹을 걸거나 온프레미스에서 호출할 때는 유용하지만, ENI당 시간당 유지 요금과 처리 데이터양에 따른 PrivateLink 요금이 따로 붙습니다. 같은 VPC 안의 서버가 같은 리전 S3를 읽는 용도에는 맞지 않는 비용입니다.
* **Gateway VPC Endpoint 선택**: Gateway 방식은 ENI를 만들지 않고 시간당 유지비와 GB당 데이터 처리 요금이 모두 없습니다. 연결한 라우팅 테이블에 해당 리전 S3 공인 대역을 묶어 둔 AWS 관리형 Prefix List(`pl-*`) 경로만 한 줄 추가하는 방식으로 동작합니다.

VPC 라우팅은 목적지 범위가 더 좁고 구체적인 규칙을 먼저 타도록 동작합니다. 따라서 라우팅 테이블에 `0.0.0.0/0` 기본 경로와 S3 Prefix List(`pl-*`) 경로가 함께 들어 있으면, 같은 리전 S3로 가는 패킷만 더 구체적인 `pl-*` 규칙을 타고 AWS 내부 망으로 빠지고 외부 제휴사나 일반 인터넷으로 나가는 패킷은 기존과 똑같이 NAT 고정 IP를 타고 나갑니다.

## 빠지는 서브넷이 없도록 묶은 라우팅 테이블 연결 코드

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
