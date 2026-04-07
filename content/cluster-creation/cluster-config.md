# 클러스터 설정 파일 이해

EKS Anywhere 클러스터 설정 파일의 각 구성 요소를 상세히 알아봅니다.

## 전체 구조

클러스터 설정 파일은 여러 Kubernetes 리소스로 구성됩니다:

```yaml
# 1. Cluster 리소스 - 클러스터 핵심 설정
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: Cluster
metadata:
  name: eksa-dev
spec:
  # 클러스터 설정 상세
  ...
---
# 2. DatacenterConfig - 프로바이더별 인프라 설정
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: DockerDatacenterConfig
metadata:
  name: eksa-dev
---
# 3. MachineConfig (프로바이더에 따라 다름)
```

## Cluster 리소스 상세

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: Cluster
metadata:
  name: eksa-dev
  namespace: default
spec:
  # Kubernetes 버전
  kubernetesVersion: "1.28"

  # Control Plane 설정
  controlPlaneConfiguration:
    count: 1                    # Control Plane 노드 수 (프로덕션: 3 또는 5)
    endpoint:
      host: ""                  # API Server 엔드포인트

  # Worker Node 설정
  workerNodeGroupConfigurations:
    - count: 1                  # Worker 노드 수
      name: md-0

  # 데이터센터 설정 참조
  datacenterRef:
    kind: DockerDatacenterConfig
    name: eksa-dev

  # 클러스터 네트워크 설정
  clusterNetwork:
    cniConfig:
      cilium: {}               # CNI로 Cilium 사용
    pods:
      cidrBlocks:
        - "192.168.0.0/16"     # Pod CIDR
    services:
      cidrBlocks:
        - "10.96.0.0/12"       # Service CIDR
```

## 주요 설정 항목

### Kubernetes 버전
```yaml
spec:
  kubernetesVersion: "1.28"
```
지원되는 버전은 EKS Anywhere 릴리스에 따라 다릅니다. 일반적으로 최근 4개 마이너 버전을 지원합니다.

### Control Plane 고가용성

```yaml
# 개발 환경
controlPlaneConfiguration:
  count: 1

# 프로덕션 환경 (HA)
controlPlaneConfiguration:
  count: 3    # 또는 5
```

> **경고:** 프로덕션 환경에서는 Control Plane 노드를 **홀수**(3 또는 5)로 설정하여 etcd 쿼럼을 보장해야 합니다.

### 네트워크 설정

| 항목 | 기본값 | 설명 |
|------|--------|------|
| Pod CIDR | `192.168.0.0/16` | Pod에 할당되는 IP 범위 |
| Service CIDR | `10.96.0.0/12` | Service에 할당되는 IP 범위 |
| CNI | Cilium | 네트워크 플러그인 |

### GitOps 설정 (선택)

```yaml
spec:
  gitOpsRef:
    kind: FluxConfig
    name: eksa-dev
---
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: FluxConfig
metadata:
  name: eksa-dev
spec:
  github:
    owner: my-org
    repository: my-eksa-gitops
    personal: true
```

## 설정 검증

```bash
# 설정 파일 문법 확인
eksctl anywhere generate clusterconfig my-cluster --provider docker | diff - my-cluster.yaml

# YAML 유효성 검사
yq eval '.' my-cluster.yaml > /dev/null && echo "Valid YAML"
```
