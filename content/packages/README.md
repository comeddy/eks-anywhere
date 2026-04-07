# EKS Anywhere Curated Packages

AWS에서 관리하는 검증된 오픈소스 패키지를 설치하고 활용합니다.

## Curated Packages란?

**Curated Packages**는 AWS가 빌드, 테스트, 서명한 오픈소스 소프트웨어 패키지입니다.

## 주요 패키지

| 패키지 | 설명 | 용도 |
|--------|------|------|
| **Harbor** | 컨테이너 레지스트리 | 이미지 저장 및 보안 스캔 |
| **MetalLB** | 로드밸런서 | 베어메탈 환경의 LoadBalancer 서비스 |
| **Emissary Ingress** | API 게이트웨이/Ingress | HTTP 라우팅 및 트래픽 관리 |
| **ADOT** | 텔레메트리 수집기 | 메트릭, 트레이스 수집 |
| **Cert Manager** | 인증서 관리 | TLS 인증서 자동 발급/갱신 |
| **Prometheus** | 모니터링 | 메트릭 수집 및 알림 |

## 패키지 컨트롤러 설정

```bash
export EKSA_AWS_ACCESS_KEY_ID=<access-key>
export EKSA_AWS_SECRET_ACCESS_KEY=<secret-key>
export EKSA_AWS_REGION=ap-northeast-2

# 사용 가능한 패키지 확인
eksctl anywhere list packages --kube-version 1.28
```

> **참고:** Curated Packages를 사용하려면 **EKS Anywhere Enterprise Subscription**이 필요할 수 있습니다. 일부 패키지는 구독 없이도 사용 가능합니다.
