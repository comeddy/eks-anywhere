# EKS Anywhere란?

**Amazon EKS Anywhere**는 온프레미스 인프라에서 Kubernetes 클러스터를 생성하고 운영할 수 있게 해주는 배포 옵션입니다.

## 핵심 특징

### 일관된 Kubernetes 경험
- AWS EKS와 **동일한 Kubernetes 배포판**(EKS Distro) 사용
- 동일한 도구(`kubectl`, `helm`)로 클라우드와 온프레미스 모두 관리
- AWS에서 검증한 보안 패치 및 업데이트 제공

### 완전한 라이프사이클 관리
- `eksctl anywhere` CLI를 통한 **클러스터 생성, 업그레이드, 삭제**
- Cluster API(CAPI) 기반의 선언적 클러스터 관리
- GitOps를 통한 자동화된 클러스터 설정 관리

### 다양한 인프라 지원
- **vSphere**: VMware 가상화 환경
- **Bare Metal**: Tinkerbell을 통한 베어메탈 프로비저닝
- **CloudStack**: Apache CloudStack 환경
- **Nutanix**: Nutanix AHV 환경
- **Snow**: AWS Snow 디바이스
- **Docker**: 개발 및 테스트 환경

### 엔터프라이즈 기능
- **Curated Packages**: AWS에서 관리하는 검증된 오픈소스 패키지
- **EKS Connector**: AWS 콘솔에서 통합 가시성 제공
- **AWS Support**: 엔터프라이즈 지원 구독 가능

## 왜 EKS Anywhere인가?

```
+--------------------------------------------------+
|              하이브리드 클라우드 전략                |
|                                                    |
|   +--------------+          +------------------+   |
|   |   AWS Cloud   |          |   On-Premises    |   |
|   |              |          |                  |   |
|   |  Amazon EKS  |<-------->|  EKS Anywhere    |   |
|   |              |  동일한   |                  |   |
|   |  EKS Distro  |  배포판   |  EKS Distro      |   |
|   |              |          |                  |   |
|   +--------------+          +------------------+   |
|                                                    |
|   통합 관리 - 일관된 보안 - 동일한 도구              |
+--------------------------------------------------+
```

## 사용 사례

1. **데이터 주권 규정 준수**: 데이터가 특정 지역을 벗어나지 못하는 규제 환경
2. **저지연 요구**: 엣지 환경에서의 실시간 처리
3. **기존 인프라 활용**: 이미 투자한 온프레미스 하드웨어 위에서 Kubernetes 운영
4. **하이브리드 전략**: 클라우드와 온프레미스를 일관되게 관리
