# 모니터링 및 로깅

EKS Anywhere 클러스터의 관찰 가능성(Observability)을 구성합니다.

## 관찰 가능성의 세 기둥

| 기둥 | 도구 | 설명 |
|------|------|------|
| **Metrics** | Prometheus, Grafana | 무엇이 발생 중인가 |
| **Logs** | Fluent Bit | 무엇이 발생했나 |
| **Traces** | ADOT Collector | 요청이 어디로 흘렀나 |

## 이 섹션에서 다루는 내용

| 주제 | 도구 | 목적 |
|------|------|------|
| 메트릭 모니터링 | Prometheus and Grafana | 클러스터 및 애플리케이션 메트릭 수집/시각화 |
| 로그 수집 | Fluent Bit | 컨테이너 로그 수집 및 전달 |

> **참고:** 프로덕션 환경에서는 ADOT(AWS Distro for OpenTelemetry) Collector를 사용하여 메트릭과 트레이스를 AWS CloudWatch, X-Ray 등으로 전송할 수도 있습니다.
