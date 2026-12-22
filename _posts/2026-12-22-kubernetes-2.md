---
title: "[Kubernetes #2] 쿠버네티스 클러스터 아키텍처: kubectl apply 하면 생기는 일"
author: shurimp
date: 2026-12-22 01:05:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, 아키텍처, control plane, 컨트롤 플레인, kube-apiserver, etcd, kube-scheduler, kube-controller-manager, kubelet, kube-proxy, containerd, cri, cni, coredns]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [1편](/posts/kubernetes-1/)에서 쿠버네티스는 "원하는 상태"를 선언하면 컨트롤러가 reconcile 루프로 그 상태를 맞춘다고 정리했습니다. 2편에서는 그 일을 실제로 누가 하는지, 쿠버네티스 클러스터를 이루는 **Control Plane과 Node의 구성 요소**를 살펴보고 `kubectl apply` 한 번에 클러스터 안에서 일어나는 일을 순서대로 따라가 봅니다.

## 주요 키워드

- 클러스터, Control Plane, Worker Node
- kube-apiserver, etcd, kube-scheduler, kube-controller-manager, cloud-controller-manager
- kubelet, kube-proxy, 컨테이너 런타임(containerd, CRI-O), CRI
- CNI, CoreDNS
- `kubectl apply` 처리 흐름, watch

---

## 클러스터의 전체 그림

쿠버네티스 클러스터는 크게 두 부분으로 나뉩니다.

- **Control Plane**: 클러스터의 두뇌입니다. 원하는 상태를 저장하고, 어디에 무엇을 띄울지 결정하고, 상태를 맞추는 컨트롤러를 돌립니다
- **Worker Node**: 실제로 컨테이너(Pod)가 실행되는 서버입니다

```text
+---------------------------- Control Plane ----------------------------+
|                                                                       |
|   kube-scheduler     kube-controller-manager    cloud-controller-mgr  |
|          \                    |                        /              |
|           +-------------> kube-apiserver <------------+               |
|                               |                                       |
|                             etcd                                      |
+-------------------------------|---------------------------------------+
                                |
          +---------------------+---------------------+
          |                                           |
+-------- Node 1 --------+                 +-------- Node 2 --------+
|  kubelet   kube-proxy  |                 |  kubelet   kube-proxy  |
|  container runtime     |                 |  container runtime     |
|  [Pod] [Pod] [Pod]     |                 |  [Pod] [Pod]           |
+------------------------+                 +------------------------+
```

그림에서 가장 중요한 점은 **모든 화살표가 kube-apiserver로 모인다**는 것입니다. 구성 요소끼리 직접 통신하지 않고, 전부 API 서버를 거쳐 상태를 읽고 씁니다.

---

## Control Plane 구성 요소

### kube-apiserver

클러스터의 **유일한 출입구**입니다.

- `kubectl`, 각 컨트롤러, kubelet 등 모든 구성 요소가 REST API로 API 서버와 통신합니다
- 요청이 들어오면 **인증(Authentication) → 인가(Authorization) → Admission Control**을 거친 뒤 etcd에 저장합니다 (11편에서 자세히)
- 다른 구성 요소들은 API 서버에 **watch**를 걸어 두고, 관심 있는 리소스가 바뀌면 알림을 받습니다
- **etcd에 직접 접근하는 건 API 서버뿐**입니다

### etcd

클러스터의 **모든 상태를 저장하는 분산 key-value 저장소**입니다.

- Deployment, Pod, Service, ConfigMap 등 모든 리소스의 `spec`과 `status`가 여기에 저장됩니다
- Raft 합의 알고리즘으로 여러 노드 간 데이터를 맞춥니다. 과반수(quorum)가 살아 있어야 쓰기가 가능하기 때문에 보통 **3대나 5대처럼 홀수**로 구성합니다
- etcd가 날아가면 클러스터의 원하는 상태가 전부 사라지므로 **백업이 매우 중요**합니다

| etcd 노드 수 | 과반수 | 버틸 수 있는 장애 노드 수 |
|---|---|---|
| 1 | 1 | 0 |
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |

4대는 3대와 버틸 수 있는 장애 수가 같으면서 노드만 늘어나므로, 짝수 구성은 이점이 없습니다.

### kube-scheduler

**새로 만들어졌지만 아직 노드가 정해지지 않은 Pod**를 찾아 어느 노드에 띄울지 결정합니다.

1. **Filtering**: 리소스가 부족하거나 조건에 맞지 않는 노드를 제외합니다
2. **Scoring**: 남은 노드에 점수를 매겨 가장 적합한 노드를 고릅니다
3. **Binding**: Pod의 `spec.nodeName`에 선택한 노드를 기록합니다

> 스케줄러는 컨테이너를 직접 실행하지 않습니다. "이 Pod는 Node 2에서 돌아라"라고 API 서버에 기록할 뿐이고, 실제 실행은 그 노드의 kubelet이 합니다. 스케줄링 조건은 9편에서 다룹니다.

