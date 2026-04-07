# Docker 프로바이더 (개발용)

Docker 프로바이더를 사용하여 가장 빠르게 EKS Anywhere를 체험합니다.

## 클러스터 설정 파일 생성

```bash
# 작업 디렉토리 생성
mkdir -p ~/eksa-workshop && cd ~/eksa-workshop

# 클러스터 설정 파일 생성
CLUSTER_NAME=eksa-dev
eksctl anywhere generate clusterconfig $CLUSTER_NAME \
  --provider docker > $CLUSTER_NAME.yaml
```

생성된 설정 파일을 확인합니다:

```bash
cat $CLUSTER_NAME.yaml
```

## 클러스터 생성

```bash
# 독립형 클러스터 생성
eksctl anywhere create cluster -f $CLUSTER_NAME.yaml
```

> **경고:** 클러스터 생성에는 약 **10-15분**이 소요됩니다. 부트스트랩 클러스터 생성, CAPI 설치, 대상 클러스터 프로비저닝, 피봇 순으로 진행됩니다.

### 생성 과정 상세

```
Creating new bootstrap cluster
Provider specific pre-capi-install-setup on bootstrap cluster
Installing cluster-api providers on bootstrap cluster
Provider specific post-setup
Creating new workload cluster
Installing networking on workload cluster
Installing cluster-api providers on workload cluster
Moving cluster management from bootstrap to workload cluster
Installing EKS-A custom components on workload cluster
Creating EKS-A CRDs on workload cluster
Installing GitOps components on workload cluster
Deleting bootstrap cluster
```

## kubeconfig 설정

클러스터가 생성되면 자동으로 kubeconfig 파일이 생성됩니다:

```bash
# kubeconfig 설정
export KUBECONFIG=${PWD}/${CLUSTER_NAME}/${CLUSTER_NAME}-eks-a-cluster.kubeconfig

# 클러스터 확인
kubectl get nodes
```

예상 출력:

```
NAME                                STATUS   ROLES           AGE   VERSION
eksa-dev-md-0-xxxxx-xxxxx          Ready    <none>          5m    v1.28.x-eks-xxxxx
eksa-dev-xxxxx                     Ready    control-plane   7m    v1.28.x-eks-xxxxx
```

## 클러스터 상태 확인

```bash
# 노드 상태
kubectl get nodes -o wide

# 시스템 Pod 상태
kubectl get pods -A

# EKS Anywhere 관련 리소스
kubectl get clusters -A
kubectl get machinedeployments -A

# 클러스터 정보
kubectl cluster-info
```

## 클러스터 삭제

실습이 끝난 후 클러스터를 삭제합니다:

```bash
eksctl anywhere delete cluster -f $CLUSTER_NAME.yaml
```

> **팁:** `eksctl anywhere delete cluster`는 클러스터와 관련된 모든 리소스를 정리합니다. Docker 컨테이너, 네트워크 등이 모두 삭제됩니다.
