# 아키텍처 이해

EKS Anywhere의 핵심 아키텍처 컴포넌트를 알아봅니다.

## 클러스터 구조

EKS Anywhere는 **관리 클러스터(Management Cluster)**와 **워크로드 클러스터(Workload Cluster)** 두 가지 유형으로 구성됩니다.

```
+--------------------------------------------------------------+
|                    Management Cluster                        |
|                                                              |
|  +-----------------+  +-----------------+  +--------------+  |
|  |   CAPI          |  |   EKS-A         |  |  Flux        |  |
|  |   Controllers   |  |   Controllers   |  |  (GitOps)    |  |
|  |                 |  |                 |  |              |  |
|  |  - Core         |  |  - Cluster      |  |  - Source    |  |
|  |  - Bootstrap    |  |  - Provider     |  |  - Kustomize |  |
|  |  - Control Plane|  |  - Packages     |  |  - Helm      |  |
|  +-----------------+  +-----------------+  +--------------+  |
|           |                     |                            |
|           v                     v                            |
|  +------------------------------------------------------+   |
|  |              Cluster Lifecycle Management             |   |
|  |  Create --> Upgrade --> Scale --> Delete              |   |
|  +------------------------------------------------------+   |
+---------------+----------------------+-------------------+---+
                |                      |
                v                      v
+------------------------+  +------------------------+
|   Workload Cluster A   |  |   Workload Cluster B   |
|                        |  |                        |
|  +------------------+  |  |  +------------------+  |
|  |  Control Plane   |  |  |  |  Control Plane   |  |
|  |  (kube-apiserver,|  |  |  |  (kube-apiserver,|  |
|  |   etcd, etc.)    |  |  |  |   etcd, etc.)    |  |
|  +------------------+  |  |  +------------------+  |
|  +------------------+  |  |  +------------------+  |
|  |  Worker Nodes    |  |  |  |  Worker Nodes    |  |
|  |  (App workloads) |  |  |  |  (App workloads) |  |
|  +------------------+  |  |  +------------------+  |
+------------------------+  +------------------------+
```

## 핵심 컴포넌트

### Cluster API (CAPI)
- Kubernetes 클러스터를 **선언적으로 관리**하기 위한 프로젝트
- 관리 클러스터가 워크로드 클러스터의 생명주기를 제어
- 프로바이더 인터페이스를 통해 다양한 인프라 지원

### EKS Distro (EKS-D)
- Amazon EKS에서 사용하는 것과 **동일한 Kubernetes 배포판**
- AWS에서 빌드, 테스트, 패치한 오픈소스 컴포넌트
- 주요 포함 컴포넌트:
  - Kubernetes (API server, controller manager, scheduler, kubelet)
  - CoreDNS
  - etcd
  - CNI plugins (Cilium)

### EKS Anywhere Controllers
- 클러스터 스펙을 기반으로 **원하는 상태를 유지**
- 프로바이더별 인프라 프로비저닝 수행
- 패키지 설치 및 관리

## 클러스터 생성 흐름

```
1. eksctl anywhere create cluster
        |
        v
2. 부트스트랩 클러스터 생성 (Kind)
        |
        v
3. CAPI 컴포넌트 설치
        |
        v
4. 대상 클러스터 프로비저닝
        |
        v
5. 워크로드 이관 (Pivot)
        |
        v
6. 부트스트랩 클러스터 삭제
        |
        v
7. 클러스터 준비 완료
```

> **참고:** 부트스트랩 클러스터는 임시 클러스터로, 대상 클러스터가 완전히 준비되면 자동으로 삭제됩니다. 이 과정을 **피봇(Pivot)**이라고 합니다.

## 네트워킹

| 컴포넌트 | 역할 |
|---------|------|
| **Cilium** | CNI 플러그인 - Pod 네트워킹 및 네트워크 정책 |
| **CoreDNS** | 클러스터 내부 DNS 서비스 |
| **kube-proxy** | 서비스 로드밸런싱 (iptables/IPVS) |
| **MetalLB** | 베어메탈 환경의 LoadBalancer 서비스 지원 |
