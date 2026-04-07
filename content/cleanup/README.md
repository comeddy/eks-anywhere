# 리소스 정리

워크샵에서 생성한 모든 리소스를 정리합니다.

> **주의:** 이 단계에서는 워크샵에서 생성한 **모든 리소스가 삭제**됩니다. 필요한 설정이나 데이터가 있다면 미리 백업하세요.

## 1단계: 워크로드 클러스터 삭제

```bash
cd ~/eksa-workshop

eksctl anywhere delete cluster -f eksa-workload.yaml \
  --kubeconfig eksa-mgmt/eksa-mgmt-eks-a-cluster.kubeconfig
```

## 2단계: 관리 클러스터 삭제

```bash
eksctl anywhere delete cluster -f eksa-mgmt.yaml
```

## 3단계: 독립형 클러스터 삭제

독립형 클러스터를 사용한 경우:

```bash
eksctl anywhere delete cluster -f eksa-dev.yaml
```

## 4단계: Docker 리소스 정리

```bash
docker ps -a | grep eksa
docker network ls | grep eksa
docker system prune -f
```

## 5단계: 작업 파일 정리

```bash
rm -rf ~/eksa-workshop
```

## 6단계: AWS 리소스 정리

```bash
# IAM 사용자 정리 (생성한 경우)
aws iam delete-access-key --user-name eksa-workshop-user \
  --access-key-id <AccessKeyId>
aws iam detach-user-policy --user-name eksa-workshop-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSConnectorFullAccess
aws iam delete-user --user-name eksa-workshop-user
```

## 정리 확인

```bash
docker ps -a
docker network ls
ls ~/eksa-workshop 2>/dev/null && echo "디렉토리 존재" || echo "정리 완료"
```

모든 리소스가 정리되었습니다. 수고하셨습니다!
