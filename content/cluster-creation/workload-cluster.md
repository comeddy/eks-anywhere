# 워크로드 클러스터 생성

관리 클러스터를 통해 워크로드 클러스터를 생성합니다.

## 워크로드 클러스터 설정

```bash
cd ~/eksa-workshop

# 워크로드 클러스터 설정 파일 생성
WORKLOAD_CLUSTER_NAME=eksa-workload
eksctl anywhere generate clusterconfig $WORKLOAD_CLUSTER_NAME \
  --provider docker > $WORKLOAD_CLUSTER_NAME.yaml
```

## 설정 파일 수정

워크로드 클러스터는 **관리 클러스터를 참조**해야 합니다:

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: Cluster
metadata:
  name: eksa-workload
  namespace: default
spec:
  kubernetesVersion: "1.28"
  controlPlaneConfiguration:
    count: 1
    endpoint:
      host: ""
  workerNodeGroupConfigurations:
    - count: 2
      name: md-0
  datacenterRef:
    kind: DockerDatacenterConfig
    name: eksa-workload
  clusterNetwork:
    cniConfig:
      cilium: {}
    pods:
      cidrBlocks:
        - "192.168.0.0/16"
    services:
      cidrBlocks:
        - "10.96.0.0/12"
  # 관리 클러스터 참조 (핵심!)
  managementCluster:
    name: eksa-mgmt
```

> **경고:** `managementCluster.name`이 관리 클러스터의 이름과 **정확히 일치**해야 합니다.

## 워크로드 클러스터 생성

관리 클러스터의 kubeconfig를 사용하여 생성합니다:

```bash
# 관리 클러스터 kubeconfig 설정
export MGMT_KUBECONFIG=${PWD}/eksa-mgmt/eksa-mgmt-eks-a-cluster.kubeconfig

# 워크로드 클러스터 생성
eksctl anywhere create cluster -f $WORKLOAD_CLUSTER_NAME.yaml \
  --kubeconfig $MGMT_KUBECONFIG
```

## 워크로드 클러스터 확인

```bash
# 워크로드 클러스터 kubeconfig 가져오기
eksctl anywhere get kubeconfig $WORKLOAD_CLUSTER_NAME \
  --kubeconfig $MGMT_KUBECONFIG > eksa-workload-kubeconfig

# 워크로드 클러스터에 접근
export KUBECONFIG=${PWD}/eksa-workload-kubeconfig

# 노드 확인
kubectl get nodes -o wide
```

> **팁:** `kubectx`와 `kubens` 도구를 사용하면 여러 클러스터와 네임스페이스 간 전환이 훨씬 편리합니다.

## 컨텍스트 관리 팁

```bash
# kubeconfig 병합
KUBECONFIG=eksa-mgmt-kubeconfig:eksa-workload-kubeconfig kubectl config view --merge --flatten > merged-kubeconfig

# 컨텍스트 목록 확인
kubectl config get-contexts

# 컨텍스트 전환
kubectl config use-context <context-name>
```
