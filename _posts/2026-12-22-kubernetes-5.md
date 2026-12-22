---
title: "[Kubernetes #5] Service: ClusterIP, NodePort, LoadBalancer와 클러스터 DNS"
author: shurimp
date: 2026-12-22 01:20:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, service, 서비스, clusterip, nodeport, loadbalancer, externalname, headless service, endpointslice, 서비스 디스커버리, service discovery, coredns, 클러스터 dns, kube-proxy]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [4편](/posts/kubernetes-4/)에서 Deployment가 Pod를 계속 새로 만들고 교체하는 걸 봤습니다. 그런데 Pod는 다시 만들어질 때마다 IP가 바뀝니다. 5편에서는 바뀌는 Pod들 앞에 **고정된 주소와 로드밸런싱을 제공하는 Service**를 정리합니다. ClusterIP, NodePort, LoadBalancer의 차이와 클러스터 DNS, Headless Service까지 다룹니다.

## 주요 키워드

- Service, 서비스 디스커버리, 로드밸런싱
- 라벨 셀렉터, EndpointSlice
- `port`, `targetPort`, `nodePort`
- ClusterIP, NodePort, LoadBalancer, ExternalName
- Headless Service, CoreDNS, 클러스터 DNS

---

## Service가 필요한 이유

프론트엔드 Pod가 백엔드 Pod 3개를 호출해야 한다고 해 보겠습니다.

- 백엔드 Pod의 IP는 Pod가 재생성될 때마다 바뀝니다
- Pod가 3개인데 어느 Pod로 보낼지 정해야 합니다
- 롤링 업데이트 중에는 Pod 목록이 계속 바뀝니다

Pod IP를 직접 쓰면 이 모든 걸 호출하는 쪽이 신경 써야 합니다. **Service는 Pod 집합 앞에 고정된 가상 IP와 DNS 이름을 붙이고, 들어온 트래픽을 뒤의 Pod들로 나눠 주는 리소스**입니다.

```text
frontend Pod ──▶ backend (Service, 10.96.12.34 고정)
                     ├──▶ backend Pod 1 (10.244.1.5)
                     ├──▶ backend Pod 2 (10.244.2.8)
                     └──▶ backend Pod 3 (10.244.1.9)
```

---

## Service YAML과 동작 원리

```yaml
apiVersion: v1
kind: Service
metadata:
  name: backend
spec:
  type: ClusterIP          # 생략하면 기본값 ClusterIP
  selector:
    app: backend           # 이 라벨을 가진 Pod로 트래픽을 보냄
  ports:
    - port: 80             # Service가 받는 포트
      targetPort: 8080     # Pod 컨테이너가 실제로 듣는 포트
```

Service도 4편의 컨트롤러처럼 **라벨 셀렉터로 Pod를 찾습니다**. 동작은 이렇게 이어집니다.

1. **EndpointSlice 컨트롤러**가 `app: backend` 라벨을 가진 Pod 중 **준비(Ready)된 Pod의 IP 목록**을 EndpointSlice라는 리소스에 기록합니다
2. 각 노드의 **kube-proxy**가 Service와 EndpointSlice를 watch하고, "Service IP:80으로 오는 트래픽은 이 Pod IP들의 8080으로 보내라"는 규칙을 노드에 만들어 둡니다
3. Pod가 생기거나 사라지면 EndpointSlice가 갱신되고, kube-proxy가 규칙을 다시 맞춥니다

Service의 가상 IP(ClusterIP)는 실제로 어떤 장비에 붙은 IP가 아닙니다. 각 노드의 커널 규칙이 그 IP로 가는 패킷을 Pod IP로 바꿔서 보내는 구조입니다.

> 예전에는 Endpoints라는 리소스가 이 역할을 했지만, 대규모 클러스터에서 확장성 문제가 있어 EndpointSlice로 대체되었고 Endpoints API는 1.33에서 deprecated되었습니다.

> **readiness probe에 실패한 Pod는 EndpointSlice에서 빠집니다.** 그래서 아직 준비되지 않았거나 일시적으로 문제가 있는 Pod로는 트래픽이 가지 않습니다. 10편에서 다시 다룹니다.

### 포트 세 가지

