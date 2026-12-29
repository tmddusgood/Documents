---
description: 같은 리전 S3에서 Elasticsearch 스냅샷을 복원한 날 일일 NAT 처리량이 31.96GB에서 469.88GB로 급증한 패킷 경로를 추적하고, Interface Endpoint 대신 Prefix List 기반 Gateway Endpoint로 분리한 원리를 다룹니다.
---

# S3에서 스냅샷을 복원할 때 NAT 처리량이 급증한 이유

자체 운영 중이던 Elasticsearch 클러스터에 여러 달 치 애플리케이션 로그 스냅샷을 복원한 다음 날, AWS 청구 내역의 `EC2-Other` 일일 비용이 평소의 두 배 넘게 뛰었습니다. 백업 세그먼트를 디스크에 대량으로 풀어 넣은 작업 직후였기 때문에 처음에는 EBS `gp3` 스토리지 사용량이 늘어난 것으로 의심했습니다.

하지만 Cost Explorer에서 전날과 복원 당일의 `EC2-Other`를 세부 `USAGE_TYPE` 단위로 쪼개 대조해 보니 결과는 반대였습니다. 볼륨 정리 덕분에 EBS `gp3` 비용은 오히려 전날보다 줄어 있었고, 전체 증가분의 약 `89%`가 **NAT Gateway 데이터 처리량(`NatGateway-Bytes`)** 한 항목에서 발생하고 있었습니다. 평시 하루 `31.96GB` 수준이던 NAT 통과 데이터양이 스냅샷 복원 당일 `469.88GB`로 약 `15배` 뛰었고, 가용 영역 간 데이터 전송량(`Regional/Cross-AZ`) 역시 하루 `245.6GB`에서 `1,024.1GB`로 함께 불어나 있었습니다.

## 같은 리전 S3인데 왜 다른 가용 영역의 NAT를 왕복했을까?

복원 원본이 들어 있던 S3 버킷과 Elasticsearch 노드는 모두 같은 서울 리전(`ap-northeast-2`)에 있었습니다. 그럼에도 수백 기가바이트가 외부 인터넷 송신용 NAT Gateway를 거친 이유는 S3의 엔드포인트 주소 체계와 VPC 라우팅 테이블 구성에 있었습니다.

Amazon S3의 기본 API 엔드포인트는 VPC 내부 대역이 아니라 리전별 공인 IP 대역을 사용합니다. 공인 IP가 없는 Private 서브넷의 검색 노드가 S3에 스냅샷을 요청할 때, 서브넷 라우팅 테이블에 S3 전용 경로가 등록되어 있지 않으면 패킷은 가장 넓은 기본 경로(`0.0.0.0/0`)와 매칭되어 NAT Gateway로 향합니다.

```mermaid
flowchart LR
    S3["동일 리전 S3 스냅샷 버킷 (공인 IP 대역)"] -->|"응답 세그먼트 유입 (일 469.88GB)"| NAT["AZ-b 단일 NAT Gateway (GB당 처리 과금)"]
    NAT -->|"교차 AZ 전송 과금 포함"| Node["AZ-a / AZ-b Private 서브넷 검색 노드"]
    S3 -.->|"Prefix List(pl-*) 최장 일치 우회 (처리 요금 없음)"| EP["S3 Gateway VPC Endpoint"]
    EP -.-> Node
```

검색 노드가 스냅샷 조각을 달라고 S3로 보낸 요청 패킷 자체는 크지 않았습니다. 과금을 키운 것은 그 응답으로 내려온 수백 기가바이트의 세그먼트 본문이었습니다. CloudWatch에서 NAT Gateway의 시간별 외부 수신 바이트(`BytesInFromDestination`)를 조회해 복원 작업 로그와 대조해 보니, 인덱스를 연속으로 끌어오던 시간대에만 시간당 `130~175GB`가 유입됐고 복원이 끝난 직후에는 시간당 약 `4.1GB`로 즉시 내려와 있었습니다. 더구나 당시 비용 절감을 위해 `AZ-b` 한 곳에만 단일 NAT Gateway를 두고 있었기 때문에, `AZ-a`에 배치된 검색 노드로 들어오는 복원 데이터와 노드 간 샤드 복제 트래픽이 겹치며 교차 가용 영역 전송량까지 함께 늘어난 구조였습니다.

