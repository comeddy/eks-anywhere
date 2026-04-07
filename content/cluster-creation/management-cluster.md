# 관리 클러스터 생성

프로덕션 패턴인 관리/워크로드 분리 구성을 위한 관리 클러스터를 생성합니다.

## 관리 클러스터란?

관리 클러스터는 **워크로드 클러스터의 라이프사이클을 관리**하는 전용 클러스터입니다.

## 설정 파일 생성

```bash
cd ~/eksa-workshop

# 관리 클러스터 설정 파일 생성
MGMT_CLUSTER_NAME=eksa-mgmt
eksctl anywhere generate clusterconfig $MGMT_CLUSTER_NAME \
  --provider docker > $MGMT_CLUSTER_NAME.yaml
```

## 클러스터 생성

```bash
eksctl anywhere create cluster -f $MGMT_CLUSTER_NAME.yaml
```

## 관리 클러스터 확인

```bash
# kubeconfig 설정
export KUBECONFIG=${PWD}/${MGMT_CLUSTER_NAME}/${MGMT_CLUSTER_NAME}-eks-a-cluster.kubeconfig

# 노드 확인
kubectl get nodes

# CAPI 리소스 확인
kubectl get clusters -A
kubectl get machines -A
kubectl get machinedeployments -A

# EKS Anywhere 컨트롤러 확인
kubectl get pods -n eksa-system
kubectl get pods -n capi-system
kubectl get pods -n capt-system
```

예상 출력 (CAPI 관련 Pod):

```
NAMESPACE      NAME                                            READY   STATUS
capi-system    capi-controller-manager-xxxxx                   1/1     Running
capt-system    capt-controller-manager-xxxxx                   1/1     Running
eksa-system    eksa-controller-manager-xxxxx                   1/1     Running
```

> **팁:** 관리 클러스터의 `KUBECONFIG` 경로를 환경 변수로 설정해 두면, 이후 워크로드 클러스터 관리 시 편리합니다.

## 다음 단계

관리 클러스터가 준비되었으면, 다음 섹션에서 워크로드 클러스터를 생성합니다.
