# 애플리케이션 배포하기

EKS Anywhere 클러스터에 애플리케이션을 배포하는 방법을 실습합니다.

## 개요

이 섹션에서는 다음을 실습합니다:

1. **샘플 애플리케이션** 배포 및 서비스 노출
2. **Helm 차트**를 사용한 패키지 형태의 앱 배포
3. **Ingress** 설정을 통한 HTTP 라우팅

## 사전 확인

워크로드 클러스터가 정상 동작하는지 확인합니다:

```bash
# 워크로드 클러스터의 kubeconfig 사용
export KUBECONFIG=${PWD}/eksa-workload-kubeconfig

# 노드 상태 확인
kubectl get nodes

# 시스템 Pod 상태 확인
kubectl get pods -A
```

모든 노드가 `Ready` 상태이고, 시스템 Pod들이 `Running` 상태인지 확인합니다.

> **참고:** 독립형(standalone) 클러스터를 사용하는 경우, 해당 클러스터의 kubeconfig를 사용하세요.
