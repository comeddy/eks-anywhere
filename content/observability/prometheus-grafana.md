# Prometheus and Grafana

Prometheus와 Grafana를 설치하여 클러스터 모니터링 환경을 구성합니다.

## kube-prometheus-stack 설치

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

kubectl create namespace monitoring

helm install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --set prometheus.service.type=NodePort \
  --set prometheus.service.nodePort=30090 \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=30030 \
  --set grafana.adminPassword=workshop2024 \
  --set alertmanager.service.type=NodePort \
  --set alertmanager.service.nodePort=30093
```

## 접속 정보

```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[0].address}')

echo "Prometheus: http://${NODE_IP}:30090"
echo "Grafana:    http://${NODE_IP}:30030"
echo "  Username: admin"
echo "  Password: workshop2024"
echo "AlertManager: http://${NODE_IP}:30093"
```

## Grafana 대시보드

kube-prometheus-stack은 유용한 대시보드가 이미 포함되어 있습니다:

1. **Kubernetes / Compute Resources / Cluster** - 클러스터 전체 리소스 사용량
2. **Kubernetes / Compute Resources / Namespace (Pods)** - 네임스페이스별 Pod 리소스
3. **Kubernetes / Compute Resources / Node (Pods)** - 노드별 리소스 사용량
4. **Node Exporter / Nodes** - 노드 시스템 메트릭

## PromQL 쿼리 예제

```text
# 노드 CPU 사용률
100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)

# 노드 메모리 사용률
(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100

# Pod별 CPU 사용량
sum(rate(container_cpu_usage_seconds_total{container!=""}[5m])) by (pod)

# 네임스페이스별 Pod 수
count by (namespace) (kube_pod_info)
```

## 리소스 정리

```bash
helm uninstall kube-prometheus -n monitoring
kubectl delete namespace monitoring
```

> **팁:** 프로덕션 환경에서는 Prometheus의 장기 스토리지를 위해 **Thanos** 또는 **Mimir**를 추가로 구성하는 것을 권장합니다.
