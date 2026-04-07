# Emissary Ingress

Emissary Ingress를 설치하여 API 게이트웨이 기능을 구성합니다.

## Emissary Ingress란?

**Emissary Ingress**는 Envoy Proxy 기반의 API 게이트웨이로, EKS Anywhere의 Curated Package 중 하나입니다.

### 주요 기능
- HTTP/HTTPS 라우팅
- TLS 종단
- 속도 제한 (Rate Limiting)
- 인증/인가
- 트래픽 미러링
- 카나리 배포

## Helm을 통한 설치

```bash
helm repo add datawire https://app.getambassador.io
helm repo update

kubectl apply -f https://app.getambassador.io/yaml/emissary/3.9.1/emissary-crds.yaml
kubectl wait --timeout=90s --for=condition=available deployment emissary-apiext -n emissary-system

helm install emissary-ingress datawire/emissary-ingress \
  --namespace emissary \
  --create-namespace \
  --set service.type=NodePort
```

## Mapping 리소스 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: getambassador.io/v3alpha1
kind: Mapping
metadata:
  name: quote-mapping
spec:
  hostname: "*"
  prefix: /quote/
  service: quote-svc:80
EOF
```

## 리소스 정리

```bash
helm uninstall emissary-ingress -n emissary
kubectl delete namespace emissary
```

> **팁:** Emissary Ingress는 Nginx Ingress Controller보다 더 풍부한 트래픽 관리 기능을 제공합니다. 특히 카나리 배포와 트래픽 미러링이 필요한 경우 좋은 선택입니다.
