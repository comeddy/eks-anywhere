# MetalLB 로드밸런서

MetalLB를 설치하여 온프레미스 환경에서 LoadBalancer 타입의 서비스를 사용합니다.

## MetalLB란?

클라우드 환경에서는 `LoadBalancer` 타입의 서비스가 자동으로 외부 로드밸런서를 프로비저닝합니다. 하지만 온프레미스 환경에는 이런 기능이 없습니다. **MetalLB**가 이 역할을 대신합니다.

## Helm을 통한 MetalLB 설치

```bash
helm repo add metallb https://metallb.github.io/metallb
helm repo update

kubectl create namespace metallb-system

helm install metallb metallb/metallb \
  --namespace metallb-system \
  --wait
```

## IP 주소 풀 설정

```bash
cat <<EOF | kubectl apply -f -
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 172.18.0.100-172.18.0.200
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-pool
EOF
```

> **경고:** IP 주소 범위는 노드의 네트워크와 **같은 서브넷**이어야 하며, 다른 장치와 **충돌하지 않는** 범위를 사용해야 합니다.

## LoadBalancer 서비스 테스트

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-lb-test
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx-lb
  template:
    metadata:
      labels:
        app: nginx-lb
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-lb-svc
spec:
  type: LoadBalancer
  selector:
    app: nginx-lb
  ports:
  - port: 80
    targetPort: 80
EOF
```

```bash
# External IP 확인
kubectl get svc nginx-lb-svc

EXTERNAL_IP=$(kubectl get svc nginx-lb-svc -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
curl http://${EXTERNAL_IP}
```

## 리소스 정리

```bash
kubectl delete deploy nginx-lb-test
kubectl delete svc nginx-lb-svc
helm uninstall metallb -n metallb-system
kubectl delete namespace metallb-system
```
