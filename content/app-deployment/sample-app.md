# 샘플 애플리케이션 배포

간단한 웹 애플리케이션을 배포하여 EKS Anywhere 클러스터가 정상 동작하는지 확인합니다.

## Nginx 배포

### 1. Deployment 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-demo
  labels:
    app: nginx-demo
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-demo
  template:
    metadata:
      labels:
        app: nginx-demo
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            cpu: 100m
            memory: 128Mi
          limits:
            cpu: 250m
            memory: 256Mi
EOF
```

### 2. Service 생성

```bash
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nginx-demo-svc
spec:
  selector:
    app: nginx-demo
  ports:
  - port: 80
    targetPort: 80
  type: NodePort
EOF
```

### 3. 배포 확인

```bash
# Pod 상태 확인
kubectl get pods -l app=nginx-demo

# Service 확인
kubectl get svc nginx-demo-svc

# Pod 상세 정보
kubectl describe deployment nginx-demo
```

### 4. 접속 테스트

```bash
# NodePort 확인
NODE_PORT=$(kubectl get svc nginx-demo-svc -o jsonpath='{.spec.ports[0].nodePort}')
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')

echo "접속 URL: http://${NODE_IP}:${NODE_PORT}"

# curl로 확인
curl -s http://${NODE_IP}:${NODE_PORT} | head -5
```

## 스케일링 테스트

```bash
# 수평 스케일링
kubectl scale deployment nginx-demo --replicas=5

# Pod 분산 확인
kubectl get pods -l app=nginx-demo -o wide

# 원복
kubectl scale deployment nginx-demo --replicas=3
```

## 리소스 정리

```bash
kubectl delete deployment nginx-demo
kubectl delete svc nginx-demo-svc
```

> **팁:** Docker 프로바이더 환경에서는 `NodePort`가 가장 간단한 서비스 노출 방법입니다. 프로덕션 환경에서는 MetalLB를 통한 `LoadBalancer` 타입을 사용합니다.
