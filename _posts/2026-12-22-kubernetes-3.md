---
title: "[Kubernetes #3] Pod: 쿠버네티스의 가장 작은 배포 단위와 사이드카, Init 컨테이너"
author: shurimp
date: 2026-12-22 01:10:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, pod, 파드, 사이드카, sidecar, init container, 멀티 컨테이너, pod lifecycle, 라이프사이클, restartpolicy, graceful shutdown, sigterm, prestop, terminationgraceperiodseconds]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [2편](/posts/kubernetes-2/)에서 `kubectl apply` 한 번에 컨트롤러, 스케줄러, kubelet이 차례로 움직여 결국 **Pod**가 만들어지는 과정을 봤습니다. 3편에서는 그 Pod가 무엇인지, 왜 컨테이너가 아니라 Pod가 쿠버네티스의 최소 배포 단위인지, 그리고 사이드카·init 컨테이너와 Pod의 라이프사이클·종료 과정을 정리합니다.

## 주요 키워드

- Pod, 최소 배포 단위
- 네트워크·스토리지 공유, `localhost` 통신
- 멀티 컨테이너, 사이드카(Sidecar), Init 컨테이너
- Pod Phase, 컨테이너 상태, `restartPolicy`
- Graceful Shutdown, `SIGTERM`, `preStop`, `terminationGracePeriodSeconds`

---

## Pod란

**Pod는 쿠버네티스에서 만들고 관리할 수 있는 가장 작은 배포 단위**입니다. 하나 이상의 컨테이너를 묶은 것이고, 묶인 컨테이너들은 다음을 공유합니다.

- **네트워크**: Pod마다 IP가 하나 있고, 안의 컨테이너들은 그 IP와 포트 공간을 같이 씁니다. 그래서 서로 `localhost`로 통신할 수 있습니다
- **스토리지**: Pod에 선언한 볼륨을 여러 컨테이너가 같이 마운트할 수 있습니다
- **스케줄링**: 한 Pod의 컨테이너들은 항상 **같은 노드**에 함께 배치되고 함께 생성·삭제됩니다

실무에서는 대부분 **Pod 하나에 컨테이너 하나**를 둡니다. 여러 컨테이너를 넣는 건 서로 떼어 놓을 수 없을 만큼 강하게 묶인 보조 컨테이너가 있을 때뿐입니다.

### 왜 컨테이너가 아니라 Pod인가

애플리케이션 옆에 항상 붙어 다녀야 하는 보조 프로세스가 있다고 해 보겠습니다. 예를 들어 앱이 파일로 쓰는 로그를 수집해 외부로 보내는 에이전트입니다.

- 둘을 **한 컨테이너**에 넣으면: 이미지가 섞이고, 하나만 업데이트하기 어렵습니다
- 둘을 **별도 컨테이너로 따로 배포**하면: 서로 다른 노드에 떨어질 수 있어 파일을 공유할 수 없습니다

Pod는 "컨테이너는 따로, 배치와 수명은 같이"라는 중간 지점을 제공합니다.

---

## Pod YAML 살펴보기

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web
  labels:
    app: web          # Service, Deployment가 Pod를 찾을 때 쓰는 라벨 (4, 5편)
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

- `metadata.labels`: Pod를 분류하는 key-value 꼬리표입니다. 쿠버네티스는 리소스끼리 이름이 아니라 **라벨로 연결**합니다
- `spec.containers`: Pod에 들어갈 컨테이너 목록입니다

### Pod는 일회용이다

Pod는 **언제든 사라지고 다시 만들어질 수 있는 일회용**으로 취급됩니다.

- Pod가 다시 만들어지면 **IP가 바뀝니다**. 그래서 Pod IP를 직접 쓰지 않고 Service를 씁니다 (5편)
- Pod를 위처럼 **직접 만들면**, 노드가 죽었을 때 아무도 다시 만들어 주지 않습니다. 1편의 자가 치유는 Deployment 같은 컨트롤러가 있어야 동작합니다

> 그래서 실무에서는 Pod를 직접 만들지 않고 **Deployment, StatefulSet, Job 같은 컨트롤러가 Pod를 만들게** 합니다. 컨트롤러는 4편에서 다룹니다.

---

## 멀티 컨테이너 패턴

### 사이드카(Sidecar)

메인 컨테이너 옆에서 **보조 기능을 하는 컨테이너**입니다.

