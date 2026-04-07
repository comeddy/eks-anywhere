# Harbor 레지스트리

Harbor 컨테이너 레지스트리를 설치하여 이미지를 로컬에서 관리합니다.

## Harbor란?

**Harbor**는 CNCF Graduated 프로젝트로, 컨테이너 이미지를 저장, 서명, 스캔하는 엔터프라이즈급 레지스트리입니다.

## Helm을 통한 Harbor 설치

```bash
helm repo add harbor https://helm.goharbor.io
helm repo update

kubectl create namespace harbor

helm install harbor harbor/harbor \
  --namespace harbor \
  --set expose.type=nodePort \
  --set expose.nodePort.ports.http.nodePort=30002 \
  --set externalURL=http://localhost:30002 \
  --set persistence.enabled=false \
  --set harborAdminPassword=Harbor12345
```

## 설치 확인

```bash
kubectl get pods -n harbor -w

NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')
echo "Harbor UI: http://${NODE_IP}:30002"
echo "Username: admin"
echo "Password: Harbor12345"
```

## Harbor 사용하기

### 이미지 Push

```bash
docker pull nginx:1.25
docker tag nginx:1.25 ${NODE_IP}:30002/library/nginx:1.25
docker push ${NODE_IP}:30002/library/nginx:1.25
```

## 리소스 정리

```bash
helm uninstall harbor -n harbor
kubectl delete namespace harbor
```

> **팁:** 에어갭(Air-gapped) 환경에서는 Harbor가 외부 레지스트리의 대안으로 필수적입니다.
