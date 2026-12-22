---
title: "[Kubernetes #8] 쿠버네티스 스토리지: Volume, PV, PVC, StorageClass"
author: shurimp
date: 2026-12-22 01:35:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, volume, 볼륨, emptydir, hostpath, persistentvolume, pv, persistentvolumeclaim, pvc, storageclass, 동적 프로비저닝, dynamic provisioning, csi, access mode, readwriteonce, reclaim policy]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [7편](/posts/kubernetes-7/)에서 ConfigMap과 Secret을 볼륨으로 마운트해 봤습니다. 8편에서는 볼륨을 본격적으로 다룹니다. 컨테이너가 재시작되거나 Pod가 다시 만들어져도 **데이터가 남아 있어야 할 때 쓰는 Volume, PV, PVC, StorageClass**를 정리하고, 실무에서 자주 헷갈리는 접근 모드와 반환 정책도 짚습니다.

## 주요 키워드

- 컨테이너 파일시스템의 휘발성
- Volume, `emptyDir`, `hostPath`
- PersistentVolume(PV), PersistentVolumeClaim(PVC)
- StorageClass, 동적 프로비저닝, CSI 드라이버
- 접근 모드(RWO, ROX, RWX, RWOP), 반환 정책(Delete, Retain)
- `volumeBindingMode: WaitForFirstConsumer`

---

## 컨테이너의 데이터는 사라진다

컨테이너 안에 쓴 파일은 **컨테이너가 재시작되면 사라집니다**. 컨테이너는 매번 이미지에서 새로 시작하기 때문입니다.

- 로그를 컨테이너 안에 파일로 쓰면 재시작할 때 없어집니다
- 같은 Pod의 다른 컨테이너와 파일을 공유할 수 없습니다
- DB 데이터를 컨테이너 안에 두면 Pod를 교체할 때마다 데이터가 날아갑니다

이 문제를 해결하는 것이 **Volume**입니다. 수명에 따라 두 종류로 나눌 수 있습니다.

| 종류 | 수명 | 예시 |
|---|---|---|
| 임시 볼륨 | **Pod와 함께** 생기고 사라짐 | `emptyDir`, `configMap`, `secret` |
| 영구 볼륨 | **Pod와 무관하게** 남음 | PVC로 연결한 디스크 (EBS, PD, NFS 등) |

---

## 임시 볼륨

### emptyDir

Pod가 노드에 배치될 때 **빈 디렉토리로 생성**되고, Pod가 삭제되면 함께 사라집니다. 컨테이너가 재시작되는 것만으로는 사라지지 않습니다.

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      volumeMounts:
        - name: cache
          mountPath: /tmp/cache
  volumes:
    - name: cache
      emptyDir:
        sizeLimit: 500Mi
        # medium: Memory     # 디스크 대신 메모리(tmpfs) 사용. 메모리 limit에 포함됨
```

3편의 사이드카 예시처럼 **같은 Pod의 컨테이너끼리 파일을 공유**하거나, 임시 캐시·작업 공간으로 씁니다.

### hostPath

**노드의 디렉토리를 Pod에 그대로 마운트**합니다.

- Pod가 다른 노드로 옮겨지면 데이터가 따라가지 않습니다
- 노드의 파일시스템에 접근할 수 있어 보안 위험이 큽니다

일반 애플리케이션에는 쓰지 않고, 노드의 로그 디렉토리를 읽어야 하는 로그 수집기(DaemonSet) 같은 인프라용 Pod에서만 씁니다.

---

## PV와 PVC

영구 저장소를 쓰려면 실제 디스크가 필요합니다. AWS라면 EBS, GCP라면 Persistent Disk, 온프레미스라면 NFS나 Ceph 같은 것들입니다.

그런데 애플리케이션 개발자가 YAML마다 "AWS EBS 볼륨 ID vol-0abc..."를 적는다면 클라우드에 종속되고 인프라 세부 사항을 알아야 합니다. 쿠버네티스는 이걸 **두 개의 리소스로 나눴습니다**.

| 리소스 | 의미 | 범위 | 누가 다루나 |
|---|---|---|---|
| **PersistentVolume (PV)** | 실제 저장소 하나를 나타내는 리소스 | 클러스터 전체 | 인프라 관리자 (또는 자동 생성) |
| **PersistentVolumeClaim (PVC)** | "이런 저장소가 필요하다"는 요청 | 네임스페이스 | 애플리케이션 개발자 |

Pod가 노드의 CPU·메모리를 요청해서 쓰듯, **PVC는 PV의 저장 공간을 요청해서 씁니다**. 쿠버네티스는 PVC의 조건(용량, 접근 모드, StorageClass)에 맞는 PV를 찾아 **1:1로 연결(Bind)**합니다.

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: standard      # 생략하면 기본 StorageClass 사용
  resources:
    requests:
      storage: 10Gi
```