| 필드 | 의미 | 예시 |
|---|---|---|
| `port` | Service가 노출하는 포트. 다른 Pod는 이 포트로 호출 | `http://backend:80` |
| `targetPort` | 트래픽을 넘겨받는 Pod 컨테이너의 포트. 생략하면 `port`와 같음 | 8080 (Spring Boot 기본 포트) |
| `nodePort` | NodePort 타입일 때 각 노드에 열리는 포트 | 30080 |

`targetPort`에는 숫자 대신 컨테이너 포트의 이름(`http` 등)을 쓸 수도 있습니다. 그러면 컨테이너 포트 번호가 바뀌어도 Service를 고칠 필요가 없습니다.

---

## Service 타입

### ClusterIP (기본값)

**클러스터 내부에서만 접근 가능한** 가상 IP를 할당합니다. 클러스터 안의 서비스끼리 통신할 때 씁니다. 백엔드 API, DB, 캐시처럼 외부에 직접 노출할 필요가 없는 서비스는 대부분 ClusterIP입니다.

### NodePort

ClusterIP에 더해 **모든 노드의 특정 포트(30000~32767)**를 엽니다. `노드IP:nodePort`로 들어온 트래픽은 Service를 거쳐 Pod로 갑니다.

```yaml
spec:
  type: NodePort
  selector:
    app: web
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080      # 생략하면 범위 안에서 자동 할당
```

Pod가 없는 노드로 들어와도 클러스터 내부에서 Pod가 있는 노드로 전달됩니다. 다만 포트 번호가 특이하고 노드 IP를 직접 알아야 해서, 운영 환경에서 외부에 그대로 노출하는 경우는 드뭅니다. 로컬 테스트나 외부 로드밸런서를 직접 붙일 때 씁니다.

### LoadBalancer

NodePort에 더해 **클라우드 로드밸런서를 자동으로 생성**합니다. AWS라면 NLB나 ELB가, GCP라면 Cloud Load Balancer가 만들어지고, 외부 IP가 Service에 할당됩니다. 2편의 cloud-controller-manager가 이 일을 합니다.

```text
인터넷 ──▶ 클라우드 LB (외부 IP) ──▶ 각 노드:nodePort ──▶ Service ──▶ Pod
```

외부에 서비스를 노출하는 가장 간단한 방법이지만, **Service마다 로드밸런서가 하나씩 생겨 비용이 늘어납니다**. 그리고 L4(TCP/UDP) 수준이라 URL 경로에 따라 다른 서비스로 보내는 일은 못 합니다. 이 문제는 6편의 Ingress와 Gateway API가 해결합니다.

> 클라우드가 아닌 환경(온프레미스, 로컬)에서는 LoadBalancer Service를 만들어도 외부 IP가 `<pending>`으로 남습니다. MetalLB 같은 도구를 설치하면 같은 기능을 쓸 수 있습니다.

### ExternalName

Pod로 보내는 대신 **외부 도메인으로의 CNAME**을 만들어 줍니다.

```yaml
spec:
  type: ExternalName
  externalName: mydb.abc123.ap-northeast-2.rds.amazonaws.com
```

클러스터 안에서는 `mydb`라는 이름으로 외부 DB에 접속할 수 있고, 나중에 DB 주소가 바뀌어도 Service만 고치면 됩니다.

| 타입 | 접근 범위 | 사용 예 |
|---|---|---|
| ClusterIP | 클러스터 내부 | 내부 API, DB, 캐시 |
| NodePort | 노드IP:30000~32767 | 로컬 테스트, 외부 LB 직접 연결 |
| LoadBalancer | 클라우드 LB의 외부 IP | 외부 노출 (단순한 경우) |
| ExternalName | DNS CNAME | 클러스터 밖 서비스에 내부 이름 붙이기 |

---

## 클러스터 DNS

Service를 만들면 2편에서 본 **CoreDNS**가 자동으로 DNS 이름을 등록합니다.

```text
<service>.<namespace>.svc.cluster.local
```

- 같은 네임스페이스 안에서는 **`backend`**만 써도 됩니다
- 다른 네임스페이스라면 **`backend.prod`**처럼 네임스페이스를 붙입니다
- 전체 이름은 `backend.prod.svc.cluster.local`입니다

Spring Boot라면 설정에 IP 대신 Service 이름을 씁니다.

```yaml
spring:
  datasource:
    url: jdbc:postgresql://postgres:5432/app
  data:
    redis:
      host: redis
```

이게 **서비스 디스커버리**입니다. 호출하는 쪽은 상대의 Pod가 몇 개인지, IP가 뭔지 몰라도 이름만 알면 됩니다.

