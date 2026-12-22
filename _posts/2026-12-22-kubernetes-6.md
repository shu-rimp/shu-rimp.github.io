---
title: "[Kubernetes #6] Ingress와 Gateway API: L7 라우팅으로 외부 트래픽 받기"
author: shurimp
date: 2026-12-22 01:25:00 +0900
categories: ["DevOps", "Kubernetes"]
tags: [kubernetes, 쿠버네티스, k8s, ingress, 인그레스, ingress controller, ingressclass, gateway api, gateway, gatewayclass, httproute, l7 라우팅, tls, 카나리 배포, canary, ingress-nginx, envoy gateway]
# 이미지 삽입 시 아래 줄 주석 제거
image: 
   path: posts/14-1.png
   alt: Kubernetes
---

> [5편](/posts/kubernetes-5/)에서 LoadBalancer 타입 Service로 외부에 서비스를 노출할 수 있지만, Service마다 로드밸런서가 생기고 URL 경로로 나눠 보낼 수 없다는 한계를 봤습니다. 6편에서는 하나의 진입점에서 **도메인과 경로에 따라 여러 Service로 HTTP 트래픽을 나눠 주는 Ingress와 Gateway API**를 정리합니다.

## 주요 키워드

- L4 vs L7 라우팅
- Ingress, Ingress Controller, IngressClass
- 호스트·경로 기반 라우팅, `pathType`, TLS 종료
- Gateway API: GatewayClass, Gateway, HTTPRoute
- 역할 분리, 가중치 기반 트래픽 분할(카나리)

---

## L4와 L7

5편의 Service는 **L4(TCP/UDP)** 수준에서 동작합니다. IP와 포트만 보고 트래픽을 넘기기 때문에 HTTP 요청의 내용은 모릅니다.

웹 서비스를 운영하면 보통 이런 규칙이 필요합니다.

- `api.example.com`은 API 서버로, `www.example.com`은 프론트엔드로
- `/api/*`는 백엔드로, 나머지는 프론트엔드로
- HTTPS 인증서는 한 곳에서 처리

이건 HTTP의 Host 헤더와 URL 경로를 봐야 하는 **L7(애플리케이션 계층) 라우팅**입니다.

```text
인터넷 ──▶ LB 1개 ──▶ L7 라우터 ──┬─ api.example.com      ──▶ api Service
                                   ├─ www.example.com/      ──▶ frontend Service
                                   └─ www.example.com/admin ──▶ admin Service
```

쿠버네티스에서 이 L7 라우터를 선언하는 방법이 **Ingress**와 그 후속인 **Gateway API**입니다.

---

## Ingress

### Ingress 리소스와 Ingress Controller

Ingress는 두 부분으로 나뉩니다.

- **Ingress 리소스**: "이 도메인, 이 경로는 이 Service로"라는 **규칙**을 적은 YAML
- **Ingress Controller**: 그 규칙을 읽어 실제로 트래픽을 처리하는 **프록시 서버**(NGINX, Traefik, HAProxy, 클라우드 로드밸런서 등)

> Ingress 리소스만 만들고 **Ingress Controller를 설치하지 않으면 아무 일도 일어나지 않습니다.** 쿠버네티스는 Ingress의 규칙 형식만 정의하고, 처리하는 구현체는 따로 설치해야 합니다. 이 점이 Deployment나 Service와 다릅니다.

Ingress Controller는 보통 LoadBalancer Service 하나로 외부에 노출되고, 그 뒤에서 모든 Ingress 규칙을 처리합니다. 로드밸런서는 하나만 있으면 됩니다.

### Ingress YAML

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main
spec:
  ingressClassName: nginx          # 어떤 Ingress Controller가 처리할지
  tls:
    - hosts:
        - www.example.com
        - api.example.com
      secretName: example-tls      # 인증서가 담긴 Secret (7편)
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api
                port:
                  number: 80
    - host: www.example.com
      http:
        paths:
          - path: /admin
            pathType: Prefix
            backend:
              service:
                name: admin
                port:
                  number: 80
          - path: /
            pathType: Prefix
            backend:
              service:
                name: frontend
                port:
                  number: 80
