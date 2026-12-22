---
title: "[Kubernetes #7] ConfigMap과 Secret: 설정과 비밀값을 이미지에서 분리하기"
author: shurimp
date: 2026-12-22 01:30:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, configmap, secret, 시크릿, 환경변수, envfrom, 볼륨 마운트, base64, encryption at rest, sealed secrets, external secrets, 12 factor, spring boot 설정, rollout restart]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [6편](/posts/kubernetes-6/)에서 Ingress와 Gateway의 TLS 인증서를 Secret으로 지정했습니다. 7편에서는 이처럼 **이미지에 넣으면 안 되는 설정값과 비밀값을 관리하는 ConfigMap과 Secret**을 정리합니다. 환경변수와 볼륨 마운트 중 무엇을 쓸지, 설정을 바꿨는데 왜 반영이 안 되는지, Secret이 정말 안전한지도 다룹니다.

## 주요 키워드

- 설정 분리, 12-Factor App
- ConfigMap, Secret
- 환경변수(`env`, `envFrom`) vs 볼륨 마운트
- 설정 변경 반영, `kubectl rollout restart`, `immutable`
- base64는 암호화가 아님, Encryption at Rest, RBAC
- Sealed Secrets, External Secrets Operator

---

## 설정을 이미지에서 분리하는 이유

같은 애플리케이션이라도 환경마다 설정이 다릅니다.

| 설정 | 개발 | 운영 |
|---|---|---|
| DB 주소 | `postgres-dev` | `postgres-prod` |
| 로그 레벨 | `DEBUG` | `INFO` |
| 외부 API 키 | 테스트 키 | 실제 키 |

이 값을 이미지 안에 넣으면 환경마다 이미지를 따로 빌드해야 하고, 비밀번호가 이미지 레지스트리에 그대로 남습니다.

그래서 **이미지는 하나로 만들고 설정은 실행할 때 주입**하는 것이 원칙입니다. 12-Factor App의 "설정은 환경에 저장한다(Config)" 원칙과 같습니다. 쿠버네티스에서는 일반 설정은 **ConfigMap**, 비밀값은 **Secret**으로 주입합니다.

---

## ConfigMap

**key-value 형태의 일반 설정값을 저장하는 리소스**입니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  SPRING_PROFILES_ACTIVE: prod
  LOG_LEVEL: INFO
  application-prod.yml: |        # 파일 내용 전체를 값으로 넣을 수도 있음
    server:
      shutdown: graceful
    app:
      feature-flag: true
```

명령어로 만들 수도 있습니다.

```bash
# 값을 직접 지정
kubectl create configmap app-config \
  --from-literal=SPRING_PROFILES_ACTIVE=prod \
  --from-literal=LOG_LEVEL=INFO

# 파일로 생성 (파일 이름이 key, 파일 내용이 value)
kubectl create configmap app-config --from-file=application-prod.yml
```

> ConfigMap 하나에 담을 수 있는 데이터는 **최대 1MiB**입니다. 큰 파일을 넣는 용도가 아닙니다.

---

## Pod에 주입하는 두 가지 방법

### 1. 환경변수로 주입

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      env:
        - name: LOG_LEVEL                 # 특정 key만 골라서
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LOG_LEVEL
      envFrom:
        - configMapRef:                   # ConfigMap의 모든 key를 환경변수로
            name: app-config
```

Spring Boot는 환경변수를 설정 속성에 자동으로 연결합니다(Relaxed Binding). `SPRING_DATASOURCE_URL` 환경변수는 `spring.datasource.url` 속성이 됩니다. 그래서 대부분의 설정을 코드 변경 없이 환경변수로 넣을 수 있습니다.

### 2. 볼륨으로 마운트

```yaml
spec:
  containers:
    - name: app
      image: my-app:1.0
      volumeMounts:
        - name: config
          mountPath: /config               # /config/application-prod.yml 파일이 생김
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: app-config
        items:                             # 생략하면 모든 key가 파일로 생김
          - key: application-prod.yml
            path: application-prod.yml
```

ConfigMap의 각 key가 파일 이름, value가 파일 내용이 됩니다. Spring Boot는 실행 위치의 `config/` 디렉토리를 기본으로 읽고, 다른 위치라면 `SPRING_CONFIG_ADDITIONAL_LOCATION` 환경변수로 경로를 지정할 수 있습니다.

