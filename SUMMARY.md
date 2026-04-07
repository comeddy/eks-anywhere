# Summary

## 시작하기

* [워크샵 소개](README.md)
* [사전 준비 사항](content/prerequisites/README.md)
  * [AWS 계정 설정](content/prerequisites/aws-account.md)
  * [개발 환경 구성](content/prerequisites/dev-environment.md)
  * [필수 도구 설치](content/prerequisites/tools-installation.md)

## EKS Anywhere 개요

* [EKS Anywhere란?](content/overview/README.md)
  * [아키텍처 이해](content/overview/architecture.md)
  * [EKS vs EKS Anywhere](content/overview/eks-vs-eksa.md)
  * [지원 프로바이더](content/overview/providers.md)

## 클러스터 생성

* [클러스터 생성하기](content/cluster-creation/README.md)
  * [Docker 프로바이더 (개발용)](content/cluster-creation/docker-provider.md)
  * [클러스터 설정 파일 이해](content/cluster-creation/cluster-config.md)
  * [관리 클러스터 생성](content/cluster-creation/management-cluster.md)
  * [워크로드 클러스터 생성](content/cluster-creation/workload-cluster.md)

## 애플리케이션 배포

* [애플리케이션 배포하기](content/app-deployment/README.md)
  * [샘플 애플리케이션 배포](content/app-deployment/sample-app.md)
  * [Helm 차트 활용](content/app-deployment/helm-charts.md)
  * [Ingress 설정](content/app-deployment/ingress.md)

## 클러스터 관리

* [클러스터 운영 관리](content/cluster-management/README.md)
  * [클러스터 업그레이드](content/cluster-management/cluster-upgrade.md)
  * [스케일링](content/cluster-management/scaling.md)
  * [GitOps를 통한 관리](content/cluster-management/gitops.md)

## Curated Packages

* [EKS Anywhere Curated Packages](content/packages/README.md)
  * [Harbor 레지스트리](content/packages/harbor.md)
  * [MetalLB 로드밸런서](content/packages/metallb.md)
  * [Emissary Ingress](content/packages/emissary.md)

## 관찰 가능성

* [모니터링 및 로깅](content/observability/README.md)
  * [Prometheus & Grafana](content/observability/prometheus-grafana.md)
  * [Fluent Bit 로깅](content/observability/fluent-bit.md)

## 정리

* [리소스 정리](content/cleanup/README.md)
* [다음 단계](content/cleanup/next-steps.md)