```

- **`ingressClassName`**: 클러스터에 Ingress Controller가 여러 개 있을 수 있어서, 어느 컨트롤러가 이 규칙을 처리할지 IngressClass로 지정합니다
- **`tls`**: 인증서 Secret을 지정하면 Ingress Controller에서 HTTPS를 종료(TLS termination)하고, 뒤의 Service로는 HTTP로 보냅니다. cert-manager를 쓰면 Let's Encrypt 인증서 발급과 갱신을 자동화할 수 있습니다
- **`rules`**: 호스트와 경로별로 어느 Service의 어느 포트로 보낼지 적습니다

| pathType | 매칭 방식 |
|---|---|
| `Exact` | 경로가 정확히 일치할 때만 (`/admin`은 `/admin/`과 다름) |
| `Prefix` | `/` 단위 경로 요소로 앞부분이 일치할 때 (`/admin`은 `/admin/users`와 매칭, `/administrator`와는 불일치) |
| `ImplementationSpecific` | Ingress Controller 구현에 맡김 |

### Ingress의 한계

Ingress는 오래 쓰였지만 몇 가지 한계가 있습니다.

- **표준 기능이 너무 적습니다.** 호스트·경로 라우팅과 TLS 정도만 표준이고, 헤더 기반 라우팅, 트래픽 비율 분할, URL 재작성, 타임아웃 같은 기능은 표준에 없습니다
- 그래서 **컨트롤러마다 다른 어노테이션**으로 기능을 확장합니다. 예를 들어 NGINX 계열은 `nginx.ingress.kubernetes.io/rewrite-target` 같은 어노테이션을 씁니다. 컨트롤러를 바꾸면 어노테이션을 전부 다시 써야 합니다
- **역할이 섞여 있습니다.** 인프라 담당자가 정할 TLS·로드밸런서 설정과 개발자가 정할 경로 규칙이 한 리소스에 같이 들어갑니다

> 쿠버네티스 공식 문서는 Ingress API가 **동결(frozen)**되어 더 이상 기능이 추가되지 않으며, 새로 시작한다면 Gateway API를 권장한다고 안내합니다. Ingress API가 삭제되는 건 아니라서 기존 Ingress는 계속 동작합니다.
>
> 또 가장 널리 쓰이던 컨트롤러인 커뮤니티 **ingress-nginx** 프로젝트는 2025년 11월에 은퇴를 발표했고, 2026년 3월로 유지보수(릴리스, 보안 패치)가 종료되었습니다. 이미 배포된 컨트롤러가 바로 멈추지는 않지만, 새로 구성한다면 다른 컨트롤러나 Gateway API 구현체를 선택하는 게 좋습니다.

---

## Gateway API

Gateway API는 Ingress의 한계를 해결하기 위해 쿠버네티스 SIG Network가 만든 **차세대 트래픽 라우팅 API**입니다. 2023년 10월에 v1.0으로 핵심 리소스가 GA되었습니다.

### 역할별로 나뉜 리소스

Gateway API의 가장 큰 특징은 **누가 무엇을 관리하는지에 따라 리소스를 나눴다**는 점입니다.

| 리소스 | 관리 주체 | 역할 |
|---|---|---|
| **GatewayClass** | 인프라 제공자 | 어떤 구현체(Envoy Gateway, Istio, Cilium 등)를 쓸지 정의. IngressClass와 비슷 |
| **Gateway** | 클러스터 운영자 | 실제 진입점. 어떤 포트·프로토콜·인증서로 트래픽을 받을지 정의 |
| **HTTPRoute** | 애플리케이션 개발자 | 호스트·경로·헤더별로 어느 Service로 보낼지 정의 |

```text
GatewayClass (envoy)
   └── Gateway (main-gateway: 443 포트, TLS)         ← 운영팀
          ├── HTTPRoute (api-route)      → api Service      ← API 팀
          └── HTTPRoute (frontend-route) → frontend Service ← 프론트 팀
```

운영팀은 Gateway 하나만 관리하고, 각 팀은 자기 네임스페이스에서 자기 HTTPRoute만 관리하면 됩니다.

### Gateway와 HTTPRoute YAML

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: main-gateway
  namespace: infra
spec:
  gatewayClassName: envoy
  listeners:
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "*.example.com"
      tls:
        certificateRefs:
          - name: example-tls
      allowedRoutes:
        namespaces:
          from: All              # 다른 네임스페이스의 HTTPRoute도 붙을 수 있게 허용
```

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: api-route
  namespace: api
spec:
  parentRefs:
    - name: main-gateway         # 어느 Gateway에 붙을지
      namespace: infra
  hostnames:
    - api.example.com
  rules:
    - matches:
        - headers:
            - name: x-beta-user
              value: "true"
      backendRefs:
        - name: api-v2
          port: 80
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: api-v1
          port: 80
          weight: 90             # 트래픽의 90%
        - name: api-v2
          port: 80
          weight: 10             # 트래픽의 10% (카나리 배포)
