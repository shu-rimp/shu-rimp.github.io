---
title: "[Kubernetes #9] requests와 limits, QoS, 스케줄링(affinity, taint, toleration)"
author: shurimp
date: 2026-12-22 01:40:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, requests, limits, 리소스 관리, qos, guaranteed, burstable, besteffort, oomkilled, cpu throttling, jvm 메모리, 스케줄링, nodeselector, node affinity, pod anti-affinity, topology spread constraints, taint, toleration]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> 2부에서 애플리케이션을 띄우는 데 필요한 리소스를 모두 봤습니다. 3부 운영 편의 첫 글인 9편에서는 Pod가 쓸 **CPU와 메모리를 정하는 requests와 limits**, 그 설정으로 결정되는 **QoS 클래스**, 그리고 [2편](/posts/kubernetes-2/)에서 잠깐 본 스케줄러에게 **Pod를 어느 노드에 둘지 알려 주는 방법**(nodeSelector, affinity, taint, toleration)을 정리합니다.

## 주요 키워드

- `requests`, `limits`, CPU 단위(m), 메모리 단위(Mi, Gi)
- CPU 스로틀링, OOMKilled
- QoS 클래스: Guaranteed, Burstable, BestEffort
- JVM 컨테이너 메모리 설정
- LimitRange, ResourceQuota
- nodeSelector, Node Affinity, Pod Anti-Affinity, Topology Spread Constraints
- Taint, Toleration

---

## requests와 limits

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      resources:
        requests:
          cpu: 500m          # 0.5 코어
          memory: 512Mi
        limits:
          cpu: "1"           # 1 코어
          memory: 768Mi
```

| | requests | limits |
|---|---|---|
| 의미 | 이 컨테이너에 **최소한 보장할** 양 | 이 컨테이너가 **넘을 수 없는** 상한 |
| 누가 쓰나 | **스케줄러**가 배치할 노드를 고를 때 | **노드의 커널(cgroup)**이 실행 중에 강제 |

- 스케줄러는 노드의 **실제 사용량이 아니라 requests의 합**을 봅니다. 노드에 남은 allocatable 용량보다 requests가 크면 그 노드에는 배치하지 않습니다
- 그래서 requests를 너무 크게 잡으면 노드가 실제로는 한가한데도 Pod가 `Pending`으로 남고, 너무 작게 잡으면 한 노드에 Pod가 몰려 서로 자원을 다툽니다

### 단위

| 리소스 | 단위 | 예시 |
|---|---|---|
| CPU | 코어 수, `m`(밀리코어, 1/1000 코어) | `250m` = 0.25 코어, `"2"` = 2 코어 |
| 메모리 | `Mi`, `Gi` (2의 거듭제곱), `M`, `G` (10의 거듭제곱) | `512Mi` = 512 × 1024² 바이트 |

> `512M`과 `512Mi`는 다릅니다. 메모리는 보통 `Mi`, `Gi`를 씁니다.

### limits를 넘으면

CPU와 메모리는 넘었을 때의 결과가 완전히 다릅니다.

| 리소스 | limits를 넘으면 | 이유 |
|---|---|---|
| CPU | **스로틀링**: 느려질 뿐 죽지 않음 | 압축 가능한(compressible) 자원. 나눠 쓸 시간을 줄이면 됨 |
| 메모리 | **OOMKilled**: 컨테이너가 강제 종료됨 (종료 코드 137) | 압축 불가능한 자원. 이미 쓴 메모리를 뺏을 수 없음 |

CPU 스로틀링은 에러 로그 없이 응답 시간만 늘어나기 때문에 원인을 찾기 어렵습니다. 그래서 CPU limits는 아예 두지 않고 requests만 설정하고, 메모리는 requests와 limits를 같게 두는 운영 방식도 많이 씁니다. 정답이 있는 문제는 아니고, 노드를 여러 팀이 함께 쓰는지, 지연 시간에 얼마나 민감한지에 따라 정합니다.

### JVM 애플리케이션의 메모리 설정

Spring Boot 같은 JVM 애플리케이션은 메모리 limits를 잡을 때 주의할 점이 있습니다.

- JDK 10 이상(8u191 이상)은 컨테이너의 메모리 limits를 인식해서 그 기준으로 힙 크기를 정합니다
- 기본 최대 힙은 limits의 **25%**라서, 그대로 두면 메모리를 많이 남깁니다. 보통 `-XX:MaxRAMPercentage=75.0` 정도로 올립니다
- JVM은 힙 외에도 메타스페이스, 스레드 스택, 코드 캐시, 다이렉트 버퍼 등을 씁니다. **힙을 limits에 꽉 맞추면 힙이 남아도 컨테이너가 OOMKilled**될 수 있습니다

```yaml
env:
  - name: JAVA_TOOL_OPTIONS
    value: "-XX:MaxRAMPercentage=75.0"
resources:
  requests:
    memory: 1Gi
  limits:
    memory: 1Gi
