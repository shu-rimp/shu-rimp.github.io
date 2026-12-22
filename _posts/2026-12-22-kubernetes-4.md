---
title: "[Kubernetes #4] Deployment, StatefulSet, DaemonSet, Job: 워크로드 컨트롤러 정리"
author: shurimp
date: 2026-12-22 01:15:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, deployment, replicaset, 롤링 업데이트, rolling update, 롤백, rollback, maxsurge, maxunavailable, statefulset, daemonset, job, cronjob, 워크로드]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [3편](/posts/kubernetes-3/)에서 Pod는 일회용이고, 직접 만든 Pod는 사라져도 아무도 다시 만들어 주지 않는다는 걸 확인했습니다. 4편에서는 Pod를 대신 만들고 관리하는 **워크로드 컨트롤러**를 정리합니다. 가장 많이 쓰는 Deployment의 롤링 업데이트와 롤백, 그리고 StatefulSet, DaemonSet, Job, CronJob을 언제 쓰는지 비교합니다.

## 주요 키워드

- 워크로드 컨트롤러, Pod 템플릿, 라벨 셀렉터
- ReplicaSet, Deployment
- 롤링 업데이트, `maxSurge`, `maxUnavailable`, 롤백
- StatefulSet, Headless Service, `volumeClaimTemplates`
- DaemonSet, Job, CronJob

---

## 워크로드 컨트롤러의 공통 구조

모든 워크로드 컨트롤러는 비슷한 구조를 가집니다.

```yaml
spec:
  replicas: 3                  # 원하는 Pod 수
  selector:                    # 어떤 Pod를 내가 관리할지 (라벨로 찾음)
    matchLabels:
      app: web
  template:                    # Pod를 새로 만들 때 쓸 설계도
    metadata:
      labels:
        app: web               # selector와 반드시 일치해야 함
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
```

- **`template`**: 3편에서 본 Pod의 `metadata`와 `spec`이 그대로 들어갑니다
- **`selector`**: 컨트롤러는 이름이 아니라 **라벨로 자기 Pod를 찾습니다**. 그래서 `template`의 라벨과 `selector`가 일치해야 합니다
- 컨트롤러가 만든 Pod에는 `ownerReferences`로 주인이 기록되어, 주인이 삭제되면 Pod도 함께 정리됩니다

---

## ReplicaSet

**지정한 수만큼 Pod가 떠 있도록 유지**하는 컨트롤러입니다. 1편의 reconcile 루프 예시가 바로 ReplicaSet이 하는 일입니다.

다만 ReplicaSet은 Pod 수만 맞출 뿐, **이미지 버전을 바꾸는 업데이트를 할 줄 모릅니다**. `template`의 이미지를 바꿔도 이미 떠 있는 Pod는 그대로 두고, 새로 만드는 Pod에만 새 이미지를 씁니다.

그래서 ReplicaSet은 직접 만들지 않고, **Deployment가 대신 만들고 관리**하게 합니다.

---

## Deployment

**ReplicaSet을 관리하면서 버전 업데이트와 롤백을 해 주는 컨트롤러**입니다. 상태가 없는(stateless) 웹 애플리케이션, API 서버는 거의 다 Deployment로 배포합니다.

```text
Deployment (web)
 ├── ReplicaSet (web-6d4cf56db6)  ← 현재 버전, Pod 3개
 └── ReplicaSet (web-5f7b9c8d4a)  ← 이전 버전, Pod 0개 (롤백용으로 보관)
```

ReplicaSet 이름 뒤에 붙는 값은 Pod 템플릿의 해시입니다. 템플릿이 바뀌면 해시가 바뀌고 새 ReplicaSet이 생깁니다.

### 롤링 업데이트

Deployment의 이미지를 `nginx:1.27`에서 `nginx:1.28`로 바꾸면 이렇게 진행됩니다.

1. 새 템플릿으로 **새 ReplicaSet**을 만듭니다
2. 새 ReplicaSet의 Pod를 조금씩 늘리고, 이전 ReplicaSet의 Pod를 조금씩 줄입니다
3. 새 Pod가 준비(Ready)되어야 다음 단계로 넘어갑니다
4. 이전 ReplicaSet은 Pod 0개로 남겨 두어 롤백에 씁니다

속도는 두 값으로 조절합니다.

```yaml
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # replicas보다 최대 몇 개 더 띄울 수 있는지
      maxUnavailable: 0    # 업데이트 중 최대 몇 개까지 사용 불가 상태를 허용할지
```

| 설정 | 의미 |
|---|---|
| `maxSurge` | 업데이트 중 `replicas`를 **초과해서** 만들 수 있는 Pod 수 (기본 25%) |
| `maxUnavailable` | 업데이트 중 **사용할 수 없어도 되는** Pod 수 (기본 25%) |

위 설정(`replicas: 4`, `maxSurge: 1`, `maxUnavailable: 0`)이면 Pod는 최대 5개까지 늘어나고, 사용 가능한 Pod는 항상 4개 이상 유지됩니다. 새 Pod 1개를 띄워 준비되면 이전 Pod 1개를 내리는 식으로 하나씩 교체합니다. 리소스는 조금 더 쓰지만 처리 용량이 줄지 않는 안전한 설정입니다.

