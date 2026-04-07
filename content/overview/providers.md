# 지원 프로바이더

EKS Anywhere는 다양한 인프라 프로바이더를 지원합니다.

## 프로바이더 목록

### Docker (개발/테스트용)
- **용도**: 로컬 개발 및 테스트 환경
- **특징**: 추가 인프라 없이 빠른 클러스터 생성
- **제한**: 프로덕션 사용 불가, 단일 노드 구성

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: DockerDatacenterConfig
metadata:
  name: my-cluster
```

### vSphere
- **용도**: VMware 가상화 환경
- **요구사항**: vCenter 7.0+, ESXi 7.0+
- **특징**: VM 기반 자동 프로비저닝, DHCP/Static IP 지원

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: VSphereDatacenterConfig
metadata:
  name: my-cluster
spec:
  datacenter: "SDDC-Datacenter"
  server: "vcenter.example.com"
  network: "/SDDC-Datacenter/network/VM Network"
```

### Bare Metal (Tinkerbell)
- **용도**: 물리 서버 직접 프로비저닝
- **요구사항**: PXE 부트 가능한 하드웨어, BMC (IPMI/Redfish)
- **특징**: 하드웨어 직접 제어, 최대 성능

```yaml
apiVersion: anywhere.eks.amazonaws.com/v1alpha1
kind: TinkerbellDatacenterConfig
metadata:
  name: my-cluster
spec:
  tinkerbellIP: "192.168.1.10"
```

### CloudStack
- **용도**: Apache CloudStack 관리 환경
- **요구사항**: CloudStack 4.14+
- **특징**: CloudStack API 기반 VM 관리

### Nutanix
- **용도**: Nutanix AHV 하이퍼바이저 환경
- **요구사항**: Nutanix AOS 6.1+, Prism Central
- **특징**: Nutanix API 기반 VM 프로비저닝

### Snow
- **용도**: AWS Snow Family 디바이스
- **요구사항**: AWS Snowball Edge
- **특징**: 엣지 환경, 제한된 네트워크 환경

## 프로바이더 비교

| 프로바이더 | 환경 | HA 지원 | GPU 지원 | 프로덕션 |
|-----------|------|---------|---------|---------|
| Docker | 로컬 | X | X | X |
| vSphere | 가상화 | O | O | O |
| Bare Metal | 물리 | O | O | O |
| CloudStack | 가상화 | O | X | O |
| Nutanix | 가상화 | O | O | O |
| Snow | 엣지 | O | X | O |

> **참고:** 이 워크샵에서는 **Docker 프로바이더**를 사용합니다. Docker 프로바이더는 추가 인프라 없이 빠르게 EKS Anywhere를 체험할 수 있는 가장 간단한 방법입니다.
