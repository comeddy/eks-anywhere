# AWS 계정 설정

EKS Anywhere는 온프레미스에서 실행되지만, 일부 기능에서 AWS 계정이 필요합니다.

## AWS 계정이 필요한 이유

- **EKS Anywhere Curated Packages**: AWS에서 관리하는 패키지 사용 시 인증 필요
- **EKS Connector**: EKS 콘솔에서 클러스터를 통합 관리할 때 필요
- **지원 구독**: AWS Support를 통한 기술 지원

## IAM 사용자 설정

### 1. IAM 사용자 생성

```bash
aws iam create-user --user-name eksa-workshop-user
```

### 2. 필요한 정책 연결

```bash
aws iam attach-user-policy \
  --user-name eksa-workshop-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonEKSConnectorFullAccess
```

### 3. Access Key 생성

```bash
aws iam create-access-key --user-name eksa-workshop-user
```

출력된 `AccessKeyId`와 `SecretAccessKey`를 안전하게 보관합니다.

### 4. AWS CLI 프로파일 구성

```bash
aws configure --profile eksa-workshop
```

```
AWS Access Key ID [None]: <AccessKeyId 입력>
AWS Secret Access Key [None]: <SecretAccessKey 입력>
Default region name [None]: ap-northeast-2
Default output format [None]: json
```

### 5. 프로파일 확인

```bash
aws sts get-caller-identity --profile eksa-workshop
```

> **팁:** 워크샵 환경에서 AWS Event Engine 또는 Workshop Studio를 사용하는 경우, 제공된 자격증명을 사용하세요.
