---
description: 파드가 줄어든 뒤에도 Karpenter 추가 노드가 반납되지 않던 원인을 ReplicaSet의 축소 정렬 순서에서 찾고, pod-deletion-cost 컨트롤러로 종료 순서를 바꾼 기록입니다.
---

# HPA가 파드를 줄였는데 Karpenter가 띄운 노드는 왜 남았을까?

코어 API 파드가 3개에서 2개로 줄어 상시 띄워 두는 기본 노드 2대에 하나씩 들어갈 수 있는 상태였는데도, Karpenter가 띄운 추가 노드가 반납되지 않고 계속 살아 있었습니다. 파드 목록을 열어 보니 기본 노드 한 대는 비어 있었고, 남은 파드 두 개 중 하나가 추가 노드에서 돌고 있었습니다.

배포 직후 새 컨테이너의 JVM 초기화로 CPU 사용량이 오르자 HPA가 파드를 1개에서 3개로 늘렸고, 기본 노드 두 대와 Karpenter가 새로 띄운 추가 노드에 파드가 하나씩 올라갔습니다. 이후 CPU가 가라앉으면서 파드가 하나 줄어들 때 추가 노드가 아니라 기본 노드에 있던 파드가 먼저 종료된 것입니다.

## 가장 나중에 뜬 추가 노드 파드가 왜 먼저 내려가지 않았을까?

처음에는 두 가지가 의아했습니다. 기본 노드 풀(`pool=base`)을 선호하도록 어피니티 설정(`preferredDuringSchedulingIgnoredDuringExecution`)을 걸어 두었고, 쿠버네티스는 보통 더 늦게 뜬 파드를 먼저 줄인다고 알고 있었기 때문입니다.

하지만 이 긴 옵션 이름은 문자 그대로 **배치할 때(`DuringScheduling`)만 기본 노드를 선호하고, 이미 실행 중인 동안(`IgnoredDuringExecution`)에는 조건을 다시 따지지 않는다**는 뜻입니다. 클러스터 안에서 파드를 올리는 역할과 줄이는 역할이 완전히 나뉘어 있기 때문에 생기는 현상이었습니다.

`kube-scheduler`는 아직 노드가 정해지지 않은 `Pending` 파드가 생겼을 때만 어느 노드에 올릴지 점수를 매깁니다. 한 번 노드가 정해져 떠 있는 파드는 나중에 기본 노드에 빈자리가 다시 생겼다고 해서 스케줄러가 알아서 자리를 옮겨 주지 않습니다.

반대로 파드 수를 줄일 때는 HPA가 목표 개수 숫자만 낮추고, 실제로 어느 파드를 종료할지는 `ReplicaSet` 컨트롤러가 고릅니다. 이때 `ReplicaSet`은 노드 어피니티를 전혀 보지 않고 자체 정렬 순서(`ActivePodsWithRanks`)에 따라 삭제 대상을 줄 세웁니다.

1. 아직 노드에 배치되지 않았거나 `Pending` 상태인 파드
2. 실행 중이지만 `Ready`가 아닌 파드
3. `controller.kubernetes.io/pod-deletion-cost` 어노테이션 값이 더 낮은 파드 (적지 않으면 모두 `0`)
4. 같은 노드에 동일 `ReplicaSet`의 파드가 여러 개 겹쳐 있는 쪽
5. `Ready`로 유지된 시간이 더 짧은 파드

다섯 번째 규칙에는 잘 눈에 띄지 않는 동작이 하나 더 있습니다. 쿠버네티스는 `LogarithmicScaleDown` 로직에 따라 파드가 `Ready`로 머문 시간을 초 단위로 세세하게 비교하지 않고, 몇 초 이내나 몇 분 이내처럼 큼직한 시간 구간으로 묶어서 비교합니다. 스케일 아웃이 일어나 비슷한 시점에 연달아 올라온 파드들은 같은 시간 구간으로 묶여 동점이 되고, 마지막 동점자 처리 규칙으로 각 파드가 생성될 때 무작위로 부여받은 고유 식별자(`UID` 문자열)의 알파벳 순서를 비교해 누구를 먼저 내릴지 결정합니다.

세 파드 모두 삭제 비용 어노테이션이 없었고 서로 다른 노드 세 대에 하나씩 흩어져 있었으니 4번까지 모두 동점이었습니다. 준비 완료 시각마저 같은 구간으로 묶이자 결국 무작위 `UID` 순서에 따라 기본 노드의 파드가 먼저 지워진 것입니다.

추가 노드가 속한 Karpenter `NodePool`은 일반 서비스 파드가 완전히 빠진 노드만 정리하도록 설정해 둔 상태였습니다.

```yaml
spec:
  disruption:
    consolidationPolicy: WhenEmpty
    consolidateAfter: 10m
```

