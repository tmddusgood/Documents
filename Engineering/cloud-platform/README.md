---
description: 컨테이너를 실행하는 일을 배포와 네트워크, 복구가 가능한 플랫폼으로 확장해보자
---

# Cloud Platform

컨테이너 이미지를 실행하는 것과 운영 가능한 플랫폼을 만드는 것은 다르다. 서비스가 늘어나면 compute capacity, task placement, service discovery, private network, secret, deployment와 rollback을 같은 기준으로 관리해야 한다.

이 시리즈는 ECS on EC2를 중심으로 각 계층의 책임과 진단 방법을 설명한다.

## 목차

1. [ECS on EC2의 실행 계층 이해하기](01-ecs-on-ec2-runtime.md)
2. [DNS가 되는데 요청은 왜 실패할까?](02-service-discovery.md)
3. [Private Subnet의 Outbound 경로 추적하기](03-private-network-routing.md)
4. [배포를 반복 가능한 절차로 바꾸기](04-cicd-and-rollout.md)
