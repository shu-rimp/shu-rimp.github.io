---
title: "[Kubernetes #1] 왜 쿠버네티스인가: 컨테이너 오케스트레이션과 선언형 Reconcile 루프"
author: shurimp
date: 2026-12-22 01:00:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, 컨테이너 오케스트레이션, container orchestration, docker, 선언형, declarative, 명령형, desired state, reconcile loop, control loop, 컨트롤러, self-healing, 자가 치유]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> 쿠버네티스(Kubernetes) 개념을 처음부터 차근차근 정리하는 시리즈입니다. 1편에서는 컨테이너만으로는 왜 부족한지, 컨테이너 오케스트레이션이 무엇인지, 그리고 쿠버네티스를 이해하는 핵심인 **선언형 방식과 Reconcile 루프**를 다룹니다.

## 주요 키워드

- 컨테이너, Docker의 한계
- 컨테이너 오케스트레이션(Container Orchestration)
- 명령형(Imperative) vs 선언형(Declarative)
- 원하는 상태(Desired State), `spec`과 `status`
- Reconcile 루프(Control Loop), 컨트롤러(Controller)
- 자가 치유(Self-healing)

---

## 컨테이너가 해결한 것

쿠버네티스를 이야기하기 전에 컨테이너가 무엇을 해결했는지부터 짚고 가겠습니다.

컨테이너 이전에는 "내 PC에서는 되는데 서버에서는 안 돼요" 문제가 흔했습니다. 서버마다 OS 버전, 설치된 라이브러리, JDK 버전이 달랐기 때문입니다.

컨테이너는 **애플리케이션과 실행 환경을 하나의 이미지로 묶어** 이 문제를 풀었습니다.

- 어디서 실행해도 같은 환경이 보장됩니다
- VM보다 가볍고 빠르게 뜹니다 (OS 커널을 공유)
- 이미지 하나로 개발·테스트·운영 환경을 맞출 수 있습니다

서버 한 대에서 컨테이너 몇 개를 띄우는 수준이라면 `docker run`이나 `docker compose`로 충분합니다.

---

## 컨테이너만으로는 부족한 점

문제는 서비스가 커져서 **서버 여러 대에 컨테이너 수십, 수백 개**를 운영해야 할 때 생깁니다. 이때 Docker만으로는 사람이 직접 해야 하는 일이 너무 많아집니다.

| 운영에서 생기는 질문 | Docker만 쓸 때 |
|---|---|
| 이 컨테이너를 **어느 서버**에 띄우지? | 서버별 남은 CPU·메모리를 보고 사람이 정함 |
| 컨테이너가 **죽으면** 누가 다시 띄우지? | `--restart` 옵션은 같은 서버 안에서만 동작. 서버 자체가 죽으면 끝 |
| 트래픽이 몰리면 **몇 개로 늘리지**? | 사람이 직접 서버에 접속해서 추가 실행 |
| 새 버전을 **무중단 배포**하려면? | 하나씩 내리고 올리는 스크립트를 직접 작성 |
| 컨테이너 IP가 바뀌면 **다른 서비스가 어떻게 찾지**? | 로드밸런서·DNS 설정을 직접 갱신 |
| 설정값과 비밀번호는 **어디서 관리하지**? | 서버마다 환경변수·파일을 따로 관리 |

하나하나는 스크립트로 해결할 수 있지만, 이걸 전부 직접 만들고 유지하는 건 사실상 또 하나의 시스템을 만드는 일입니다. 이 일을 대신해 주는 것이 **컨테이너 오케스트레이션 도구**입니다.

---

## 컨테이너 오케스트레이션이란

오케스트라 지휘자가 여러 악기를 조율하듯, **여러 서버에 걸친 컨테이너의 배치·실행·복구·확장·네트워킹을 자동으로 관리하는 것**을 컨테이너 오케스트레이션이라고 합니다.

대표적인 도구로는 Docker Swarm, HashiCorp Nomad, AWS ECS 등이 있지만, 현재 사실상 표준은 **쿠버네티스**입니다.

- Google 내부 클러스터 관리 시스템인 **Borg**의 경험을 바탕으로 만들어져 2014년에 오픈소스로 공개되었습니다
- 현재는 CNCF(Cloud Native Computing Foundation)가 관리합니다
- 이름은 그리스어로 **조타수(배를 조종하는 사람)**라는 뜻입니다
- **K8s**라고 줄여 부르는데, K와 s 사이에 글자가 8개(`ubernete`)라서 그렇습니다