```

---

## QoS 클래스

requests와 limits를 어떻게 설정했는지에 따라 쿠버네티스는 Pod에 **QoS(Quality of Service) 클래스**를 자동으로 붙입니다.

| QoS 클래스 | 조건 | 노드 메모리가 부족할 때 |
|---|---|---|
| **Guaranteed** | 모든 컨테이너가 CPU·메모리 requests와 limits를 **같은 값**으로 설정 | 가장 마지막에 퇴출 |
| **Burstable** | Guaranteed는 아니지만 하나 이상의 컨테이너에 requests나 limits가 있음 | 중간. requests보다 많이 쓰는 Pod부터 |
| **BestEffort** | 어떤 컨테이너에도 requests·limits가 **없음** | **가장 먼저** 퇴출 |

노드의 메모리가 부족해지면 kubelet은 노드 전체가 멈추지 않도록 Pod를 **퇴출(Eviction)**합니다. 이때 BestEffort부터, 그다음 requests를 넘겨 쓰는 Burstable 순서로 골라냅니다.

> 중요한 서비스는 requests를 반드시 설정하고, 가능하면 메모리 requests와 limits를 같게 둡니다. requests가 없는 BestEffort Pod는 스케줄링에도 반영되지 않고 가장 먼저 퇴출됩니다.

### 네임스페이스 단위 제한

| 리소스 | 역할 |
|---|---|
| **LimitRange** | 네임스페이스 안의 컨테이너에 requests·limits **기본값과 최소·최대값**을 강제 |
| **ResourceQuota** | 네임스페이스 전체가 쓸 수 있는 requests·limits **합계**와 리소스 개수를 제한 |

여러 팀이 한 클러스터를 나눠 쓸 때, 한 팀이 자원을 독차지하지 못하게 막는 용도입니다. 11편의 네임스페이스와 함께 씁니다.

---

## 스케줄링: Pod를 어느 노드에 둘까

[2편](/posts/kubernetes-2/)에서 본 것처럼 스케줄러는 **Filtering**(조건에 안 맞는 노드 제외) → **Scoring**(남은 노드에 점수) 순서로 노드를 고릅니다. requests가 들어갈 공간이 있는지가 가장 기본 조건이고, 그 외의 조건은 아래 설정으로 지정합니다.

### nodeSelector

가장 단순한 방법입니다. **노드 라벨이 일치하는 노드에만** 배치합니다.

```bash
kubectl label nodes node-1 disktype=ssd
```

```yaml
spec:
  nodeSelector:
    disktype: ssd
```

### Node Affinity

nodeSelector의 확장판입니다. 필수 조건과 선호 조건을 나눌 수 있고, `In`, `NotIn`, `Exists` 같은 연산자를 쓸 수 있습니다.

```yaml
spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:    # 필수: 안 맞으면 배치 안 함
        nodeSelectorTerms:
          - matchExpressions:
              - key: topology.kubernetes.io/zone
                operator: In
                values: ["ap-northeast-2a", "ap-northeast-2c"]
      preferredDuringSchedulingIgnoredDuringExecution:   # 선호: 가능하면 맞춤
        - weight: 50
          preference:
            matchExpressions:
              - key: disktype
                operator: In
                values: ["ssd"]
```

이름 끝의 `IgnoredDuringExecution`은 **이미 배치된 Pod는 노드 라벨이 바뀌어도 옮기지 않는다**는 뜻입니다. 조건은 배치하는 순간에만 확인합니다.

### Pod Anti-Affinity

노드가 아니라 **다른 Pod와의 관계**로 배치를 정합니다. 가장 많이 쓰는 경우는 **같은 앱의 Pod를 서로 다른 노드에 흩어 놓기**입니다.

```yaml
spec:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
        - weight: 100
          podAffinityTerm:
            labelSelector:
              matchLabels:
                app: web
            topologyKey: kubernetes.io/hostname   # "같은 노드"를 피하라는 의미
```

`replicas: 3`인 Deployment의 Pod 3개가 한 노드에 몰려 있으면, 그 노드 하나가 죽을 때 서비스 전체가 멈춥니다. Anti-Affinity로 흩어 놓으면 노드 장애에 강해집니다. 반대로 **Pod Affinity**는 자주 통신하는 Pod를 같은 노드나 같은 영역에 모을 때 씁니다.

### Topology Spread Constraints

Pod를 노드나 가용 영역에 **고르게 분산**하는 더 직접적인 방법입니다.

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1                                 # 영역 간 Pod 수 차이를 최대 1로
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway          # 못 맞추면 그래도 배치 (DoNotSchedule은 대기)
      labelSelector:
        matchLabels:
          app: web
```

### Taint와 Toleration

Affinity가 Pod를 노드로 **끌어당기는** 설정이라면, Taint는 노드가 Pod를 **밀어내는** 설정입니다.

- **Taint**: 노드에 붙입니다. "이 오점을 견딜 수 있는 Pod만 와라"
- **Toleration**: Pod에 붙입니다. "나는 이 오점을 견딜 수 있다"

```bash
# GPU 노드에 taint 추가
kubectl taint nodes gpu-node-1 gpu=true:NoSchedule
```

