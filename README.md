# Simple AWS Landing Zone

![AWS](https://img.shields.io/badge/AWS-CLOUD-F3702A?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/TERRAFORM-%E2%89%A51.8-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![VPC](https://img.shields.io/badge/VPC-Networking-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![S3](https://img.shields.io/badge/S3-Audit%20Bucket-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![CloudTrail](https://img.shields.io/badge/CloudTrail-Logging-8C4FFF?style=for-the-badge&logo=amazonaws&logoColor=white)
![AWS Config](https://img.shields.io/badge/AWS%20Config-Compliance-FF4F8B?style=for-the-badge&logo=amazonaws&logoColor=white)
![GuardDuty](https://img.shields.io/badge/GuardDuty-Threat%20Detection-D13212?style=for-the-badge&logo=amazonaws&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-Flow%20Logs-FF4F8B?style=for-the-badge&logo=amazoncloudwatch&logoColor=white)
![IAM](https://img.shields.io/badge/IAM-Access%20Control-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white)

One `main.tf`. A hardened, audit-ready AWS account: multi-AZ VPC, encrypted audit trail, threat detection, and compliance recording — no modules, no bootstrap, no remote state required.

## Contents

1. [Architecture](#1-architecture)
2. [Skills Demonstrated](#2-skills-demonstrated)
3. [Tech Stack](#3-tech-stack)
4. [Screenshots](#4-screenshots)
5. [Getting Started](#5-getting-started)
6. [Troubleshooting](#6-troubleshooting)
7. [Author](#7-author)

## 1. Architecture

- **Networking** — VPC across 3 AZs, 3 public + 3 private subnets, 1 NAT Gateway per AZ, isolated public/private route tables
- **Cost Control** — S3 and DynamoDB gateway endpoints keep in-VPC traffic off NAT entirely
- **Observability** — VPC Flow Logs streamed to CloudWatch via a dedicated IAM role
- **Audit & Compliance** — encrypted, versioned, lifecycle-managed S3 audit bucket; multi-region CloudTrail with log validation; AWS Config recorder + delivery channel
- **Security** — GuardDuty enabled, account-wide IAM password policy, default security group locked down

## 2. Skills Demonstrated

- Terraform/HCL: data sources, `for` expressions, `cidrsubnet` math, IAM policy documents
- AWS network design: multi-AZ VPC, public/private isolation, HA NAT, gateway endpoints
- Security engineering: CloudTrail, AWS Config, GuardDuty, S3 bucket policies scoped to exact service principals
- Real debugging, not just the happy path — see [Troubleshooting](#6-troubleshooting)

## 3. Tech Stack

| Category | Tools / Services |
|----------|-------------------|
| IaC | Terraform \>= 1.8, AWS Provider ~> 6.0 |
| Networking | VPC, Subnets, NAT Gateway, Internet Gateway, Route Tables, VPC Endpoints |
| Security & Compliance | CloudTrail, AWS Config, GuardDuty, IAM, S3 (SSE, versioning, lifecycle) |
| Observability | VPC Flow Logs, CloudWatch Logs |

## 4. Screenshots

### 4.1 Deployment

| Init & Validate | Plan |
|---|---|
| ![terraform init](images/01-terraform-init.jpg "terraform init and fmt") | ![terraform plan](images/03-terraform-plan.jpg "terraform plan - 49 to add") |

| Apply | Outputs |
|---|---|
| ![terraform apply](images/07-terraform-apply.jpg "Apply complete") | ![terraform output](images/08-terraform-outputs.jpg "Resource IDs from state") |

### 4.2 AWS Console Verification

Account identifiers are redacted in every screenshot below.

| Resource | Screenshot |
|----------|------------|
| VPC | ![VPC](images/09-vpc.jpg "VPC details") |
| Subnets (3 public + 3 private) | ![Subnets](images/10-subnets.jpg "Subnet list") |
| NAT Gateways | ![NAT Gateways](images/11-nat-gateways.jpg "NAT gateway list") |
| S3 Audit Bucket | ![S3 audit bucket](images/12-s3-audit-bucket.jpg "Audit bucket objects") |
| CloudTrail | ![CloudTrail](images/13-cloudtrail.jpg "Multi-region trail") |
| GuardDuty | ![GuardDuty](images/14-guardduty.jpg "GuardDuty summary") |

## 5. Getting Started

**Prerequisites:** Terraform >= 1.8, an AWS account with configured credentials.

```bash
terraform init
terraform plan
terraform apply
```

Outputs: VPC ID, subnet IDs, NAT gateway IDs, audit bucket name, CloudTrail trail name, GuardDuty detector ID.

Tear it all down:

```bash
terraform destroy
```

![terraform destroy](images/15-terraform-destroy.jpg "Destroy complete - 49 resources destroyed")

## 6. Troubleshooting

Two issues hit during deployment, both tied to the VPC Flow Logs CloudWatch log group:

1. **Resource already existed** — an earlier run had already created the log group; a plain `apply` collided with it.
2. **Shell path mangling** — Git Bash on Windows rewrote the log group's leading `/aws/...` path into a Windows filesystem path, which AWS rejected as an invalid name.

**Fix:** skip MSYS path conversion for that one command and import the existing resource instead of recreating it:

```bash
MSYS_NO_PATHCONV=1 terraform import aws_cloudwatch_log_group.vpc_flow_logs /aws/vpc/aws-landing-zone/flow-logs
```

| Log group already exists | Path mangled by shell | Fixed via import |
|---|---|---|
| ![error 1](images/04-error.jpg "ResourceAlreadyExistsException") | ![error 2](images/05-error2.jpg "InvalidParameterException from path conversion") | ![fix](images/06-flow-logs-import.jpg "Log group imported successfully") |

## 7. Author

Benjamin Cooper