앞의 표에 나온 질문들은 이 시리즈에서 하나씩 다룹니다.

| 질문 | 쿠버네티스의 답 | 다루는 편 |
|---|---|---|
| 어느 서버에 띄우지? | Scheduler | 2편, 9편 |
| 죽으면 누가 다시 띄우지? | Controller (Deployment, ReplicaSet) | 4편 |
| 몇 개로 늘리지? | `replicas`, HPA | 4편, 10편 |
| 무중단 배포는? | Deployment 롤링 업데이트 | 4편 |
| 다른 서비스가 어떻게 찾지? | Service, DNS | 5편 |
| 설정과 비밀번호는? | ConfigMap, Secret | 7편 |

그런데 쿠버네티스가 이걸 **어떤 방식으로** 해 주는지를 알아야 나머지 개념이 전부 이해됩니다. 그 방식이 바로 선언형과 Reconcile 루프입니다.

---

## 명령형 vs 선언형

### 명령형(Imperative): "어떻게 할지"를 지시

Docker로 nginx 컨테이너 3개를 띄운다면 이렇게 합니다.

```bash
docker run -d --name web-1 nginx:1.27
docker run -d --name web-2 nginx:1.27
docker run -d --name web-3 nginx:1.27
```

**무엇을 실행할지 순서대로 명령**하는 방식입니다. 이후 `web-2`가 죽으면 그 사실을 알아차리고 다시 실행하는 것도 사람(또는 사람이 짠 스크립트)의 몫입니다.

### 선언형(Declarative): "원하는 상태"를 선언

쿠버네티스에서는 이렇게 씁니다.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web
spec:
  replicas: 3            # nginx가 항상 3개 떠 있어야 한다
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

```bash
kubectl apply -f web.yaml
```

여기에는 "컨테이너를 3번 실행해라"라는 명령이 없습니다. 대신 **"nginx 1.27이 항상 3개 떠 있는 상태"를 원한다**고 선언합니다. 그 상태를 만들고 유지하는 건 쿠버네티스가 알아서 합니다.

| | 명령형 | 선언형 |
|---|---|---|
| 전달하는 것 | 실행할 **동작** | 도달할 **상태** |
| 예시 | "컨테이너 하나 더 띄워" | "항상 3개여야 해" |
| 같은 걸 두 번 실행하면 | 컨테이너가 6개가 됨 | 여전히 3개 (멱등) |
| 장애 대응 | 사람이 감지하고 다시 명령 | 시스템이 스스로 맞춤 |
| 변경 이력 관리 | 실행한 명령을 따로 기록해야 함 | YAML 파일을 Git으로 관리하면 됨 |

> 선언형은 **멱등성(idempotency)**을 가집니다. 같은 YAML을 몇 번 `apply`해도 결과는 같습니다. 이 성질 덕분에 YAML을 Git에 두고 그대로 배포하는 GitOps(12편)가 가능해집니다.

---

## Reconcile 루프: 쿠버네티스가 상태를 맞추는 방법

### 원하는 상태와 현재 상태

쿠버네티스의 모든 리소스(Deployment, Pod, Service 등)는 크게 두 부분을 가집니다.

- **`spec`**: 사용자가 선언한 **원하는 상태(Desired State)**
- **`status`**: 쿠버네티스가 관찰한 **현재 상태(Current State)**

```yaml
spec:
  replicas: 3          # 원하는 상태: 3개
status:
  replicas: 3
  readyReplicas: 2     # 현재 상태: 준비된 건 2개
```

사용자는 `spec`만 작성하고, `status`는 쿠버네티스가 채워 넣습니다.

### Reconcile 루프 (Control Loop)

쿠버네티스 안에는 **컨트롤러(Controller)**라는 프로그램들이 돌고 있습니다. 컨트롤러는 아래 과정을 끝없이 반복합니다.

1. **관찰(Observe)**: 현재 상태를 확인한다
2. **비교(Diff)**: 원하는 상태와 현재 상태의 차이를 찾는다
3. **조치(Act)**: 차이를 줄이는 방향으로 행동한다

이 과정을 **Reconcile(조정) 루프** 또는 **Control Loop**라고 합니다. 의사 코드로 쓰면 이렇습니다.

