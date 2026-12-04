# Actions 정리

> [Resource 별 권한 부여](Resource%20별%20권한%20부여.md)에 나온 IAM Action을 **Action 기준**으로 정리.  
> 같은 Action은 **한 행으로 병합**하고, 쓰는 주체(From → To)는 칸 안에 나열.  
> 형식: `Action` : 무엇을 하기 위해 : From → To

---

## S3

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `s3:GetObject` | S3에서 파일을 읽으려고 | • ECS Task Role → S3 (앱 다운로드)<br>• CloudFront → S3 (CDN 응답, OAC + Bucket Policy)<br>• CodePipeline → S3 (아티팩트 읽기)<br>• CodeBuild → S3 (소스·결과물 읽기)<br>• AWS Backup → S3 (백업 대상 읽기) |
| `s3:PutObject` | S3에 파일을 쓰려고 | • ECS Task Role → S3 (앱 업로드)<br>• CodePipeline → S3 (아티팩트 저장)<br>• CodeBuild → S3 (결과물 업로드)<br>• AWS Backup → S3 (복원 시 다시 쓰기) |
| `s3:DeleteObject` | S3 파일을 지우려고 | • ECS Task Role → S3 |
| `s3:ListBucket` | 버킷 안 파일 목록을 보려고 | • ECS Task Role → S3<br>• CodePipeline → S3<br>• CodeBuild → S3<br>• AWS Backup → S3 |
| `s3:GetBucketLocation` | 버킷이 있는 리전을 확인하려고 | • CodePipeline → S3 |
| `s3:AbortMultipartUpload` | 실패한 대용량 업로드를 정리하려고 | • CodePipeline → S3<br>• AWS Backup → S3 (복원) |
| `s3:ListMultipartUploadParts` | 나눠 올린 조각 목록을 확인하려고 | • AWS Backup → S3 (복원) |
| `s3:GetObjectVersion` | 버전 관리된 객체의 특정 버전을 읽으려고 | • AWS Backup → S3 (백업) |
| `s3:ListBucketVersions` | 객체의 모든 버전 목록을 보려고 | • AWS Backup → S3 (백업) |
| `s3:GetBucketVersioning` | 버전 관리가 켜져 있는지 확인하려고 | • AWS Backup → S3 (백업) |
| `s3:GetBucketNotification` | 버킷 이벤트 알림 설정을 확인하려고 | • AWS Backup → S3 (백업) |

---

## ECR

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `ecr:GetAuthorizationToken` | ECR 로그인 토큰을 받으려고 | • ECS Execution Role → ECR (pull)<br>• CodeBuild → ECR (push) |
| `ecr:BatchCheckLayerAvailability` | 이미지 레이어가 이미 있는지 확인하려고 | • ECS Execution Role → ECR (pull)<br>• CodeBuild → ECR (push) |
| `ecr:GetDownloadUrlForLayer` | 레이어 다운로드 URL을 받으려고 | • ECS Execution Role → ECR (이미지 pull)<br>• CodeBuild → ECR (base 이미지 pull) |
| `ecr:BatchGetImage` | 이미지 매니페스트를 가져오려고 | • ECS Execution Role → ECR (이미지 pull)<br>• CodeBuild → ECR (base 이미지 pull) |
| `ecr:InitiateLayerUpload` | 레이어 업로드를 시작하려고 | • CodeBuild → ECR (push) |
| `ecr:UploadLayerPart` | 레이어를 조각으로 나눠 올리려고 | • CodeBuild → ECR (push) |
| `ecr:CompleteLayerUpload` | 레이어 업로드를 마치려고 | • CodeBuild → ECR (push) |
| `ecr:PutImage` | 이미지 태그를 등록하려고 | • CodeBuild → ECR (push) |

---

