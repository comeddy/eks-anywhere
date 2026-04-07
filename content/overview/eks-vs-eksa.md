# EKS vs EKS Anywhere

Amazon EKS와 EKS Anywhere의 차이점을 비교합니다.

## 비교표

| 항목 | Amazon EKS | EKS Anywhere |
|------|-----------|--------------|
| **실행 위치** | AWS 클라우드 | 온프레미스 / 엣지 |
| **Control Plane 관리** | AWS 관리형 | 사용자 관리 |
| **인프라** | EC2, Fargate | vSphere, Bare Metal 등 |
| **Kubernetes 배포판** | EKS Distro | EKS Distro (동일) |
| **클러스터 생성** | `eksctl`, Console, API | `eksctl anywhere` |
| **업그레이드** | AWS 관리 (In-place) | Rolling upgrade (사용자 실행) |
| **네트워킹** | VPC CNI | Cilium |
| **로드밸런서** | AWS ELB/ALB | MetalLB 또는 외부 LB |
| **스토리지** | EBS, EFS, FSx | 온프레미스 스토리지 |
| **비용** | Control Plane 시간당 과금 | 라이선스 무료 (지원 구독 별도) |
| **SLA** | 99.95% | 사용자 책임 |

## 공통점

- 동일한 EKS Distro 기반
- kubectl, helm 등 동일 도구 사용
- 동일한 Kubernetes API
- AWS 보안 패치 및 CVE 대응
- Amazon ECR 컨테이너 이미지 사용 가능
- IAM Authenticator 지원

## 언제 어떤 것을 선택할까?

### Amazon EKS를 선택하는 경우
- 클라우드 네이티브 워크로드
- Control Plane 관리 부담을 줄이고 싶을 때
- AWS 서비스와의 깊은 통합이 필요할 때
- 빠른 시작과 운영 간소화가 우선일 때

### EKS Anywhere를 선택하는 경우
- 데이터 주권 또는 규정 준수 요구
- 기존 온프레미스 인프라를 활용해야 할 때
- 엣지 환경에서 저지연 처리가 필요할 때
- 클라우드 비용 최적화가 필요한 대규모 워크로드
- 네트워크 연결이 제한적인 환경

> **팁:** EKS와 EKS Anywhere를 **함께 사용**하는 하이브리드 전략도 가능합니다. EKS Connector를 통해 AWS 콘솔에서 모든 클러스터를 통합 관리할 수 있습니다.