```yaml
# Pod에서는 PVC 이름만 알면 됨
spec:
  containers:
    - name: app
      image: my-app:1.0
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```

애플리케이션 YAML에는 클라우드 정보가 전혀 없습니다. 같은 YAML을 AWS에서도, GCP에서도, 로컬에서도 쓸 수 있습니다.

---

## StorageClass와 동적 프로비저닝

PV를 관리자가 미리 하나씩 만들어 두는 방식(**정적 프로비저닝**)은 번거롭습니다. 그래서 보통은 **PVC가 생기면 PV와 실제 디스크를 자동으로 만드는 동적 프로비저닝**을 씁니다. 이때 "어떤 종류의 디스크를 어떻게 만들지" 정의한 것이 **StorageClass**입니다.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: ebs.csi.aws.com           # 디스크를 실제로 만들어 줄 CSI 드라이버
parameters:
  type: gp3
reclaimPolicy: Delete                   # PVC 삭제 시 디스크도 삭제
volumeBindingMode: WaitForFirstConsumer # Pod가 배치될 때까지 디스크 생성을 미룸
allowVolumeExpansion: true              # PVC 용량 증설 허용
```

흐름은 이렇습니다.

1. 개발자가 `storageClassName: fast-ssd`인 PVC를 만듭니다
2. StorageClass의 **CSI 드라이버**가 클라우드 API로 실제 디스크(EBS gp3)를 만듭니다
3. 그 디스크를 나타내는 PV가 자동으로 생성되고 PVC와 연결됩니다
4. Pod가 PVC를 마운트합니다

> **CSI(Container Storage Interface)**는 2편의 CRI처럼 저장소를 위한 표준 인터페이스입니다. 저장소 업체가 CSI 드라이버만 제공하면 쿠버네티스 코드를 고치지 않고 연동할 수 있습니다.

### WaitForFirstConsumer가 필요한 이유

`volumeBindingMode`의 기본값인 `Immediate`는 PVC가 생기자마자 디스크를 만듭니다. 그런데 EBS 같은 블록 디스크는 **특정 가용 영역(AZ)에 묶여** 있습니다.

- 디스크는 `ap-northeast-2a`에 만들어졌는데
- 스케줄러가 Pod를 `ap-northeast-2c`의 노드에 배치하면
- Pod가 디스크를 붙이지 못해 시작하지 못합니다

`WaitForFirstConsumer`는 **Pod가 배치될 노드가 정해진 뒤에 그 노드의 AZ에 디스크를 만들어** 이 문제를 피합니다.

---

## 접근 모드 (Access Modes)

| 모드 | 약어 | 의미 |
|---|---|---|
| ReadWriteOnce | RWO | **한 노드**에서 읽기·쓰기로 마운트 |
| ReadOnlyMany | ROX | 여러 노드에서 읽기 전용으로 마운트 |
| ReadWriteMany | RWX | 여러 노드에서 읽기·쓰기로 마운트 |
| ReadWriteOncePod | RWOP | **한 Pod**에서만 읽기·쓰기로 마운트 |

> **RWO는 "한 Pod"가 아니라 "한 노드"입니다.** 같은 노드에 있는 Pod 여러 개는 RWO 볼륨을 함께 마운트할 수 있습니다. 정말로 한 Pod만 쓰게 하려면 RWOP를 씁니다.

어떤 모드를 쓸 수 있는지는 **저장소 종류가 정합니다**. EBS나 Persistent Disk 같은 블록 디스크는 보통 RWO만 지원하고, 여러 노드에서 동시에 쓰려면(RWX) NFS, AWS EFS 같은 파일 스토리지가 필요합니다.

그래서 RWO PVC 하나를 `replicas: 3`인 Deployment에서 함께 쓰면, Pod가 서로 다른 노드에 배치되는 순간 두 번째 Pod부터는 볼륨을 붙이지 못합니다. Pod마다 자기 디스크가 필요하다면 4편의 **StatefulSet `volumeClaimTemplates`**를 씁니다.

---

## PV 라이프사이클과 반환 정책

PV는 다음 단계를 거칩니다.

| 상태 | 의미 |
|---|---|
| `Available` | 아직 어떤 PVC와도 연결되지 않음 |
| `Bound` | PVC와 연결됨 |
| `Released` | 연결됐던 PVC가 삭제됨. 데이터는 남아 있지만 다른 PVC에 자동으로 연결되지 않음 |
| `Failed` | 자동 반환에 실패함 |

PVC를 지웠을 때 PV와 실제 디스크를 어떻게 할지는 **반환 정책(`reclaimPolicy`)**이 정합니다.

| 정책 | PVC 삭제 시 |
|---|---|
| `Delete` | PV와 **실제 디스크까지 삭제**. 동적 프로비저닝의 기본값 |
| `Retain` | PV와 디스크를 남김 (`Released` 상태). 관리자가 직접 정리하거나 복구 |

> 동적 프로비저닝의 기본값은 `Delete`입니다. **PVC를 지우면 데이터도 함께 사라집니다.** 중요한 데이터라면 `Retain`인 StorageClass를 쓰거나, 볼륨 스냅샷으로 따로 백업해야 합니다.

StatefulSet은 이런 사고를 막기 위해 Pod 수를 줄이거나 StatefulSet을 삭제해도 **PVC를 기본으로 남겨 둡니다**. 다시 늘리면 같은 PVC에 다시 붙습니다.

---

## 직접 확인해 보기

```bash
# 사용 가능한 StorageClass와 기본값 확인 (기본값에는 (default) 표시)
kubectl get storageclass