### Headless Service

`clusterIP: None`으로 만든 Service는 가상 IP가 없습니다. 대신 DNS를 조회하면 **Pod IP 목록을 직접** 돌려줍니다.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
spec:
  clusterIP: None
  selector:
    app: db
  ports:
    - port: 5432
```

4편의 StatefulSet과 함께 쓰면 **Pod마다 고정 DNS 이름**이 생깁니다.

```text
db-0.db.default.svc.cluster.local
db-1.db.default.svc.cluster.local
```

DB 복제 구성처럼 "아무 Pod"가 아니라 "특정 Pod(예: 프라이머리인 `db-0`)"에 접속해야 할 때 씁니다.

---

## 직접 확인해 보기

```bash
# Deployment를 Service로 노출 (명령형)
kubectl expose deployment web --port=80 --target-port=80

# Service 목록과 ClusterIP 확인
kubectl get svc

# Service에 연결된 Pod IP 목록 확인
kubectl get endpointslices -l kubernetes.io/service-name=web

# 클러스터 안에서 Service 이름으로 호출해 보기 (임시 Pod, 끝나면 삭제됨)
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- wget -qO- http://web

# DNS 조회 확인
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- nslookup web

# 로컬에서 Service로 접속
kubectl port-forward svc/web 8080:80
```

Deployment의 `replicas`를 바꾸거나 Pod 하나를 지운 뒤 `kubectl get endpointslices`를 다시 보면, Pod IP 목록이 자동으로 바뀌는 것을 볼 수 있습니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| Service | Pod 집합 앞의 고정 IP + DNS 이름 + 로드밸런싱 |
| 라벨 셀렉터 | Service가 트래픽을 보낼 Pod를 찾는 방법 |
| EndpointSlice | Service에 연결된 준비된 Pod IP 목록 |
| kube-proxy | Service IP를 Pod IP로 바꿔 보내는 규칙을 노드마다 관리 |
| ClusterIP / NodePort / LoadBalancer | 내부 전용 / 노드 포트 개방 / 클라우드 LB 생성 |
| 클러스터 DNS | `<service>.<namespace>.svc.cluster.local` |
| Headless Service | 가상 IP 없이 Pod IP를 직접 반환. StatefulSet과 함께 사용 |

---

## 스스로 점검할 질문

<details>
<summary>1. Service를 만들었는데 호출이 전혀 안 됩니다. 가장 먼저 무엇을 확인하나요?</summary>
<div markdown="1">

`kubectl get endpointslices -l kubernetes.io/service-name=<이름>`으로 연결된 Pod IP가 있는지 확인합니다. 비어 있다면 Service의 `selector`가 Pod 라벨과 맞지 않거나, Pod가 readiness probe에 실패해 준비되지 않은 상태입니다. IP가 있다면 `targetPort`가 컨테이너가 실제로 듣는 포트와 맞는지 확인합니다.

</div>
</details>

<details>
<summary>2. <code>port</code>와 <code>targetPort</code>의 차이는 무엇인가요?</summary>
<div markdown="1">

`port`는 Service가 받는 포트이고, 다른 Pod는 이 포트로 호출합니다. `targetPort`는 트래픽을 넘겨받는 Pod 컨테이너의 포트입니다. 예를 들어 `port: 80`, `targetPort: 8080`이면 `http://backend`로 호출한 요청이 Pod의 8080 포트로 전달됩니다.

</div>
</details>

<details>
<summary>3. 외부에 노출할 서비스가 10개라면 LoadBalancer 타입만으로 충분할까요?</summary>
<div markdown="1">

동작은 하지만 Service마다 클라우드 로드밸런서가 하나씩, 총 10개 생겨 비용이 커지고 관리할 외부 IP도 늘어납니다. 또 L4 수준이라 도메인이나 URL 경로로 나눠 보낼 수 없습니다. 보통은 로드밸런서 하나 뒤에 Ingress나 Gateway API를 두고 L7 규칙으로 여러 Service에 나눠 보냅니다.

</div>
</details>

---

## 다음 편

[6편](/posts/kubernetes-6/)에서는 하나의 진입점으로 여러 Service에 HTTP 트래픽을 나눠 보내는 **Ingress와 Gateway API**를 다룹니다.

## 참고

- [Kubernetes 공식 문서 - Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes 공식 문서 - DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes 공식 문서 - EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