### 무엇을 쓸까

| | 환경변수 | 볼륨 마운트 |
|---|---|---|
| 적합한 값 | 짧은 단일 값 | 설정 파일 전체, 인증서 |
| ConfigMap을 바꾸면 | **반영 안 됨.** Pod를 재시작해야 함 | 마운트된 파일이 **일정 시간 뒤 갱신됨** |
| 노출 위험 | 프로세스 환경에 남아 로그·덤프에 찍히기 쉬움 | 파일 권한으로 제어 가능 |

> 볼륨으로 마운트한 파일은 kubelet이 주기적으로 동기화하기 때문에 보통 수십 초에서 1분 정도 뒤에 바뀝니다. 다만 **`subPath`로 마운트한 파일은 갱신되지 않고**, 파일이 바뀌어도 **애플리케이션이 다시 읽어야** 반영됩니다. 대부분의 앱은 시작할 때 한 번만 설정을 읽습니다.

---

## 설정을 바꿨는데 반영이 안 될 때

ConfigMap을 수정해도 이미 떠 있는 Pod는 그대로입니다. 가장 확실한 방법은 **Pod를 새로 만드는 것**입니다.

```bash
kubectl rollout restart deployment/web
```

`rollout restart`는 Pod 템플릿에 재시작 시각 어노테이션을 추가해 4편의 롤링 업데이트를 일으킵니다. 무중단으로 Pod가 교체되면서 새 설정을 읽습니다.

더 깔끔한 방법은 **설정이 바뀌면 이름도 바뀌게** 하는 것입니다. 12편의 Kustomize는 `configMapGenerator`로 ConfigMap 이름 뒤에 내용 해시를 붙여 주고(`app-config-7h2k9m4t5f`), Deployment가 참조하는 이름도 함께 바꿉니다. Pod 템플릿이 바뀌니 자동으로 롤링 업데이트가 일어나고, 이전 ConfigMap이 남아 있어 롤백도 됩니다.

> 바뀌면 안 되는 설정은 `immutable: true`로 만들 수 있습니다. 실수로 수정되는 것을 막고, kubelet이 변경을 감시하지 않아도 되어 API 서버 부하도 줄어듭니다.

---

## Secret

**비밀번호, API 키, 인증서처럼 민감한 값을 저장하는 리소스**입니다. 사용법은 ConfigMap과 거의 같습니다.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:                      # 평문으로 쓰면 저장할 때 base64로 바꿔 줌
  username: app
  password: change-me
```

```yaml
spec:
  containers:
    - name: app
      env:
        - name: SPRING_DATASOURCE_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
```

### Secret 타입

| 타입 | 용도 |
|---|---|
| `Opaque` (기본값) | 임의의 key-value |
| `kubernetes.io/tls` | TLS 인증서와 키 (`tls.crt`, `tls.key`). 6편의 Ingress·Gateway에서 사용 |
| `kubernetes.io/dockerconfigjson` | 비공개 이미지 레지스트리 인증 정보. Pod의 `imagePullSecrets`에 지정 |
| `kubernetes.io/basic-auth` | 사용자 이름과 비밀번호 |

### base64는 암호화가 아니다

Secret을 YAML로 조회하면 값이 알아볼 수 없는 문자열로 보이지만, 이건 **base64 인코딩일 뿐**입니다. 누구나 바로 디코딩할 수 있습니다.

```bash
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d
```

ConfigMap과 다른 점은 "민감한 값"이라는 표시가 붙어 별도로 다뤄진다는 것 정도입니다.

- RBAC로 Secret 조회 권한을 ConfigMap과 따로 제한할 수 있습니다
- 볼륨으로 마운트하면 노드 디스크가 아닌 메모리(tmpfs)에 저장됩니다
- 해당 Secret을 쓰는 Pod가 있는 노드에만 전달됩니다

### Secret을 제대로 보호하려면

| 위험 | 대응 |
|---|---|
| 클러스터 사용자가 Secret을 조회 | RBAC로 `secrets`의 `get`, `list` 권한을 최소화 (11편) |
| etcd에 평문(base64)으로 저장 | **Encryption at Rest** 설정, 가능하면 KMS 연동. 관리형 쿠버네티스는 옵션으로 제공 |
| Secret YAML을 Git에 커밋 | Git에는 암호화된 값만 두거나 외부 저장소를 참조 |

Git에 Secret을 두지 않는 대표적인 방법은 두 가지입니다.

- **Sealed Secrets**: 클러스터의 공개키로 암호화한 `SealedSecret`을 Git에 커밋하고, 클러스터 안의 컨트롤러만 복호화해 Secret을 만듭니다
- **External Secrets Operator**: Vault, AWS Secrets Manager 같은 외부 저장소의 값을 읽어 Secret으로 동기화합니다. Git에는 "어디서 어떤 값을 가져올지"만 적습니다

12편의 GitOps에서 다시 이어집니다.

---

## 직접 확인해 보기

```bash
# ConfigMap, Secret 만들기
kubectl create configmap app-config --from-literal=LOG_LEVEL=INFO
kubectl create secret generic db-secret --from-literal=password=change-me

