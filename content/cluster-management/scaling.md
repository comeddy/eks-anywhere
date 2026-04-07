# 스케일링

클러스터의 노드 수를 조정하여 용량을 관리합니다.

## Worker 노드 스케일링

클러스터 설정 파일에서 Worker 노드 수를 변경합니다:

```yaml
spec:
  workerNodeGroupConfigurations:
    - count: 4              # 2에서 4로 변경
      name: md-0
```

변경 적용:

```bash
eksctl anywhere upgrade cluster -f $CLUSTER_NAME.yaml
```

### 스케일링 모니터링

```bash
kubectl get nodes -w
kubectl get machinedeployments -A
```

## 다중 Worker 노드 그룹

서로 다른 용도의 Worker 그룹을 구성할 수 있습니다:

```yaml
spec:
  workerNodeGroupConfigurations:
    - count: 2
      name: md-general
      labels:
        node-type: general

    - count: 2
      name: md-compute
      labels:
        node-type: compute
```

## Control Plane 스케일링

> **경고:** Control Plane 스케일링은 **홀수**(1, 3, 5)로만 가능합니다. etcd 클러스터의 쿼럼을 유지하기 위함입니다.

```yaml
spec:
  controlPlaneConfiguration:
    count: 3              # 1에서 3으로 변경 (HA 구성)
```

## 오토스케일링

```yaml
spec:
  workerNodeGroupConfigurations:
    - count: 2
      name: md-0
      autoscalingConfiguration:
        minCount: 1
        maxCount: 5
```

> **참고:** 오토스케일링은 프로바이더에 따라 지원 여부가 다릅니다. Docker 프로바이더에서는 제한적입니다.
