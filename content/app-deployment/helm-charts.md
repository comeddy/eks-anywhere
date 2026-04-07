# Helm 차트 활용

Helm을 사용하여 애플리케이션을 패키지 형태로 배포합니다.

## Helm 기본 사용법

### Helm 리포지토리 추가

```bash
# Bitnami 리포지토리 추가
helm repo add bitnami https://charts.bitnami.com/bitnami

# 리포지토리 업데이트
helm repo update

# 차트 검색
helm search repo bitnami/nginx
```

## WordPress 배포 예제

### 1. 네임스페이스 생성

```bash
kubectl create namespace wordpress
```

### 2. Helm으로 배포

```bash
helm install my-wordpress bitnami/wordpress \
  --namespace wordpress \
  --set service.type=NodePort \
  --set service.nodePorts.http=30080 \
  --set wordpressUsername=admin \
  --set wordpressPassword=workshop2024 \
  --set mariadb.auth.rootPassword=rootpass \
  --set persistence.enabled=false \
  --set mariadb.primary.persistence.enabled=false
```

> **참고:** Docker 프로바이더에서는 PersistentVolume이 제한적이므로 `persistence.enabled=false`로 설정합니다. 프로덕션 환경에서는 적절한 StorageClass를 사용하세요.

### 3. 배포 상태 확인

```bash
# Helm 릴리스 확인
helm list -n wordpress

# Pod 상태 확인
kubectl get pods -n wordpress -w

# 접속 정보 확인
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')
echo "WordPress: http://${NODE_IP}:30080"
echo "Username: admin"
echo "Password: workshop2024"
```

## Helm 릴리스 관리

### 업그레이드

```bash
helm upgrade my-wordpress bitnami/wordpress \
  --namespace wordpress \
  --set service.type=NodePort \
  --set service.nodePorts.http=30080 \
  --set replicaCount=2 \
  --set persistence.enabled=false \
  --set mariadb.primary.persistence.enabled=false
```

### 롤백

```bash
# 릴리스 히스토리 확인
helm history my-wordpress -n wordpress

# 이전 버전으로 롤백
helm rollback my-wordpress 1 -n wordpress
```

## 리소스 정리

```bash
helm uninstall my-wordpress -n wordpress
kubectl delete namespace wordpress
```