```kotlin
// 의사 코드
while (true) {
    val desired = spec.replicas          // 원하는 상태: 3
    val current = countRunningPods()     // 현재 상태: 2

    when {
        current < desired -> createPods(desired - current)
        current > desired -> deletePods(current - desired)
        else -> { /* 이미 원하는 상태. 아무것도 안 함 */ }
    }
}
```

> 실제 컨트롤러는 `while(true)`로 계속 확인하기보다는 API 서버에서 변경 이벤트를 구독(watch)하고, 이벤트가 오면 reconcile을 실행합니다. 하지만 "현재 상태를 원하는 상태로 맞춘다"는 원리는 같습니다.

가장 많이 드는 비유는 **에어컨 온도 조절기**입니다. 희망 온도를 24도로 맞춰 두면, 에어컨은 실내 온도를 계속 재면서 더우면 냉방을 켜고 목표에 도달하면 멈춥니다. 우리는 "냉방을 몇 분 켜라"가 아니라 "24도"만 정해 줍니다.

### 장애가 나면 어떻게 되나

앞의 `web` Deployment에서 Pod 하나가 죽었다고 해 보겠습니다.

1. 컨트롤러가 현재 Pod가 2개인 것을 관찰합니다
2. 원하는 상태(3개)와 차이가 1개 있습니다
3. 새 Pod를 1개 만듭니다

서버(Node) 한 대가 통째로 죽어도 마찬가지입니다. 그 서버에 있던 Pod가 사라지면 컨트롤러가 차이를 감지하고, 다른 살아 있는 서버에 새 Pod를 만듭니다. 이것을 **자가 치유(Self-healing)**라고 부릅니다.

사람이 개입한 경우도 똑같이 처리됩니다. 누군가 `kubectl delete pod`로 Pod를 직접 지워도, 원하는 상태는 여전히 3개이므로 컨트롤러가 곧바로 새 Pod를 만듭니다. Pod를 정말 줄이고 싶다면 Pod를 지우는 게 아니라 **`spec.replicas`를 바꿔야** 합니다.

### Edge-triggered가 아니라 Level-triggered

Reconcile 루프에서 놓치기 쉬운 포인트가 하나 있습니다.

- **Edge-triggered**: "Pod가 죽었다"는 **이벤트**에 반응
- **Level-triggered**: "지금 Pod가 2개다"라는 **상태**에 반응

쿠버네티스 컨트롤러는 Level-triggered에 가깝게 설계되어 있습니다. 이벤트를 중간에 놓치거나 컨트롤러가 재시작되더라도, 다음에 현재 상태를 다시 보면 차이를 찾아 맞출 수 있습니다. 이벤트 하나하나에 의존하지 않으니 장애에 강합니다.

대신 상태가 **즉시** 맞춰지는 것이 아니라 **결국** 맞춰집니다(Eventually consistent). `kubectl apply`가 성공했다는 건 "원하는 상태가 저장됐다"는 뜻이지, "Pod 3개가 다 떴다"는 뜻이 아닙니다.

---

## 직접 확인해 보기

로컬 클러스터(Docker Desktop의 Kubernetes, kind, minikube 등)가 있다면 위 `web.yaml`로 자가 치유를 직접 볼 수 있습니다.

```bash
# 원하는 상태 선언
kubectl apply -f web.yaml

# Pod 3개 확인
kubectl get pods -l app=web

# 다른 터미널에서 Pod 변화를 지켜보기
kubectl get pods -l app=web -w

# Pod 하나를 직접 지우기 (이름은 get pods 결과에서 복사)
kubectl delete pod <pod-name>
```

`-w`로 지켜보는 터미널에서 지운 Pod가 `Terminating`이 되는 동안, **이름이 다른 새 Pod가 곧바로 생성**되는 것을 볼 수 있습니다. 개수는 다시 3개로 돌아옵니다.

이번에는 원하는 상태 자체를 바꿔 봅니다.

```bash
# replicas를 5로 변경
kubectl scale deployment web --replicas=5

# 확인 후 정리
kubectl get pods -l app=web
kubectl delete -f web.yaml
```

> `kubectl scale`은 명령형 명령이지만, 실제로 하는 일은 Deployment의 `spec.replicas`를 5로 바꾸는 것입니다. 나머지는 컨트롤러가 reconcile 루프로 처리합니다. 실무에서는 YAML의 `replicas`를 고쳐 다시 `apply`하는 선언형 방식을 주로 씁니다.

