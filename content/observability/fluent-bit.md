# Fluent Bit 로깅

Fluent Bit을 설치하여 컨테이너 로그를 수집합니다.

## Fluent Bit이란?

**Fluent Bit**은 경량 로그 수집기로, 컨테이너 로그를 수집하여 다양한 백엔드로 전달합니다. DaemonSet으로 모든 노드에 배포되어 `/var/log/containers/*.log` 파일을 수집합니다.

## Helm을 통한 설치

```bash
helm repo add fluent https://fluent.github.io/helm-charts
helm repo update

helm install fluent-bit fluent/fluent-bit \
  --namespace logging \
  --create-namespace
```

### 설치 확인

```bash
# DaemonSet 확인
kubectl get daemonset -n logging

# Pod 확인
kubectl get pods -n logging -o wide
```

## 테스트: 로그 생성 및 수집 확인

### 로그를 생성하는 샘플 앱 배포

```bash
cat <<EOF | kubectl apply -f -
apiVersion: apps/v1
kind: Deployment
metadata:
  name: log-generator
spec:
  replicas: 1
  selector:
    matchLabels:
      app: log-generator
  template:
    metadata:
      labels:
        app: log-generator
    spec:
      containers:
      - name: logger
        image: busybox
        command: ["/bin/sh", "-c"]
        args:
          - while true; do echo "Hello from EKS Anywhere - $(date)"; sleep 5; done
EOF
```

### Fluent Bit 로그에서 수집 확인

```bash
FB_POD=$(kubectl get pods -n logging -l app.kubernetes.io/name=fluent-bit -o jsonpath='{.items[0].metadata.name}')
kubectl logs -n logging $FB_POD --tail=30 | grep "log-generator"
```

## 리소스 정리

```bash
kubectl delete deploy log-generator
helm uninstall fluent-bit -n logging
kubectl delete namespace logging
```

> **참고:** AWS 환경과 연동하려면 Fluent Bit의 **CloudWatch Logs** 출력 플러그인을 사용하여 로그를 AWS CloudWatch로 전송할 수 있습니다.