## CloudWatch Logs

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `logs:CreateLogGroup` | 로그 그룹을 만들려고 | • ECS Execution Role → CloudWatch Logs<br>• CodeBuild → CloudWatch Logs<br>• EC2 / 앱 → CloudWatch Logs |
| `logs:CreateLogStream` | 태스크·빌드별 로그 스트림을 만들려고 | • ECS Execution Role → CloudWatch Logs<br>• CodeBuild → CloudWatch Logs<br>• EC2 / 앱 → CloudWatch Logs<br>• ECS → CloudWatch Logs (배포 후 앱 로그) |
| `logs:PutLogEvents` | 로그 한 줄씩 보내려고 | • ECS Execution Role → CloudWatch Logs (stdout/stderr)<br>• CodeBuild → CloudWatch Logs (빌드 출력)<br>• EC2 / 앱 → CloudWatch Logs (직접 전송)<br>• ECS Task Role → CloudWatch Logs (SDK 로그) |
| `logs:DescribeLogStreams` | 기존 스트림 목록을 확인하려고 | • ECS Execution Role → CloudWatch Logs<br>• EC2 / 앱 → CloudWatch Logs<br>• 사람 → CloudWatch Logs (로그 찾기) |
| `logs:DescribeLogGroups` | 로그 그룹 목록을 보려고 | • 사람 → CloudWatch Logs |
| `logs:GetLogEvents` | 로그 내용을 읽으려고 | • 사람 → CloudWatch Logs |
| `logs:FilterLogEvents` | 키워드로 로그를 검색하려고 | • 사람 → CloudWatch Logs |
| `logs:StartQuery` | Logs Insights 쿼리를 시작하려고 | • 사람 → CloudWatch Logs Insights |
| `logs:GetQueryResults` | 쿼리 결과를 받으려고 | • 사람 → CloudWatch Logs Insights |
| `logs:StopQuery` | 실행 중인 쿼리를 멈추려고 | • 사람 → CloudWatch Logs Insights |

---

## CloudWatch Metrics / Alarm / SNS

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `cloudwatch:PutMetricData` | 내가 정의한 수치(큐 길이 등)를 보내려고 | • EC2 / 앱 → CloudWatch Metrics |
| `cloudwatch:GetMetricData` | 지표를 조회해 그래프로 보려고 | • 사람 → CloudWatch Metrics |
| `cloudwatch:ListMetrics` | 사용 가능한 지표 목록을 보려고 | • 사람 → CloudWatch Metrics |
| `cloudwatch:DescribeAlarms` | 알람 상태를 보려고 | • 사람 → CloudWatch Alarm |
| `sns:Publish` | 임계값을 넘으면 알림 메시지를 보내려고 | • CloudWatch Alarm → SNS Topic |

> ALB·ECS·CloudWatch 기본 지표는 서비스가 자동으로 보내므로 별도 Action이 필요 없는 경우가 많음.

---

## Secrets Manager / SSM / KMS

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `secretsmanager:GetSecretValue` | DB 비밀번호 같은 시크릿을 태스크 시작 시 주입하려고 | • ECS Execution Role → Secrets Manager |
| `ssm:GetParameter` | 설정값 하나를 Parameter Store에서 읽으려고 | • ECS Execution Role → SSM |
| `ssm:GetParameters` | 설정값 여러 개를 한 번에 읽으려고 | • ECS Execution Role → SSM |
| `kms:Decrypt` | 암호화된 시크릿·파라미터를 풀려고 | • ECS Execution Role → KMS |

---

