# GitOps를 통한 관리

Flux를 사용한 GitOps 기반 클러스터 관리를 실습합니다.

## GitOps란?

GitOps는 **Git 리포지토리를 단일 진실 소스(Single Source of Truth)**로 사용하여 인프라와 애플리케이션을 관리하는 방식입니다.

## EKS Anywhere에서의 GitOps

EKS Anywhere는 **Flux**를 네이티브로 지원합니다.

### 클러스터 설정에 GitOps 활성화

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: Cluster
metadata:
  name: eksa-dev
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
    owner: <github-user-or-org>
    repository: eksa-gitops
    personal: true
    fluxSystemNamespace: flux-system
    clusterConfigPath: clusters/eksa-dev
```

### GitHub 토큰 설정

```bash
export EKSA_GITHUB_TOKEN=<your-github-personal-access-token>
```

## Flux 수동 설치 (기존 클러스터)

```bash
# Flux CLI 설치
curl -s https://fluxcd.io/install.sh | sudo bash

# Flux 부트스트랩
flux bootstrap github \
  --owner=<github-user> \
  --repository=eksa-gitops \
  --path=clusters/eksa-dev \
  --personal
```

## GitOps를 통한 애플리케이션 배포

### 1. Git 리포지토리에 매니페스트 추가

```yaml
# clusters/eksa-dev/apps/nginx-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-gitops
  namespace: default
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx-gitops
  template:
    metadata:
      labels:
        app: nginx-gitops
    spec:
      containers:
      - name: nginx
        image: nginx:1.25
        ports:
        - containerPort: 80
```

### 2. Git에 커밋 및 푸시

```bash
git add -A
git commit -m "Add nginx gitops deployment"
git push
```

### 3. 동기화 확인

```bash
flux get kustomizations
kubectl get deployment nginx-gitops
```

> **팁:** GitOps의 가장 큰 장점은 **감사 추적(Audit Trail)**입니다. 모든 변경이 Git 히스토리에 기록되어 누가, 언제, 무엇을 변경했는지 추적할 수 있습니다.