```yaml
# GPU를 쓰는 Pod에만 toleration 추가
spec:
  tolerations:
    - key: gpu
      operator: Equal
      value: "true"
      effect: NoSchedule
```

| effect | 의미 |
|---|---|
| `NoSchedule` | toleration이 없는 Pod는 새로 배치하지 않음 |
| `PreferNoSchedule` | 가능하면 배치하지 않음 |
| `NoExecute` | 새로 배치하지 않고, 이미 떠 있는 Pod도 쫓아냄 |

Control Plane 노드에는 기본으로 `node-role.kubernetes.io/control-plane:NoSchedule` taint가 붙어 있어 일반 Pod가 배치되지 않습니다. 노드에 문제가 생겼을 때도 쿠버네티스가 `node.kubernetes.io/not-ready` 같은 taint를 자동으로 붙여 Pod를 옮깁니다.

> **Toleration은 "가도 된다"는 허락일 뿐, "그 노드로 가라"는 뜻이 아닙니다.** GPU Pod가 반드시 GPU 노드로 가게 하려면, taint·toleration으로 다른 Pod를 막고 nodeSelector나 Node Affinity로 GPU Pod를 끌어당기는 설정을 함께 써야 합니다.

---

## 직접 확인해 보기

```bash
# 노드별 할당 가능 용량과 이미 할당된 requests·limits 합계
kubectl describe node <node-name>

# 실제 사용량 (metrics-server 필요)
kubectl top node
kubectl top pod

# Pod의 QoS 클래스 확인
kubectl get pod <pod-name> -o jsonpath='{.status.qosClass}'

# 노드 라벨과 taint 확인
kubectl get nodes --show-labels
kubectl describe node <node-name> | grep -i taints

# Pending인 Pod가 왜 배치되지 않는지 확인
kubectl describe pod <pod-name>
```

`kubectl describe node`의 `Allocated resources` 항목에서 requests 합계가 노드 용량의 몇 %인지 볼 수 있습니다. `kubectl top`의 실제 사용량과 비교하면 requests를 너무 크게 혹은 작게 잡았는지 판단할 수 있습니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| requests | 최소 보장량. 스케줄링 기준 |
| limits | 상한. CPU는 스로틀링, 메모리는 OOMKilled |
| QoS | Guaranteed > Burstable > BestEffort 순으로 퇴출에서 보호 |
| JVM | `MaxRAMPercentage`로 힙 비율 조정, 힙 외 메모리 여유 확보 |
| nodeSelector / Node Affinity | 노드 라벨로 배치할 노드 선택 |
| Pod Anti-Affinity / Topology Spread | 같은 앱의 Pod를 노드·영역에 분산 |
| Taint / Toleration | 노드가 Pod를 밀어냄 / Pod가 그걸 견딤 |

---

## 스스로 점검할 질문

<details>
<summary>1. 노드의 실제 CPU 사용률은 30%인데 새 Pod가 Pending입니다. 이유는 무엇일까요?</summary>
<div markdown="1">

스케줄러는 실제 사용량이 아니라 노드에 배치된 Pod들의 **requests 합계**로 남은 용량을 계산합니다. 기존 Pod들의 requests가 실제 사용량보다 크게 잡혀 있으면, 노드가 한가해도 새 Pod의 requests가 들어갈 자리가 없다고 판단합니다. `kubectl describe pod`의 이벤트에 `Insufficient cpu`가 보이면 이 경우입니다.

</div>
</details>

<details>
<summary>2. CPU limits를 넘을 때와 메모리 limits를 넘을 때의 차이는 무엇인가요?</summary>
<div markdown="1">

CPU는 나눠 쓰는 시간을 줄이면 되는 압축 가능한 자원이라 스로틀링되어 느려질 뿐 죽지 않습니다. 메모리는 이미 쓴 것을 뺏을 수 없어서 limits를 넘으면 컨테이너가 OOMKilled로 강제 종료되고 종료 코드 137이 남습니다.

</div>
</details>

<details>
<summary>3. GPU 노드에 taint를 걸고 GPU Pod에 toleration을 붙였는데, GPU Pod가 일반 노드에 배치됐습니다. 왜 그럴까요?</summary>
<div markdown="1">

Toleration은 taint가 있는 노드에 "가도 된다"는 허락일 뿐, 그 노드로 가라는 지시가 아닙니다. 일반 노드에는 taint가 없으니 GPU Pod도 배치될 수 있습니다. GPU 노드로 반드시 보내려면 nodeSelector나 Node Affinity를 함께 설정해야 합니다.

</div>
</details>

---

## 다음 편

[10편](/posts/kubernetes-10/)에서는 쿠버네티스가 애플리케이션이 정상인지 판단하는 **liveness·readiness·startup probe**와, 부하에 따라 Pod 수를 자동으로 조절하는 **HPA**를 다룹니다.

## 참고

- [Kubernetes 공식 문서 - Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Kubernetes 공식 문서 - Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Kubernetes 공식 문서 - Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Kubernetes 공식 문서 - Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