### kube-controller-manager

1편에서 본 **컨트롤러들을 실행하는 프로세스**입니다. 컨트롤러마다 프로세스를 따로 띄우지 않고 하나의 바이너리에 묶어서 돌립니다.

- Deployment 컨트롤러, ReplicaSet 컨트롤러: 원하는 Pod 수 유지
- Node 컨트롤러: 노드가 응답하지 않으면 감지하고 처리
- Job 컨트롤러: 일회성 작업 완료 관리
- EndpointSlice 컨트롤러: Service와 Pod 연결 정보 갱신
- ServiceAccount 컨트롤러: 네임스페이스마다 기본 ServiceAccount 생성

### cloud-controller-manager

AWS, GCP 같은 **클라우드와 연동하는 컨트롤러**를 따로 분리한 것입니다. `LoadBalancer` 타입 Service를 만들면 클라우드 로드밸런서를 생성하고, 클라우드에서 삭제된 VM을 노드 목록에서 정리하는 일을 합니다. 로컬 클러스터에는 없는 경우가 많습니다.

---

## Node 구성 요소

### kubelet

각 노드에서 돌아가는 **노드의 관리자**입니다.

- API 서버를 watch하다가 **자기 노드에 배정된 Pod**가 생기면 컨테이너 런타임에 실행을 요청합니다
- 컨테이너 상태를 주기적으로 확인하고 Pod의 `status`를 API 서버에 보고합니다
- liveness·readiness probe를 실행합니다 (10편)
- 노드 자체의 상태(CPU, 메모리, 디스크 압박 등)도 보고합니다

kubelet도 결국 하나의 컨트롤러처럼 동작합니다. "이 노드에 있어야 할 Pod 목록"과 "실제로 떠 있는 컨테이너"를 비교해 맞추는 reconcile 루프입니다.

### 컨테이너 런타임

실제로 이미지를 내려받고 컨테이너를 실행하는 프로그램입니다. 대표적으로 **containerd**와 **CRI-O**가 있습니다.

kubelet은 **CRI(Container Runtime Interface)**라는 표준 인터페이스로 런타임과 통신하기 때문에, CRI를 지원하는 런타임이면 무엇이든 쓸 수 있습니다.

> 쿠버네티스 1.24에서 Docker Engine을 런타임으로 쓰기 위한 어댑터(dockershim)가 제거되었습니다. 하지만 Docker로 빌드한 이미지는 OCI 표준 이미지라서 containerd에서 그대로 실행됩니다. "쿠버네티스가 Docker를 버렸다"는 말은 런타임 이야기이지, 이미지 이야기가 아닙니다.

### kube-proxy

각 노드에서 **Service의 가상 IP로 들어온 트래픽을 실제 Pod로 전달하는 규칙**을 관리합니다. iptables, IPVS, nftables 같은 리눅스 커널 기능으로 규칙을 만들어 둡니다. Service는 5편에서 자세히 다룹니다.

Cilium 같은 일부 네트워크 플러그인은 kube-proxy 없이 이 역할을 직접 처리하기도 합니다.

### 애드온: CNI 플러그인과 CoreDNS

구성 요소 목록에는 없지만 클러스터가 제대로 돌려면 꼭 필요한 것들입니다.

- **CNI 플러그인**(Calico, Cilium, Flannel 등): Pod마다 IP를 할당하고 노드 간 Pod 통신을 가능하게 합니다
- **CoreDNS**: 클러스터 내부 DNS입니다. `web`이라는 Service 이름으로 접속할 수 있게 해 줍니다

---

## kubectl apply 하면 생기는 일

1편의 `web` Deployment(replicas: 3)를 `kubectl apply` 했을 때의 흐름을 따라가 보겠습니다.

1. **kubectl → API 서버**: kubectl이 YAML을 API 서버에 보냅니다
2. **API 서버 → etcd**: 인증·인가·Admission을 통과하면 Deployment를 etcd에 저장합니다. 여기서 `kubectl apply`는 성공 응답을 받고 끝납니다
3. **Deployment 컨트롤러**: 새 Deployment를 watch로 감지하고, 그에 맞는 **ReplicaSet**을 만듭니다 (API 서버에 생성 요청)
4. **ReplicaSet 컨트롤러**: 새 ReplicaSet을 감지하고, Pod가 0개이므로 **Pod 3개**를 만듭니다. 이때 Pod의 `nodeName`은 비어 있습니다
5. **스케줄러**: 노드가 정해지지 않은 Pod 3개를 감지하고, 각각 적절한 노드를 골라 `nodeName`에 기록합니다
6. **kubelet**: 각 노드의 kubelet이 자기 노드에 배정된 Pod를 감지하고, CRI로 런타임에 이미지 pull과 컨테이너 실행을 요청합니다. CNI 플러그인이 Pod에 IP를 붙입니다
7. **kubelet → API 서버**: 컨테이너가 뜨면 Pod의 `status`를 `Running`으로 보고하고, 이 정보는 etcd에 저장됩니다

