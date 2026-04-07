# 개발 환경 구성

워크샵에서 사용할 개발 환경을 구성합니다.

## 옵션 1: AWS Cloud9 (권장)

AWS Cloud9은 브라우저 기반 IDE로 별도의 로컬 설정 없이 워크샵을 진행할 수 있습니다.

### Cloud9 인스턴스 생성

1. AWS Console에서 **Cloud9** 서비스로 이동
2. **Create environment** 클릭
3. 다음과 같이 설정:

| 설정 항목 | 값 |
|----------|-----|
| Name | `eksa-workshop` |
| Instance type | `m5.xlarge` |
| Platform | Ubuntu Server 22.04 LTS |
| Timeout | 4 hours |

### EBS 볼륨 확장

Cloud9 기본 볼륨(10GB)은 부족하므로 확장이 필요합니다.

```bash
# 현재 볼륨 확인
df -h

# EBS 볼륨 ID 확인
INSTANCE_ID=$(ec2-metadata -i | awk '{print $2}')
VOLUME_ID=$(aws ec2 describe-volumes \
  --filters Name=attachment.instance-id,Values=$INSTANCE_ID \
  --query 'Volumes[0].VolumeId' --output text)

# 50GB로 확장
aws ec2 modify-volume --volume-id $VOLUME_ID --size 50

# 파일시스템 확장
sudo growpart /dev/nvme0n1 1
sudo resize2fs /dev/nvme0n1p1

# 확인
df -h
```

## 옵션 2: 로컬 머신

로컬 환경을 사용하는 경우 다음을 확인하세요:

```bash
# 시스템 리소스 확인
echo "CPU cores: $(nproc)"
echo "Memory: $(free -h | awk '/Mem:/{print $2}')"
echo "Disk: $(df -h / | awk 'NR==2{print $4}') available"
```

> **참고:** 최소 **4 vCPU, 16GB RAM, 30GB 디스크**가 필요합니다. Docker 프로바이더로 관리 클러스터 + 워크로드 클러스터를 함께 실행하려면 더 많은 리소스가 권장됩니다.