> "새 Pod가 준비되었다"는 판단은 **readiness probe**로 합니다. probe가 없으면 컨테이너가 뜨자마자 준비된 것으로 보고, 아직 요청을 받을 수 없는 Pod로 트래픽이 갈 수 있습니다. probe는 10편에서 다룹니다.

다른 전략으로 **`Recreate`**가 있습니다. 이전 Pod를 전부 내린 뒤 새 Pod를 올리는 방식이라 잠깐 서비스가 중단되지만, 두 버전이 동시에 떠 있으면 안 되는 경우에 씁니다.

### 롤백

```bash
# 업데이트 진행 상황
kubectl rollout status deployment/web

# 배포 이력
kubectl rollout history deployment/web

# 바로 이전 버전으로 롤백
kubectl rollout undo deployment/web

# 특정 리비전으로 롤백
kubectl rollout undo deployment/web --to-revision=2
```

롤백은 보관해 둔 이전 ReplicaSet을 다시 늘리고 현재 ReplicaSet을 줄이는 방식이라 빠릅니다. 보관하는 ReplicaSet 개수는 `revisionHistoryLimit`(기본 10)으로 정합니다.

> 이력에 변경 사유를 남기고 싶다면 `kubernetes.io/change-cause` 어노테이션을 씁니다. 예전의 `--record` 플래그는 deprecated되었습니다.

---

## StatefulSet

**각 Pod가 고유한 정체성을 가져야 하는 애플리케이션**을 위한 컨트롤러입니다. 데이터베이스, Kafka, ZooKeeper처럼 Pod마다 자기 데이터를 가지고 서로를 구분해야 하는 경우에 씁니다.

Deployment의 Pod는 서로 완전히 같아서 아무거나 지우고 새로 만들어도 됩니다. StatefulSet의 Pod는 그렇지 않습니다.

| | Deployment | StatefulSet |
|---|---|---|
| Pod 이름 | `web-6d4cf56db6-x7k2p` (랜덤) | `db-0`, `db-1`, `db-2` (순번 고정) |
| 다시 만들어지면 | 새 이름, 새 Pod | **같은 이름**으로 다시 생성 |
| 생성·삭제 순서 | 동시에 | `0 → 1 → 2` 순서로 생성, 역순으로 삭제 |
| 스토리지 | 모든 Pod가 같은 볼륨을 공유하거나 없음 | **Pod마다 자기 PVC**를 가지고, 재생성돼도 같은 PVC에 다시 붙음 |
| 네트워크 이름 | Service 이름 하나 | Pod마다 고정 DNS (`db-0.db`) |

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: db
spec:
  serviceName: db              # Pod별 DNS를 만들어 줄 Headless Service 이름 (5편)
  replicas: 3
  selector:
    matchLabels:
      app: db
  template:
    metadata:
      labels:
        app: db
    spec:
      containers:
        - name: postgres
          image: postgres:17
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:        # Pod마다 PVC를 하나씩 만들어 줌 (8편)
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 10Gi
```

> StatefulSet은 "Pod마다 고정 이름과 고정 디스크"를 보장할 뿐, **DB 복제 구성이나 백업은 해 주지 않습니다**. 위 예시는 PostgreSQL 3대가 각자 따로 뜰 뿐 서로 복제되지 않습니다. 운영용 DB는 Operator(CloudNativePG 등)를 쓰거나 클라우드 관리형 DB를 쓰는 경우가 많습니다.

---

## DaemonSet

**모든 노드(또는 조건에 맞는 노드)에 Pod를 하나씩** 띄우는 컨트롤러입니다. `replicas`가 없고, 노드가 추가되면 자동으로 그 노드에도 Pod가 생깁니다.

- 로그 수집 에이전트 (Fluent Bit 등)
- 노드 모니터링 (Prometheus node-exporter 등)
- 네트워크 플러그인(CNI), kube-proxy

노드 단위로 꼭 하나씩 있어야 하는 인프라용 Pod에 씁니다.

---

## Job

**한 번 실행하고 끝나는 작업**을 위한 컨트롤러입니다. Deployment는 Pod가 종료되면 다시 띄우지만, Job은 Pod가 **성공적으로 끝나는 것**을 목표로 합니다.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: migrate
spec:
  completions: 1               # 성공해야 하는 Pod 수
  parallelism: 1               # 동시에 실행할 Pod 수
  backoffLimit: 4              # 실패 시 재시도 횟수 (기본 6)
  activeDeadlineSeconds: 600   # 전체 제한 시간
  ttlSecondsAfterFinished: 3600  # 끝나고 1시간 뒤 Job과 Pod 자동 삭제
  template:
    spec:
      restartPolicy: Never     # Job은 Never 또는 OnFailure만 가능
      containers:
        - name: migrate
          image: my-app:1.0
          command: ["./migrate.sh"]
```

DB 마이그레이션, 데이터 일괄 처리, 일회성 배치 작업에 씁니다. `completions`와 `parallelism`을 조절하면 여러 Pod가 나눠서 처리하게 할 수도 있습니다.