Karpenter 이벤트에는 `node is not empty`만 반복해서 찍혔습니다. 정책을 `WhenEmptyOrUnderutilized`로 바꾸면 사용률이 낮은 노드를 비우면서 파드를 다른 노드로 강제로 옮겨 주겠지만, 한창 요청을 처리 중인 파드가 재시작되면서 JVM 워밍업 부하가 다시 생기게 됩니다. 잘 돌고 있는 파드를 중간에 끊어 옮기는 대신, 스케일 인이 일어날 때 `ReplicaSet`이 추가 노드의 파드를 먼저 내리도록 3번 기준인 `pod-deletion-cost` 값만 적어 주기로 했습니다. [Kubernetes Pod deletion cost 문서](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/#pod-deletion-cost)

## 배치된 노드를 보고 어노테이션 한 줄만 적는 컨트롤러

같은 Deployment에서 만들어지는 파드는 모두 동일한 템플릿을 공유합니다. 매니페스트에 고정된 숫자를 적어 두면 기본 노드에 뜨든 추가 노드에 뜨든 똑같은 값을 받게 되므로, 파드가 노드에 배치된 뒤에 그 노드의 `pool` 레이블을 읽어 값을 채워 줄 컨트롤러가 필요했습니다.

파드 삭제나 스케일 조정 같은 넓은 권한을 가진 도구를 들이는 대신, 대상 Deployment 소속 파드에 어노테이션 하나만 패치하는 작은 Go 컨트롤러를 작성했습니다. 라벨만 우연히 겹치는 다른 파드를 건드리지 않도록 `Pod`에서 `ReplicaSet`, `Deployment`로 이어지는 소속 정보(`ownerReferences`)를 확인한 뒤, 기본 노드 파드에는 `1000`, 추가 노드 파드에는 `0`을 적어 넣습니다.

```go
payload, err := json.Marshal(map[string]any{
    "metadata": map[string]any{
        "uid":             pod.UID,
        "resourceVersion": pod.ResourceVersion,
        "annotations": map[string]string{
            "controller.kubernetes.io/pod-deletion-cost": cost,
        },
    },
})
_, err = c.Client.CoreV1().Pods(c.Namespace).Patch(
    ctx, pod.Name, types.MergePatchType, payload, metav1.PatchOptions{},
)
```

여기서 패치 요청에 방금 읽은 `uid`와 `resourceVersion`을 함께 실어 보낸 것은 데이터베이스에서 흔히 쓰는 **낙관적 잠금(Optimistic Concurrency Control)**과 같은 역할을 합니다. 쿠버네티스의 모든 리소스에는 상태가 바뀔 때마다 새로 매겨지는 버전 번호(`resourceVersion`)가 붙어 있습니다. 내가 읽었을 때의 버전 번호를 수정 요청에 같이 적어 보내면, 그 짧은 사이에 다른 컨트롤러가 파드 정보를 먼저 바꿨을 때 API 서버가 옛 데이터로 덮어쓰는 일을 막고 `409 Conflict`를 돌려줍니다. 그러면 컨트롤러는 최신 파드 상태를 다시 읽어 와 안전하게 재시도할 수 있습니다.

운영 클러스터에 처음 올릴 때는 Helm 차트에서 파드를 수정할 수 있는 `patch` 권한(RBAC)을 아예 뺀 읽기 전용 상태로 먼저 배포했습니다. 코드에 실수가 있어도 클러스터 상태를 바꿀 수 없게 막아 둔 채 어느 파드에 어떤 값을 매기는지 로그로 먼저 확인한 뒤 쓰기 권한을 열었습니다.

## 같은 조건에서 다시 3개를 2개로 줄였을 때

종료 순서가 의도대로 바뀌는지 보려고 KEDA에 임시 트리거를 걸어 파드를 다시 3개로 늘렸습니다. 기본 노드 두 대와 추가 노드에 파드가 하나씩 올라와 모두 `Ready` 상태가 됐고, 어노테이션에는 각각 `1000`, `1000`, `0`이 찍혔습니다. 이 상태에서 임시 트리거를 해제했습니다.

HPA가 목표 파드 수를 2개로 낮추자 이번에는 비용이 `0`인 추가 노드의 파드가 종료되고 기본 노드 두 대에만 파드가 하나씩 남았습니다.

![축소 직후의 서비스 파드 배치 비교](../../.gitbook/assets/scale-in-pod-placement.svg)

*추가 노드에는 로그 수집기나 네트워크 에이전트처럼 모든 노드에 하나씩 기본으로 뜨는 시스템 파드(DaemonSet)만 남았고, Karpenter는 일반 서비스 파드가 모두 빠진 이 상태를 비어 있는 노드로 보고 회수합니다.*

뒤이어 파드가 1개까지 줄어드는 동안에도 요청을 받을 파드는 계속 유지됐고 재시작도 없었습니다. 추가 노드에서 마지막 서비스 파드가 내려가고 `consolidateAfter`에 걸어 둔 `10분`이 지나자 Karpenter가 노드 정리를 시작해 EC2 인스턴스 종료와 루트 EBS 볼륨 삭제까지 마쳤습니다.

![파드 축소 뒤 EC2와 볼륨이 정리되기까지의 순서](../../.gitbook/assets/scale-in-node-reclaim.svg)

## 이 방식이 개입하지 않는 상황

앞선 정렬 순서에서 보듯 `pod-deletion-cost`는 세 번째 기준입니다. 롤링 배포 도중 새 `ReplicaSet`과 이전 `ReplicaSet`이 함께 떠 있거나 특정 파드가 `NotReady`일 때, 혹은 새 파드가 뜨자마자 어노테이션이 붙기 전에 바로 축소가 일어나면 앞선 기준이 먼저 작동합니다.

또한 이 값은 파드 수를 줄일 때 누구를 먼저 뺄지 정하는 힌트일 뿐, 이미 추가 노드에 파드 1개만 남고 목표 개수까지 1개로 고정된 상태에서는 파드를 스스로 옮기지 못합니다. 그런 예외 상황이 생기면 파드를 직접 지우는 대신 잠시 목표 파드 수를 2개로 늘려 기본 노드에 새 파드를 띄운 뒤 다시 1개로 줄여 정리하고 있습니다.
