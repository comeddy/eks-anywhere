# 클러스터 업그레이드

EKS Anywhere 클러스터의 Kubernetes 버전을 업그레이드합니다.

## 업그레이드 방식

EKS Anywhere는 **롤링 업그레이드(Rolling Upgrade)** 방식을 사용합니다. Control Plane 노드를 하나씩 교체한 후, Worker 노드를 순차적으로 교체합니다.

## 업그레이드 전 확인 사항

```bash
# 현재 Kubernetes 버전 확인
kubectl get nodes

# EKS Anywhere 버전 확인
eksctl anywhere version

# 클러스터 상태 확인
kubectl get clusters -A
kubectl get machines -A
```

## 업그레이드 실행

### 1. 클러스터 설정 파일 수정

Kubernetes 버전을 변경합니다:

```yaml
spec:
  kubernetesVersion: "1.28"    # "1.27"에서 "1.28"로 변경
```

> **경고:** 한 번에 **하나의 마이너 버전**만 업그레이드할 수 있습니다. (예: 1.27에서 1.28 가능, 1.27에서 1.29 불가)

### 2. 업그레이드 실행

**독립형 클러스터:**
```bash
eksctl anywhere upgrade cluster -f $CLUSTER_NAME.yaml
```

**워크로드 클러스터 (관리 클러스터를 통해):**
```bash
eksctl anywhere upgrade cluster -f $WORKLOAD_CLUSTER_NAME.yaml \
  --kubeconfig $MGMT_KUBECONFIG
```

### 3. 업그레이드 모니터링

```bash
# 노드 상태 실시간 확인
kubectl get nodes -w

# Machine 교체 과정 확인
kubectl get machines -A -w
```

### 4. 업그레이드 완료 확인

```bash
kubectl get nodes -o wide
kubectl get pods -A | grep -v Running
```

> **주의:** 업그레이드 중에는 클러스터 설정을 수정하거나 다른 라이프사이클 작업을 실행하지 마세요.