# 내용 확인
kubectl get configmap app-config -o yaml
kubectl get secret db-secret -o yaml

# base64 디코딩해 보기
kubectl get secret db-secret -o jsonpath='{.data.password}' | base64 -d

# Pod 안에서 환경변수와 마운트된 파일 확인
kubectl exec -it <pod-name> -- env
kubectl exec -it <pod-name> -- ls /config

# ConfigMap 수정 후 롤링 재시작
kubectl edit configmap app-config
kubectl rollout restart deployment/web
```

`kubectl get secret -o yaml`의 `data` 값을 `base64 -d`로 바로 원래 값으로 돌릴 수 있다는 걸 직접 확인해 보면, Secret이 암호화가 아니라는 점이 확실히 와닿습니다.

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| 설정 분리 | 이미지는 하나, 설정은 실행할 때 주입 |
| ConfigMap | 일반 설정값. 최대 1MiB |
| Secret | 민감한 값. base64 인코딩일 뿐 암호화는 아님 |
| 환경변수 주입 | 간단하지만 값이 바뀌면 Pod 재시작 필요 |
| 볼륨 마운트 | 파일로 주입, 일정 시간 뒤 갱신 (`subPath` 제외) |
| 변경 반영 | `rollout restart` 또는 해시 붙은 이름으로 롤링 업데이트 |
| Secret 보호 | RBAC + Encryption at Rest + Git엔 암호화된 값이나 외부 참조만 |

---

## 스스로 점검할 질문

<details>
<summary>1. ConfigMap 값을 바꿨는데 애플리케이션에 반영되지 않습니다. 왜 그럴까요?</summary>
<div markdown="1">

환경변수로 주입했다면 Pod가 시작될 때 한 번만 값이 들어가므로 Pod를 다시 만들어야 합니다. 볼륨으로 마운트했다면 파일은 일정 시간 뒤 갱신되지만 `subPath` 마운트는 갱신되지 않고, 애플리케이션이 파일을 다시 읽지 않으면 반영되지 않습니다. `kubectl rollout restart`로 Pod를 교체하는 것이 가장 확실합니다.

</div>
</details>

<details>
<summary>2. Secret에 넣었으니 비밀번호는 안전한가요?</summary>
<div markdown="1">

아닙니다. Secret 값은 base64로 인코딩되어 있을 뿐이라 조회 권한만 있으면 누구나 디코딩할 수 있고, 별도 설정이 없으면 etcd에도 암호화되지 않은 상태로 저장됩니다. RBAC로 조회 권한을 제한하고, Encryption at Rest를 켜고, Git에는 Sealed Secrets나 External Secrets Operator로 평문이 남지 않게 해야 합니다.

</div>
</details>

<details>
<summary>3. 같은 이미지를 개발과 운영에 함께 쓰려면 어떻게 하나요?</summary>
<div markdown="1">

환경마다 다른 값(DB 주소, 프로필, API 키 등)을 이미지 밖으로 빼서 환경별 ConfigMap과 Secret으로 만들고, Pod에 환경변수나 볼륨으로 주입합니다. 이미지는 그대로 두고 주입하는 설정만 환경별로 바꿉니다.

</div>
</details>

---

## 다음 편

[8편](/posts/kubernetes-8/)에서는 Pod가 다시 만들어져도 데이터가 남아 있어야 할 때 쓰는 **쿠버네티스 스토리지**(Volume, PV, PVC, StorageClass)를 다룹니다.

## 참고

- [Kubernetes 공식 문서 - ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes 공식 문서 - Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes 공식 문서 - Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