```

Ingress에서는 어노테이션으로 처리하던 기능이 **표준 필드**로 들어와 있습니다.

- **헤더 기반 라우팅**: `x-beta-user: true` 헤더가 있으면 v2로
- **가중치 기반 분할**: 나머지 요청은 v1에 90%, v2에 10%를 보내는 카나리 배포
- 그 밖에 URL 재작성, 리다이렉트, 요청 헤더 수정, 미러링 등

HTTP 외에 gRPC를 위한 GRPCRoute도 정식 리소스로 제공됩니다.

### 사용하려면

Gateway API 리소스는 쿠버네티스에 기본으로 들어 있지 않고 **CRD(Custom Resource Definition)로 따로 설치**합니다. 그리고 Ingress처럼 처리할 구현체가 필요합니다. Envoy Gateway, Istio, Cilium, NGINX Gateway Fabric, Traefik, Kong 등이 Gateway API를 지원합니다.

---

## Ingress vs Gateway API

| | Ingress | Gateway API |
|---|---|---|
| 리소스 구성 | Ingress 하나 | GatewayClass, Gateway, HTTPRoute 등으로 분리 |
| 역할 분리 | 한 리소스에 인프라·앱 설정이 섞임 | 운영자는 Gateway, 개발자는 Route |
| 고급 기능 | 컨트롤러별 어노테이션 | 헤더 매칭, 가중치 분할 등이 표준 필드 |
| 이식성 | 어노테이션 때문에 낮음 | 표준 필드라 구현체를 바꾸기 쉬움 |
| 프로토콜 | HTTP/HTTPS | HTTP, gRPC 등 (TCP·UDP는 확장 기능) |
| 상태 | 동결, 유지만 됨 | 활발히 발전 중 |

---

## 직접 확인해 보기

```bash
# 설치된 Ingress Controller 종류
kubectl get ingressclass

# Ingress 목록과 할당된 외부 주소
kubectl get ingress
kubectl describe ingress main

# Gateway API CRD가 설치되어 있다면
kubectl get gatewayclass
kubectl get gateway -A
kubectl get httproute -A
kubectl describe httproute api-route -n api
```

HTTPRoute를 `describe`하면 `status`에 Gateway가 이 Route를 받아들였는지(`Accepted`), 백엔드 Service를 찾았는지(`ResolvedRefs`)가 표시됩니다. Route가 동작하지 않을 때 가장 먼저 볼 곳입니다.

로컬에서 DNS 없이 호스트 기반 규칙을 테스트할 때는 Host 헤더를 직접 넣으면 됩니다.

```bash
curl -H "Host: api.example.com" http://<Ingress 또는 Gateway 주소>/
```

---

## 정리

| 개념 | 한 줄 정리 |
|---|---|
| L7 라우팅 | Host 헤더와 URL 경로를 보고 트래픽을 나눔 |
| Ingress | 호스트·경로 → Service 규칙. 동결되어 유지만 됨 |
| Ingress Controller | Ingress 규칙을 실제로 처리하는 프록시. 따로 설치해야 함 |
| GatewayClass | 어떤 구현체를 쓸지 (인프라 제공자) |
| Gateway | 포트·프로토콜·TLS를 정한 진입점 (클러스터 운영자) |
| HTTPRoute | 호스트·경로·헤더별 라우팅 규칙 (개발자) |
| 가중치 분할 | `weight`로 버전별 트래픽 비율 조절 (카나리) |

---

## 스스로 점검할 질문

<details>
<summary>1. Ingress를 만들었는데 외부 주소(ADDRESS)가 비어 있고 접속도 안 됩니다. 왜 그럴까요?</summary>
<div markdown="1">

Ingress Controller가 설치되어 있지 않거나, `ingressClassName`이 설치된 컨트롤러의 IngressClass와 맞지 않을 가능성이 큽니다. Ingress 리소스는 규칙일 뿐이고, 처리할 컨트롤러가 있어야 동작합니다. `kubectl get ingressclass`로 확인합니다.

</div>
</details>

<details>
<summary>2. Gateway API가 Gateway와 HTTPRoute를 나눈 이유는 무엇인가요?</summary>
<div markdown="1">

관리 주체가 다르기 때문입니다. 포트, 인증서, 로드밸런서 같은 진입점 설정은 클러스터 운영자가 Gateway로 관리하고, 서비스별 경로 규칙은 각 개발 팀이 자기 네임스페이스의 HTTPRoute로 관리합니다. 서로의 설정을 건드리지 않고 독립적으로 바꿀 수 있습니다.

</div>
</details>

<details>
<summary>3. 새 버전에 트래픽의 10%만 보내는 카나리 배포를 Gateway API로 어떻게 구성하나요?</summary>
<div markdown="1">

HTTPRoute의 한 규칙에 `backendRefs`로 기존 버전 Service와 새 버전 Service를 함께 적고, 각각 `weight: 90`, `weight: 10`을 줍니다. 문제가 없으면 비율을 점점 바꿔 새 버전으로 옮깁니다. Ingress에서는 컨트롤러별 어노테이션으로 해야 하던 기능입니다.

</div>
</details>

---

## 다음 편

[7편](/posts/kubernetes-7/)에서는 Ingress의 TLS 인증서처럼 이미지에 넣으면 안 되는 설정과 비밀값을 관리하는 **ConfigMap과 Secret**을 다룹니다.

## 참고

- [Kubernetes 공식 문서 - Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes 공식 문서 - Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Gateway API 공식 문서](https://gateway-api.sigs.k8s.io/)
- [Kubernetes 블로그 - Ingress NGINX Retirement: What You Need to Know](https://kubernetes.io/blog/2025/11/11/ingress-nginx-retirement/)
