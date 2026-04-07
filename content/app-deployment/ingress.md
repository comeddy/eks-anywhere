# Ingress 설정

Ingress Controller를 설치하고 HTTP 라우팅을 구성합니다.

## Nginx Ingress Controller 설치

```bash
# Ingress Nginx 리포지토리 추가
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# 설치
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=NodePort \
  --set controller.service.nodePorts.http=30080 \
  --set controller.service.nodePorts.https=30443
```

### 설치 확인

```bash
kubectl get pods -n ingress-nginx
kubectl get svc -n ingress-nginx
```

## 애플리케이션 배포 및 Ingress 구성

### 두 개의 애플리케이션 배포

```bash
# App 1: Hello World
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-hello
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
      - name: hello
        image: hashicorp/http-echo
        args:
          - "-text=Hello from EKS Anywhere!"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app-hello-svc
spec:
  selector:
    app: hello
  ports:
  - port: 80
    targetPort: 5678
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app-goodbye
spec:
  replicas: 2
  selector:
    matchLabels:
      app: goodbye
  template:
    metadata:
      labels:
        app: goodbye
    spec:
      containers:
      - name: goodbye
        image: hashicorp/http-echo
        args:
          - "-text=Goodbye from EKS Anywhere!"
        ports:
        - containerPort: 5678
---
apiVersion: v1
kind: Service
metadata:
  name: app-goodbye-svc
spec:
  selector:
    app: goodbye
  ports:
  - port: 80
    targetPort: 5678
EOF
```

### Ingress 리소스 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: demo-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /hello
        pathType: Prefix
        backend:
          service:
            name: app-hello-svc
            port:
              number: 80
      - path: /goodbye
        pathType: Prefix
        backend:
          service:
            name: app-goodbye-svc
            port:
              number: 80
EOF
```

### 테스트

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')

# Hello 엔드포인트
curl http://${NODE_IP}:30080/hello

# Goodbye 엔드포인트
curl http://${NODE_IP}:30080/goodbye
```

## 리소스 정리

```bash
kubectl delete ingress demo-ingress
kubectl delete deploy app-hello app-goodbye
kubectl delete svc app-hello-svc app-goodbye-svc
helm uninstall ingress-nginx -n ingress-nginx
kubectl delete namespace ingress-nginx
```

> **팁:** 프로덕션 환경에서는 EKS Anywhere Curated Package인 **Emissary Ingress**를 사용하는 것을 권장합니다.