---

## 쿠버네티스가 해 주지 않는 것

쿠버네티스가 만능은 아닙니다. 공식 문서도 쿠버네티스는 "전통적인 PaaS가 아니다"라고 설명합니다.

- **소스 빌드와 이미지 생성**은 하지 않습니다. CI(GitHub Actions 등)에서 이미지를 만들어 레지스트리에 올려야 합니다
- **로그 수집과 모니터링**은 기본 제공되지 않습니다. Prometheus, Loki 같은 도구를 따로 붙입니다
- **데이터베이스 같은 상태 있는 서비스**를 올릴 수는 있지만, 백업·복구까지 알아서 해 주지는 않습니다
- **학습 비용과 운영 복잡도**가 큽니다. 서버 한두 대에서 도는 서비스라면 `docker compose`가 더 나은 선택일 수 있습니다

쿠버네티스는 "애플리케이션을 원하는 상태로 계속 유지해 주는 플랫폼"이고, 그 위에 필요한 도구를 조합해 쓰는 구조라고 이해하면 됩니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| 컨테이너 | 앱과 실행 환경을 이미지로 묶어 어디서나 같게 실행 |
| 컨테이너 오케스트레이션 | 여러 서버에 걸친 컨테이너의 배치·복구·확장·네트워킹 자동화 |
| 선언형 | "어떻게"가 아니라 "원하는 상태"를 선언 |
| `spec` / `status` | 원하는 상태 / 현재 상태 |
| 컨트롤러 | 원하는 상태와 현재 상태를 비교해 차이를 메우는 프로그램 |
| Reconcile 루프 | 관찰 → 비교 → 조치를 끝없이 반복 |
| 자가 치유 | 장애로 상태가 어긋나도 컨트롤러가 다시 맞춤 |

---

## 스스로 점검할 질문

<details>
<summary>1. Docker의 <code>--restart=always</code>가 있는데 왜 쿠버네티스가 필요한가요?</summary>
<div markdown="1">

`--restart`는 **같은 서버 안에서** 컨테이너를 다시 띄울 뿐입니다. 서버 자체가 죽으면 아무도 복구하지 못하고, 어느 서버에 띄울지, 몇 개로 늘릴지, 무중단으로 배포할지, 다른 서비스가 어떻게 찾을지는 해결하지 못합니다. 쿠버네티스는 여러 서버를 하나의 클러스터로 묶어 이 문제들을 원하는 상태 기반으로 자동 처리합니다.

</div>
</details>

<details>
<summary>2. replicas가 3인 Deployment에서 Pod 하나를 <code>kubectl delete pod</code>로 지우면 어떻게 되나요?</summary>
<div markdown="1">

원하는 상태(`spec.replicas: 3`)는 그대로이므로, 컨트롤러가 현재 Pod가 2개인 것을 감지하고 새 Pod를 하나 만듭니다. Pod 수를 줄이려면 Pod를 지우지 말고 `replicas` 값을 바꿔야 합니다.

</div>
</details>

<details>
<summary>3. 쿠버네티스 컨트롤러가 이벤트가 아니라 상태에 반응하도록(Level-triggered) 설계된 이유는 무엇인가요?</summary>
<div markdown="1">

이벤트 기반이면 이벤트를 하나라도 놓치거나 컨트롤러가 재시작될 때 상태가 어긋난 채로 남을 수 있습니다. 현재 상태를 다시 관찰해 원하는 상태와 비교하는 방식이면, 중간에 무슨 일이 있었든 다음 reconcile에서 차이를 찾아 맞출 수 있어 장애에 강합니다.

</div>
</details>

---

## 다음 편

[2편](/posts/kubernetes-2/)에서는 `kubectl apply`를 실행했을 때 클러스터 안에서 실제로 무슨 일이 일어나는지, **Control Plane(api-server, etcd, scheduler, controller-manager)과 Node(kubelet, kube-proxy, 컨테이너 런타임)**로 나눠 클러스터 아키텍처를 정리합니다.

## 참고

- [Kubernetes 공식 문서 - 개요](https://kubernetes.io/ko/docs/concepts/overview/)
- [Kubernetes 공식 문서 - 컨트롤러](https://kubernetes.io/ko/docs/concepts/architecture/controller/)