## CronJob

**Job을 정해진 일정마다 만들어 주는** 컨트롤러입니다. 리눅스 cron과 같은 문법을 씁니다.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: daily-report
spec:
  schedule: "0 3 * * *"          # 매일 03:00
  timeZone: "Asia/Seoul"         # 지정하지 않으면 kube-controller-manager의 시간대(보통 UTC)
  concurrencyPolicy: Forbid      # 이전 Job이 아직 돌고 있으면 이번 실행을 건너뜀
  successfulJobsHistoryLimit: 3  # 성공한 Job 보관 개수 (기본 3)
  failedJobsHistoryLimit: 1      # 실패한 Job 보관 개수 (기본 1)
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: report
              image: my-batch:1.0
```

| concurrencyPolicy | 이전 Job이 아직 실행 중일 때 |
|---|---|
| `Allow` (기본값) | 새 Job도 함께 실행 |
| `Forbid` | 새 실행을 건너뜀 |
| `Replace` | 이전 Job을 취소하고 새 Job 실행 |

> `timeZone`을 빼먹으면 한국 시간 새벽 3시가 아니라 UTC 새벽 3시(한국 시간 정오)에 실행될 수 있습니다.

---

## 직접 확인해 보기

```bash
# Deployment와 그 아래 ReplicaSet, Pod 함께 보기
kubectl get deploy,rs,pods -l app=web

# 이미지 변경으로 롤링 업데이트 일으키기
kubectl set image deployment/web nginx=nginx:1.28

# 진행 상황과 ReplicaSet 변화 지켜보기
kubectl rollout status deployment/web
kubectl get rs -l app=web

# 이력 확인 후 롤백
kubectl rollout history deployment/web
kubectl rollout undo deployment/web

# CronJob을 기다리지 않고 지금 한 번 실행해 보기
kubectl create job manual-report --from=cronjob/daily-report
```

이미지를 바꾼 뒤 `kubectl get rs`를 보면 ReplicaSet이 두 개가 되고, 새 쪽의 Pod 수가 늘고 이전 쪽이 줄어드는 것을 볼 수 있습니다. 롤백하면 반대로 움직입니다.

---

## 정리

| 컨트롤러 | 한 줄 정리 | 대표 용도 |
|---|---|---|
| ReplicaSet | Pod 수 유지. 직접 쓰지 않음 | Deployment 내부 |
| Deployment | ReplicaSet 관리 + 롤링 업데이트·롤백 | 웹 서버, API 서버 |
| StatefulSet | 고정 이름, 순서 보장, Pod별 PVC | DB, Kafka, ZooKeeper |
| DaemonSet | 노드마다 하나씩 | 로그 수집, 모니터링 에이전트 |
| Job | 성공할 때까지 실행하고 종료 | 마이그레이션, 배치 |
| CronJob | 일정마다 Job 생성 | 정기 리포트, 정리 작업 |

---

## 스스로 점검할 질문

<details>
<summary>1. Deployment와 ReplicaSet은 어떤 관계인가요?</summary>
<div markdown="1">

Deployment는 ReplicaSet을 만들고 관리하고, ReplicaSet이 Pod를 만들고 관리합니다. Pod 템플릿이 바뀔 때마다 Deployment가 새 ReplicaSet을 만들고, 새 ReplicaSet은 늘리고 이전 ReplicaSet은 줄여 롤링 업데이트를 합니다. 이전 ReplicaSet은 Pod 0개로 남겨 두어 롤백에 씁니다.

</div>
</details>

<details>
<summary>2. <code>maxUnavailable: 0</code>, <code>maxSurge: 1</code>은 어떤 의미인가요?</summary>
<div markdown="1">

업데이트 중에도 사용 가능한 Pod 수가 `replicas` 아래로 떨어지지 않게 하고, 대신 `replicas`보다 1개 더 띄우는 것은 허용한다는 뜻입니다. 새 Pod 하나가 준비되면 이전 Pod 하나를 내리는 식으로 교체하므로, 처리 용량을 유지하면서 안전하게 배포할 수 있습니다.

</div>
</details>

<details>
<summary>3. Deployment 대신 StatefulSet을 써야 하는 경우는 언제인가요?</summary>
<div markdown="1">

Pod마다 고정된 이름과 네트워크 주소가 필요하거나, Pod마다 자기 데이터를 가진 디스크가 있어야 하고 재생성되어도 같은 디스크에 다시 붙어야 할 때입니다. 시작·종료 순서가 중요한 경우에도 씁니다. DB, 메시지 브로커, 분산 코디네이터가 대표적입니다.

</div>
</details>

---

## 다음 편

[5편](/posts/kubernetes-5/)에서는 계속 바뀌는 Pod IP 대신 고정된 주소로 Pod에 접근하게 해 주는 **Service**를 다룹니다. ClusterIP, NodePort, LoadBalancer의 차이와 클러스터 DNS를 정리합니다.

## 참고

- [Kubernetes 공식 문서 - Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes 공식 문서 - StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes 공식 문서 - Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Kubernetes 공식 문서 - CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