## ECS / CodePipeline / CodeBuild / IAM

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `ecs:RegisterTaskDefinition` | 새 Task Definition(새 버전)을 등록하려고 | • CodePipeline → ECS |
| `ecs:UpdateService` | 서비스가 새 Task Definition을 쓰도록 배포하려고 | • CodePipeline → ECS |
| `ecs:DescribeServices` | 서비스 배포 상태를 확인하려고 | • CodePipeline → ECS |
| `ecs:DescribeTaskDefinition` | 현재 Task Definition 내용을 읽으려고 | • CodePipeline → ECS |
| `ecs:DescribeTasks` | 태스크 상태를 확인하려고 | • CodePipeline → ECS |
| `ecs:ListTasks` | 서비스의 태스크 목록을 보려고 | • CodePipeline → ECS |
| `codebuild:StartBuild` | 빌드를 시작하려고 | • CodePipeline → CodeBuild |
| `codebuild:BatchGetBuilds` | 빌드 상태를 확인하려고 | • CodePipeline → CodeBuild |
| `codebuild:StopBuild` | 빌드를 중지하려고 | • CodePipeline → CodeBuild |
| `iam:PassRole` | ECS 태스크에 Role을 붙이도록 넘기려고 (없으면 배포 실패) | • CodePipeline → IAM (ECS에 전달) |

---

## ELB (ALB Target Group)

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `elasticloadbalancing:RegisterTargets` | 새로 뜬 태스크를 Target Group에 등록하려고 | • ECS Service → ALB Target Group |
| `elasticloadbalancing:DeregisterTargets` | 내려가는 태스크를 Target Group에서 빼려고 | • ECS Service → ALB Target Group |
| `elasticloadbalancing:DescribeTargetHealth` | 타겟 헬스체크 상태를 보려고 | • ECS Service → ALB Target Group |
| `elasticloadbalancing:SetWebACL` | ALB에 WAF Web ACL을 붙이려고 | • 관리자 → ALB |

---

## WAF / CloudFront

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `wafv2:AssociateWebACL` | Web ACL을 붙여 요청을 검사하려고 | • 관리자 → WAF → CloudFront<br>• 관리자 → WAF → ALB |
| `wafv2:GetWebACL` | Web ACL 설정을 조회하려고 | • 관리자 → WAF |
| `cloudfront:UpdateDistribution` | CloudFront 배포에 WAF 연결을 바꾸려고 | • 관리자 → CloudFront |

> CloudFront용 WAF는 **us-east-1**에 만들어야 함.

---

## EC2 / EBS 스냅샷 (AWS Backup이 사용)

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `ec2:CreateSnapshot` | EBS 볼륨 스냅샷을 만들려고 | • AWS Backup → EBS |
| `ec2:DescribeVolumes` | 볼륨 정보를 보려고 | • AWS Backup → EBS |
| `ec2:DescribeSnapshots` | 스냅샷 목록을 보려고 | • AWS Backup → EBS |
| `ec2:CreateTags` | 스냅샷에 태그를 붙이려고 | • AWS Backup → EBS |

---

## AWS Backup

| Action | 무엇을 하기 위해 | From → To |
|---|---|---|
| `backup:StartBackupJob` | 백업 작업을 시작하려고 | • AWS Backup (Backup Role) |
| `backup:StopBackupJob` | 백업 작업을 중지하려고 | • AWS Backup (Backup Role) |
| `backup:DescribeBackupJob` | 백업 작업 상태를 확인하려고 | • AWS Backup (Backup Role) |

---

## IAM으로 설정하지 않는 것

아래는 Action이 아니라 **네트워크 통로**나 **리소스 정책**으로 여는 것이다. 목록에서 빠져 있다.

| From → To | 무엇을 하기 위해 | 설정 위치 |
|---|---|---|
| ALB → ECS/EC2 | 로드밸런서 요청을 서버로 전달하려고 | 대상 Security Group |
| CloudFront → ALB | 동적 요청을 ALB로 넘기려고 | ALB Security Group |
| Private → ECR / Logs / S3 | 인터넷 없이 AWS 서비스에 접근하려고 | VPC Endpoint + SG 443 |
| CloudFront → S3 (접근 허용) | 버킷을 공개하지 않고 CloudFront만 읽게 하려고 | Bucket Policy (Principal: CloudFront) |
| Route53 → CloudFront / ALB | 도메인을 연결하려고 | Alias 레코드 |