```text
kubectl ──apply──▶ API 서버 ──저장──▶ etcd
                     ▲  │
         watch/생성  │  │ watch
     ┌───────────────┘  └──────────────────┐
Deployment 컨트롤러 → ReplicaSet 생성      │
ReplicaSet 컨트롤러 → Pod 3개 생성         │
스케줄러            → Pod에 노드 배정      │
kubelet             → 컨테이너 실행, status 보고
```

여기서 두 가지를 기억하면 좋습니다.

- **누구도 다음 단계를 직접 호출하지 않습니다.** 각 구성 요소는 API 서버에 상태를 기록하고, 다음 구성 요소는 그 변화를 watch로 감지해 자기 일을 합니다. 작은 reconcile 루프 여러 개가 사슬처럼 이어진 구조입니다
- 이 구조 덕분에 **한 구성 요소가 잠시 죽어도** 다시 살아나면 현재 상태를 보고 밀린 일을 이어서 처리할 수 있습니다

---

## 직접 확인해 보기

```bash
# 클러스터 정보와 노드 목록
kubectl cluster-info
kubectl get nodes -o wide

# Control Plane 구성 요소와 애드온은 kube-system 네임스페이스에 있습니다
kubectl get pods -n kube-system

# 클러스터가 지원하는 리소스 종류 목록
kubectl api-resources

# Deployment를 만든 뒤 이벤트를 시간순으로 보면 위 흐름이 그대로 보입니다
kubectl apply -f web.yaml
kubectl get events --sort-by=.metadata.creationTimestamp
```

이벤트 목록에서 ReplicaSet이 생성되고(`ScalingReplicaSet`), Pod가 만들어지고(`SuccessfulCreate`), 노드에 배정되고(`Scheduled`), 이미지를 받아(`Pulling`, `Pulled`) 컨테이너가 시작되는(`Created`, `Started`) 순서를 확인할 수 있습니다.

> EKS, GKE, AKS 같은 관리형 쿠버네티스에서는 Control Plane을 클라우드가 대신 운영합니다. 그래서 `kube-system`에 API 서버나 etcd Pod가 보이지 않을 수 있습니다.

---

## 정리

| 구성 요소 | 위치 | 역할 |
|---|---|---|
| kube-apiserver | Control Plane | 모든 요청의 출입구, 인증·인가, etcd 읽기·쓰기 |
| etcd | Control Plane | 클러스터 전체 상태 저장 |
| kube-scheduler | Control Plane | Pod를 띄울 노드 결정 |
| kube-controller-manager | Control Plane | 각종 컨트롤러 실행 (reconcile 루프) |
| cloud-controller-manager | Control Plane | 클라우드 리소스 연동 |
| kubelet | Node | 배정된 Pod 실행, 상태 보고, probe 실행 |
| 컨테이너 런타임 | Node | 이미지 pull, 컨테이너 실행 (CRI) |
| kube-proxy | Node | Service 트래픽을 Pod로 전달하는 규칙 관리 |
| CNI, CoreDNS | 애드온 | Pod 네트워크, 클러스터 내부 DNS |

---

## 스스로 점검할 질문

<details>
<summary>1. etcd에 직접 접근하는 구성 요소는 무엇인가요?</summary>
<div markdown="1">

**kube-apiserver뿐**입니다. 스케줄러, 컨트롤러, kubelet 모두 API 서버를 거쳐서만 상태를 읽고 씁니다. 덕분에 인증·인가·검증을 한 곳에서 처리할 수 있고, 저장소 접근이 하나로 통제됩니다.

</div>
</details>

<details>
<summary>2. 스케줄러가 Pod의 컨테이너를 직접 실행하나요?</summary>
<div markdown="1">

아닙니다. 스케줄러는 Pod의 `spec.nodeName`에 노드를 기록(binding)할 뿐입니다. 해당 노드의 kubelet이 이 변화를 감지하고 CRI로 컨테이너 런타임에 실행을 요청합니다.

</div>
</details>

<details>
<summary>3. etcd를 보통 3대나 5대처럼 홀수로 구성하는 이유는 무엇인가요?</summary>
<div markdown="1">

etcd는 Raft 합의 알고리즘으로 과반수가 동의해야 쓰기가 가능합니다. 3대는 과반수가 2라서 1대 장애를 버티고, 4대는 과반수가 3이라서 여전히 1대 장애만 버팁니다. 짝수로 늘려도 장애 허용 수는 그대로이고 합의 비용만 커지기 때문에 홀수로 구성합니다.

</div>
</details>

---

## 다음 편

[3편](/posts/kubernetes-3/)에서는 이 흐름의 끝에서 실제로 만들어지는 **Pod**를 다룹니다. 왜 컨테이너가 아니라 Pod가 최소 단위인지, 사이드카와 init 컨테이너, Pod의 라이프사이클과 종료 과정을 정리합니다.

## 참고

- [Kubernetes 공식 문서 - Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes 공식 문서 - Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