- 로그 수집 에이전트 (앱이 쓴 로그 파일을 읽어 전송)
- 서비스 메시의 프록시 (Istio의 Envoy처럼 앱의 모든 네트워크 트래픽을 대신 처리)
- 설정 파일을 주기적으로 받아 오는 동기화 컨테이너

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: web-with-logger
spec:
  volumes:
    - name: logs
      emptyDir: {}                 # Pod가 살아 있는 동안 유지되는 임시 볼륨 (8편)
  initContainers:
    - name: log-shipper
      image: busybox:1.36
      restartPolicy: Always        # 이 설정이 있으면 init 컨테이너가 사이드카로 동작
      command: ["sh", "-c", "tail -F /var/log/app/access.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  containers:
    - name: app
      image: nginx:1.27
      volumeMounts:
        - name: logs
          mountPath: /var/log/nginx
```

예전에는 사이드카도 그냥 `containers`에 나란히 넣었습니다. 그런데 이렇게 하면 시작·종료 순서를 보장할 수 없었습니다. 예를 들어 Job에서 메인 작업이 끝나도 사이드카가 계속 돌아 Pod가 끝나지 않는 문제가 있었습니다.

그래서 **`initContainers`에 `restartPolicy: Always`를 붙이는 네이티브 사이드카**가 도입되었고, 1.33에서 정식(stable) 기능이 되었습니다.

- 메인 컨테이너보다 **먼저 시작**합니다
- 메인 컨테이너가 도는 동안 **계속 실행**되고, 죽으면 재시작됩니다
- 메인 컨테이너가 끝난 **뒤에 종료**됩니다

### Init 컨테이너

메인 컨테이너가 시작되기 **전에 한 번 실행되고 끝나는** 컨테이너입니다.

- 여러 개면 **선언한 순서대로 하나씩** 실행되고, 앞의 것이 성공해야 다음으로 넘어갑니다
- 모두 성공해야 메인 컨테이너가 시작됩니다
- 실패하면 Pod의 `restartPolicy`에 따라 재시도합니다

주로 메인 컨테이너가 뜨기 전에 갖춰져야 할 조건을 준비하는 데 씁니다.

```yaml
spec:
  initContainers:
    - name: wait-for-db
      image: busybox:1.36
      command: ["sh", "-c", "until nslookup postgres; do echo waiting; sleep 2; done"]
  containers:
    - name: app
      image: my-app:1.0
```

- DB Service가 DNS에 등록될 때까지 기다리기
- DB 마이그레이션 실행
- 설정 파일 생성, 권한 조정

| | Init 컨테이너 | 사이드카 | 일반 컨테이너 |
|---|---|---|---|
| 선언 위치 | `initContainers` | `initContainers` + `restartPolicy: Always` | `containers` |
| 실행 시점 | 메인보다 먼저, 순서대로 | 메인보다 먼저 시작 | init 이후 동시에 |
| 수명 | 끝까지 실행하고 종료 | 메인과 함께 계속 실행 | Pod와 함께 |
| 용도 | 사전 준비 | 로그 수집, 프록시 | 애플리케이션 |

---

## Pod 라이프사이클

### Pod Phase

Pod의 `status.phase`는 Pod가 전체적으로 어느 단계에 있는지 나타냅니다.

| Phase | 의미 |
|---|---|
| `Pending` | 생성은 됐지만 아직 실행 전. 스케줄링 대기, 이미지 다운로드 중 등 |
| `Running` | 노드에 배정되어 컨테이너가 하나 이상 실행 중 |
| `Succeeded` | 모든 컨테이너가 성공적으로 종료되었고 재시작하지 않음 (Job에서 주로 봄) |
| `Failed` | 모든 컨테이너가 종료되었고, 하나 이상이 실패로 끝남 |
| `Unknown` | 노드와 통신이 안 돼서 상태를 알 수 없음 |

> `kubectl get pods`의 `STATUS` 열에 보이는 `CrashLoopBackOff`, `ImagePullBackOff` 같은 값은 Phase가 아니라 **컨테이너가 기다리는 이유(reason)**입니다. 이런 상태는 13편 트러블슈팅에서 다룹니다.

### 컨테이너 상태와 restartPolicy

Pod 안의 각 컨테이너는 `Waiting`, `Running`, `Terminated` 중 하나의 상태를 가집니다.

컨테이너가 종료되면 kubelet이 Pod의 `restartPolicy`에 따라 재시작합니다.

| restartPolicy | 동작 | 주로 쓰는 곳 |
|---|---|---|
| `Always` (기본값) | 종료 이유와 상관없이 항상 재시작 | Deployment 등 계속 떠 있어야 하는 앱 |
| `OnFailure` | 실패(종료 코드 0이 아님)했을 때만 재시작 | Job |
| `Never` | 재시작하지 않음 | Job |

재시작이 반복되면 kubelet은 바로 다시 띄우지 않고 **10초, 20초, 40초처럼 대기 시간을 두 배씩 늘려 최대 5분**까지 기다립니다. 이 대기 상태가 바로 `CrashLoopBackOff`입니다.

> 재시작은 **같은 노드에서 컨테이너를 다시 띄우는 것**입니다. Pod 자체를 새로 만들거나 다른 노드로 옮기는 건 kubelet이 아니라 컨트롤러의 일입니다.

---

## Pod 종료 과정 (Graceful Shutdown)

Pod를 지우거나 롤링 업데이트로 교체할 때, 쿠버네티스는 컨테이너를 바로 죽이지 않고 정리할 시간을 줍니다.

1. Pod가 `Terminating` 상태가 되고, **Service 엔드포인트에서 제외**됩니다 (새 트래픽이 더 이상 오지 않게)
2. `preStop` 훅이 있으면 먼저 실행합니다
3. 컨테이너에 **`SIGTERM`**을 보냅니다. 앱은 이 신호를 받고 처리 중인 요청을 마무리합니다
4. **`terminationGracePeriodSeconds`(기본 30초)**가 지나도 안 끝나면 **`SIGKILL`**로 강제 종료합니다

```yaml
spec:
  terminationGracePeriodSeconds: 60
  containers:
    - name: app
      image: my-app:1.0
      lifecycle:
        preStop:
          exec:
            command: ["sh", "-c", "sleep 5"]
```

1단계(엔드포인트 제외)와 3단계(`SIGTERM`)는 동시에 진행됩니다. 엔드포인트 변경이 모든 노드의 kube-proxy에 반영되기 전에 앱이 먼저 종료되면, 그 사이에 들어온 요청이 실패할 수 있습니다. 그래서 `preStop`에서 몇 초 기다리게 해서 트래픽이 완전히 빠질 시간을 버는 방법을 많이 씁니다.

> Spring Boot는 `server.shutdown=graceful` 설정으로 `SIGTERM`을 받으면 새 요청을 받지 않고 처리 중인 요청을 마무리한 뒤 종료합니다. Spring Boot 3.4부터는 이 값이 기본으로 켜져 있습니다. 최대 대기 시간인 `spring.lifecycle.timeout-per-shutdown-phase`는 `terminationGracePeriodSeconds`보다 짧게 잡아야 합니다.

---

## 직접 확인해 보기

```bash
# Pod 하나 만들기 (명령형)
kubectl run nginx --image=nginx:1.27

# Pod 목록과 배치된 노드, IP 확인
kubectl get pods -o wide

# Pod 상세 정보와 이벤트 (문제가 생기면 가장 먼저 볼 곳)
kubectl describe pod nginx

# 로그 보기, 멀티 컨테이너면 -c로 컨테이너 지정
kubectl logs nginx
kubectl logs web-with-logger -c log-shipper

# 컨테이너 안에 들어가기
kubectl exec -it nginx -- sh

# 로컬 8080 포트를 Pod의 80 포트로 연결
kubectl port-forward pod/nginx 8080:80

# 정리
kubectl delete pod nginx
```

`kubectl delete pod nginx`를 실행한 뒤 다시 `kubectl get pods`를 보면, 1편의 Deployment와 달리 **Pod가 다시 생기지 않습니다**. 직접 만든 Pod에는 상태를 지켜 주는 컨트롤러가 없기 때문입니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| Pod | 네트워크·스토리지를 공유하고 같은 노드에 함께 뜨는 컨테이너 묶음 |
| Pod의 성질 | 일회용. 다시 만들어지면 IP가 바뀌고, 직접 만든 Pod는 복구되지 않음 |
| 사이드카 | 메인 옆에서 보조 기능. `initContainers` + `restartPolicy: Always` |
| Init 컨테이너 | 메인 시작 전에 순서대로 실행되고 끝나는 준비 작업 |
| Phase | Pending → Running → Succeeded / Failed |
| restartPolicy | Always / OnFailure / Never, 반복 실패 시 최대 5분 백오프 |
| 종료 과정 | 엔드포인트 제외 + `preStop` → `SIGTERM` → 유예 시간 후 `SIGKILL` |

---

## 스스로 점검할 질문

<details>
<summary>1. 같은 Pod 안의 두 컨테이너는 어떻게 통신하나요?</summary>
<div markdown="1">

같은 Pod의 컨테이너들은 네트워크 네임스페이스를 공유하기 때문에 **`localhost:포트`**로 통신합니다. 같은 이유로 두 컨테이너가 같은 포트를 쓸 수는 없습니다. 파일을 주고받아야 하면 같은 볼륨을 함께 마운트합니다.

</div>
</details>

<details>
<summary>2. Pod를 직접 만들지 않고 Deployment로 만드는 이유는 무엇인가요?</summary>
<div markdown="1">

직접 만든 Pod는 지워지거나 노드가 죽으면 다시 만들어지지 않습니다. Deployment 같은 컨트롤러는 원하는 Pod 수를 계속 유지하고(자가 치유), 롤링 업데이트와 롤백도 해 줍니다.

</div>
</details>

<details>
<summary>3. Init 컨테이너와 사이드카의 차이는 무엇인가요?</summary>
<div markdown="1">

Init 컨테이너는 메인 컨테이너가 시작되기 전에 **한 번 실행되고 끝나야** 합니다. 사이드카는 메인보다 먼저 시작하지만 **메인이 도는 동안 계속 실행**되고, 메인이 끝난 뒤에 종료됩니다. 둘 다 `initContainers`에 선언하지만, 사이드카는 `restartPolicy: Always`를 붙입니다.

</div>
</details>

---

## 다음 편

[4편](/posts/kubernetes-4/)에서는 Pod를 대신 만들고 관리해 주는 **워크로드 컨트롤러**를 다룹니다. ReplicaSet과 Deployment의 롤링 업데이트·롤백, 그리고 StatefulSet, DaemonSet, Job, CronJob을 비교합니다.

## 참고

- [Kubernetes 공식 문서 - Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes 공식 문서 - Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes 공식 문서 - Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