## Interface Endpoint 대신 Prefix List 기반 Gateway Endpoint를 택한 이유

해결 방법을 고를 때 지켜야 했던 전제는 외부 제휴사 방화벽 허용 목록에 등록되어 있는 **기존 NAT Gateway의 고정 공인 송신 IP(EIP) 경로를 건드리지 않는 것**이었습니다. 동시에 일회성 대량 복원 비용을 막겠다고 매달 상시 고정비가 새로 나가는 구성을 추가할 수도 없었습니다.

* **가용 영역별 NAT Gateway 추가 배제**: `AZ-a`에 두 번째 NAT를 띄우면 교차 가용 영역 구간은 줄지만 NAT 시간당 고정 요금이 매달 새로 붙고, 증가분의 `89%`를 차지한 NAT GB당 데이터 처리 요금은 그대로 남습니다.
* **Interface VPC Endpoint(PrivateLink) 배제**: 서브넷 안에 ENI를 생성하는 Interface 방식은 보안 그룹 적용이나 온프레미스 경유 호출에는 유리하지만, ENI당 시간당 유지 요금과 처리 데이터양에 따른 PrivateLink 과금이 별도로 붙습니다. 같은 VPC 안의 노드가 동일 리전 S3와 통신하는 용도에는 불필요한 지출입니다.
* **Gateway VPC Endpoint 채택**: Gateway 방식은 ENI를 만들지 않고 시간당 유지비와 GB당 데이터 처리 요금이 모두 부과되지 않습니다. 연결된 라우팅 테이블에 해당 리전 S3 공인 대역을 묶은 AWS 관리형 Prefix List(`pl-*`)를 목적지로 하는 경로만 추가하는 방식으로 동작합니다.

VPC 라우팅은 목적지 주소가 더 구체적인 규칙을 우선 선택하는 최장 프리픽스 일치(Longest Prefix Match) 규칙을 따릅니다. 따라서 라우팅 테이블에 `0.0.0.0/0` 기본 경로와 S3 Prefix List(`pl-*`) 경로가 나란히 있으면, 동일 리전 S3로 향하는 패킷만 더 구체적인 `pl-*` 규칙을 타고 AWS 내부 백본으로 빠지고 외부 제휴사나 일반 인터넷으로 나가는 패킷은 기존과 동일하게 NAT 고정 IP를 그대로 타게 됩니다.

## 누락되는 서브넷이 없도록 묶은 라우팅 테이블 탐색 구성

Gateway Endpoint를 구성할 때 흔히 겪는 실수는 일부 서브넷의 라우팅 테이블만 수동으로 적어 두어, 다른 가용 영역의 Private 서브넷에 뜬 노드가 여전히 `0.0.0.0/0` NAT 경로를 타게 남겨 두는 것입니다. 기존 VPC를 `data` 소스로 읽어 오는 네트워크 Terraform 모듈에서는 모든 Private 서브넷에 실제 연결된 라우팅 테이블 ID를 중복 없이 추출해 한 번에 연결하도록 구성했습니다.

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

평시 일일 NAT 통과량은 `30GB` 안팎으로 크지 않고 이번처럼 수백 기가바이트 단위의 스냅샷 재적재가 돌 때만 과금이 집중되는 구조였기 때문에, 코드 반영 당일 운영 VPC의 라이브 라우팅 테이블을 바로 변경하지는 않고 활성화 플래그(`enable_s3_gateway_endpoint`)를 기본 `false`로 분리해 모듈에만 먼저 반영해 두었습니다. 따라서 위 코드는 대용량 복원이나 컨테이너 레이어 대량 수신 작업 전에 라우팅 테이블 대상을 검증하고 켜기 위한 준비 구성이며, 실제 운영 VPC에서의 절감 폭 계측은 활성화 시점의 `BytesInFromDestination` 대조 단계로 남겨 두었습니다.
