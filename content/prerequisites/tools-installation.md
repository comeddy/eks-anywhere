# 필수 도구 설치

워크샵에 필요한 도구들을 설치합니다.

## 1. Docker 설치

```bash
# Docker 설치 (Ubuntu)
sudo apt-get update
sudo apt-get install -y docker.io

# Docker 서비스 시작 및 자동 시작 설정
sudo systemctl start docker
sudo systemctl enable docker

# 현재 사용자를 docker 그룹에 추가
sudo usermod -aG docker $USER
newgrp docker

# 설치 확인
docker --version
docker info
```

> **경고:** `docker` 명령을 sudo 없이 사용하려면 **사용자를 docker 그룹에 추가**한 후 새 셸 세션을 시작해야 합니다.

## 2. kubectl 설치

```bash
# kubectl 다운로드
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# 설치
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# 확인
kubectl version --client
```

## 3. eksctl-anywhere 설치

```bash
# eksctl 설치
curl "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" \
  --silent --location \
  | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin/

# eksctl-anywhere 플러그인 설치
RELEASE_VERSION=$(curl https://anywhere-assets.eks.amazonaws.com/releases/eks-a/manifest.yaml \
  --silent --location \
  | yq ".spec.latestVersion")

EKS_ANYWHERE_TARBALL="eksctl-anywhere-${RELEASE_VERSION}-$(uname -s)-amd64.tar.gz"
curl "https://anywhere-assets.eks.amazonaws.com/releases/eks-a/downloads/artifacts/${RELEASE_VERSION}/${EKS_ANYWHERE_TARBALL}" \
  --silent --location \
  | tar xz ./eksctl-anywhere
sudo mv ./eksctl-anywhere /usr/local/bin/

# 확인
eksctl anywhere version
```

## 4. Helm 설치

```bash
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# 확인
helm version
```

## 5. yq 설치

```bash
sudo wget -qO /usr/local/bin/yq https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64
sudo chmod +x /usr/local/bin/yq

# 확인
yq --version
```

## 설치 확인 스크립트

모든 도구가 올바르게 설치되었는지 확인합니다:

```bash
#!/bin/bash
echo "=== EKS Anywhere Workshop 환경 점검 ==="
echo ""

tools=("docker" "kubectl" "eksctl" "eksctl-anywhere" "helm" "yq")

for tool in "${tools[@]}"; do
  if command -v $tool &> /dev/null; then
    echo "[OK] $tool: $(command -v $tool)"
  else
    echo "[FAIL] $tool: 설치되지 않음"
  fi
done

echo ""
echo "=== Docker 상태 ==="
docker info --format '{{.ServerVersion}}' 2>/dev/null && echo "Docker 실행 중" || echo "Docker 실행 안 됨"

echo ""
echo "=== 시스템 리소스 ==="
echo "CPU: $(nproc) cores"
echo "Memory: $(free -h | awk '/Mem:/{print $2}')"
echo "Disk: $(df -h / | awk 'NR==2{print $4}') available"
```

> **팁:** 위 스크립트를 `check-env.sh`로 저장하고 `bash check-env.sh`로 실행하면 한 번에 환경을 점검할 수 있습니다.