# PVC를 만들고 상태 확인
kubectl apply -f pvc.yaml
kubectl get pvc

# 자동으로 생성된 PV 확인
kubectl get pv

# PVC가 Pending에서 안 넘어가면 이벤트 확인
kubectl describe pvc data
```

`WaitForFirstConsumer`인 StorageClass라면 PVC만 만들었을 때는 `Pending`으로 남아 있다가, PVC를 쓰는 Pod를 만들면 그때 `Bound`로 바뀝니다. 에러가 아니라 의도된 동작입니다.

> Docker Desktop, kind, minikube 같은 로컬 클러스터에도 노드의 디렉토리를 쓰는 기본 StorageClass가 들어 있어서 동적 프로비저닝 흐름을 그대로 실습할 수 있습니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| Volume | Pod에 붙이는 저장 공간. 컨테이너 재시작에도 유지 |
| `emptyDir` | Pod 수명 동안의 임시 공간. 컨테이너 간 파일 공유 |
| PV | 실제 저장소를 나타내는 클러스터 리소스 |
| PVC | 저장소 요청. Pod는 PVC 이름만 앎 |
| StorageClass | 디스크를 어떻게 만들지 정의. 동적 프로비저닝 |
| 접근 모드 | RWO는 한 노드, RWOP는 한 Pod, RWX는 여러 노드 |
| 반환 정책 | `Delete`는 디스크까지 삭제, `Retain`은 보존 |

---

## 스스로 점검할 질문

<details>
<summary>1. PVC가 계속 Pending 상태입니다. 어떤 원인이 있을 수 있나요?</summary>
<div markdown="1">

조건에 맞는 PV가 없고 동적 프로비저닝할 StorageClass도 없거나(`storageClassName` 오타, 기본 StorageClass 없음), CSI 드라이버가 디스크 생성에 실패했을 수 있습니다. 또는 `WaitForFirstConsumer`라서 PVC를 쓰는 Pod가 생기기를 기다리는 정상 상태일 수도 있습니다. `kubectl describe pvc`의 이벤트로 구분합니다.

</div>
</details>

<details>
<summary>2. RWO PVC 하나를 replicas 3인 Deployment에서 함께 쓰면 어떻게 되나요?</summary>
<div markdown="1">

RWO는 한 노드에서만 마운트할 수 있으므로, Pod들이 같은 노드에 배치되면 동작하지만 다른 노드에 배치된 Pod는 볼륨을 붙이지 못해 시작하지 못합니다. 여러 노드에서 같은 데이터를 써야 하면 RWX를 지원하는 파일 스토리지를, Pod마다 자기 데이터가 필요하면 StatefulSet의 `volumeClaimTemplates`를 씁니다.

</div>
</details>

<details>
<summary>3. 동적 프로비저닝한 PVC를 지우면 데이터는 어떻게 되나요?</summary>
<div markdown="1">

동적 프로비저닝의 기본 `reclaimPolicy`는 `Delete`라서 PV와 실제 디스크까지 삭제되어 데이터가 사라집니다. 보존해야 하는 데이터라면 `reclaimPolicy: Retain`인 StorageClass를 쓰거나 스냅샷 백업을 해 둬야 합니다.

</div>
</details>

---

## 다음 편

[9편](/posts/kubernetes-9/)부터는 3부 운영 편입니다. Pod가 쓸 CPU·메모리를 정하는 **requests와 limits, QoS 클래스**, 그리고 Pod를 원하는 노드에 배치하는 **스케줄링(affinity, taint, toleration)**을 다룹니다.

## 참고

- [Kubernetes 공식 문서 - Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Kubernetes 공식 문서 - Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes 공식 문서 - Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
