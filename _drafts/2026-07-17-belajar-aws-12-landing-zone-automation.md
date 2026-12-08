---
layout: post
title: "Belajar AWS #12: Landing Zone Automation"
date: 2026-07-17T09:00:00+0700
description: "Automasi landing zone dengan AWS Control Tower dan AFT untuk multi-account governance, GitOps provisioning, dan centralized security."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - landing-zone
image:
  path: https://picsum.photos/id/13/1920/1280.webp
  alt: Belajar AWS - Landing Zone Automation dengan Control Tower dan AFT
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #12 dari 14 dalam seri Belajar AWS | Level: Advanced

Mengelola puluhan AWS account secara manual adalah resep untuk inkonsistensi, security gap, dan operational overhead yang tinggi. Landing zone adalah fondasi multi-account environment yang dirancang berdasarkan best practices keamanan dan compliance — menyediakan baseline configuration, governance controls, dan automated account provisioning. Artikel ini membahas cara merancang dan mengautomasi landing zone menggunakan AWS Control Tower, Account Factory for Terraform (AFT), Service Control Policies, dan centralized logging.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #11: Well-Architected Framework](/posts/belajar-aws-11-well-architected-framework/).

## Prerequisites

- [Belajar AWS #10: AWS Organizations](/posts/belajar-aws-10-aws-organizations/) — memahami organizational units, consolidated billing, dan SCPs
- [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/) — cross-account IAM roles dan assume role patterns
- Familiar dengan Terraform/HCL untuk provisioning AWS resources
- Pemahaman Git dan GitOps workflow

## Apa itu Landing Zone?

Landing zone adalah **multi-account environment yang sudah dikonfigurasi** sesuai best practices AWS untuk keamanan, compliance, dan operational efficiency. Komponen utamanya:

| Component | Fungsi |
|-----------|--------|
| Account Structure | OU design dan account placement strategy |
| Identity & Access | Centralized identity dengan IAM Identity Center (SSO) |
| Governance | Guardrails dan SCPs untuk enforce compliance |
| Networking | Baseline VPC configuration dan connectivity |
| Logging & Monitoring | Centralized CloudTrail, Config, dan security services |
| Account Provisioning | Automated account creation dengan standardized baseline |

## AWS Control Tower Fundamentals

AWS Control Tower adalah managed service yang mengautomasi setup dan governance landing zone.

### Landing Zone Baseline

Control Tower secara otomatis membuat:
- **Management account** — Billing dan organization management
- **Log Archive account** — Centralized logging (CloudTrail, Config)
- **Audit account** — Cross-account audit dan security tooling
- **Security OU** — Berisi Log Archive dan Audit accounts
- **Sandbox OU** — Untuk experimentation

### Controls (Guardrails)

Controls adalah high-level rules untuk governance. Tiga jenis controls:

| Jenis Control | Implementasi | Contoh | Enforcement |
|---------------|-------------|--------|-------------|
| **Preventive** | Service Control Policies | Deny root user, restrict regions | Immediate hard block |
| **Detective** | AWS Config Rules | Detect unencrypted EBS, public S3 | Alert, compliance dashboard |
| **Proactive** | CloudFormation Hooks | Block non-encrypted RDS creation | Pre-deployment validation |

**Guidance Categories:**
- **Mandatory** — Selalu aktif, tidak bisa dinonaktifkan
- **Strongly Recommended** — Direkomendasikan AWS
- **Elective** — Opsional, sesuai kebutuhan organisasi

### Account Factory for Terraform (AFT)

AFT adalah framework open-source dari AWS yang memungkinkan provisioning dan customization account menggunakan Terraform melalui GitOps pipeline.

```mermaid
flowchart TD
    A[Developer Push ke Git Repo] --> B[AFT CodePipeline Triggered]
    B --> C{Account Request?}
    C -->|New Account| D[Create Account via Control Tower]
    C -->|Existing Account| E[Update Account Configuration]
    D --> F[AFT Account Provisioning Pipeline]
    E --> F
    F --> G[Global Customizations]
    G --> H[Account-Level Customizations]
    H --> I[Account Ready]

    subgraph Git Repositories
        J[aft-account-request] --> B
        K[aft-global-customizations] --> G
        L[aft-account-customizations] --> H
    end
```

| Component | Purpose | Repository |
|-----------|---------|------------|
| AFT Management Account | Hosts AFT infrastructure (CodePipeline, Step Functions, DynamoDB) | — |
| Account Request Repo | Defines accounts to provision (Terraform) | `aft-account-request` |
| Global Customizations | Customizations applied to ALL accounts | `aft-global-customizations` |
| Account Customizations | Per-account specific customizations | `aft-account-customizations` |
| Provisioning Customizations | Custom logic during account creation | `aft-account-provisioning-customizations` |

## Service Control Policies (SCPs)

SCPs adalah policy boundaries yang membatasi permissions di level organization, OU, atau account. SCPs **tidak memberikan permissions** — mereka hanya membatasi maximum permissions yang tersedia.

### SCP Design Patterns

| Pattern | Approach | Pros | Cons |
|---------|----------|------|------|
| **Deny-List** (Recommended) | Default FullAWSAccess + explicit Deny | Mudah dimulai, tidak blokir services baru | Harus proaktif menambah deny rules |
| **Allow-List** (Strict) | Default Deny + explicit Allow | Maximum security, compliance-friendly | Operational overhead tinggi, menghambat productivity |

### SCP Inheritance

SCPs diwariskan dari parent ke child dalam hierarchy organization. Effective permissions adalah **intersection** dari semua SCPs yang berlaku.

```mermaid
flowchart TD
    Root["Root<br/>FullAWSAccess + DenyNonApprovedRegions"] --> Security["Security OU<br/>+ DenyModifyCloudTrail"]
    Root --> Workloads["Workloads OU<br/>+ DenyRootUser + RequireIMDSv2 + RequireTags"]
    Root --> Sandbox["Sandbox OU<br/>+ DenyExpensiveServices + SpendingLimit"]

    Security --> LogArchive[Log Archive Account]
    Security --> Audit[Audit Account]
    Workloads --> Dev[Dev Account]
    Workloads --> Staging[Staging Account]
    Workloads --> Prod[Prod Account]
    Sandbox --> SB1[Sandbox Accounts]
```

> ⚠️ **Penting:** Jika parent OU deny suatu aksi, child OU tidak bisa allow-nya kembali. SCP bersifat cumulative.

## Organizational Unit (OU) Design

AWS merekomendasikan struktur OU berdasarkan **function**, bukan berdasarkan team atau project.

```mermaid
flowchart TD
    Root[Root] --> SecurityOU[Security OU]
    Root --> InfraOU[Infrastructure OU]
    Root --> WorkloadsOU[Workloads OU]
    Root --> SandboxOU[Sandbox OU]
    Root --> SuspendedOU[Suspended OU]

    SecurityOU --> LA[Log Archive<br/>Immutable logs]
    SecurityOU --> AuditAcct[Audit<br/>Security tooling]

    InfraOU --> NetHub[Network Hub<br/>Transit GW, DNS]
    InfraOU --> Shared[Shared Services<br/>ECR, CI/CD]

    WorkloadsOU --> DevAcct[Dev]
    WorkloadsOU --> StagingAcct[Staging]
    WorkloadsOU --> ProdAcct[Production]

    SandboxOU --> SB[Sandbox Accounts<br/>Time-limited]
    SuspendedOU --> Closed[Closed Accounts]
```

**Account Placement Strategy:**
- Group by function, not by team
- Max 3 levels of OU nesting
- Apply SCPs at OU level, not individual accounts
- Use Sandbox OU untuk experimentation dengan spending limits
- Move decommissioned accounts ke Suspended OU

## Centralized Logging & Security

Centralized logging adalah komponen kritis landing zone. Semua logs dari seluruh accounts dikumpulkan ke dedicated Log Archive account.

```mermaid
flowchart TD
    subgraph Workload Accounts
        WA1[Dev Account]
        WA2[Staging Account]
        WA3[Prod Account]
    end

    subgraph Security OU
        subgraph Log Archive Account
            CT[Organization CloudTrail]
            CFG[Config Aggregator]
            S3LOG[S3 Log Bucket]
        end
        subgraph Audit Account
            SH[Security Hub]
            GD[GuardDuty]
            AA[IAM Access Analyzer]
        end
    end

    WA1 -->|CloudTrail Logs| CT
    WA2 -->|CloudTrail Logs| CT
    WA3 -->|CloudTrail Logs| CT
    CT --> S3LOG

    WA1 -->|Security Findings| SH
    WA2 -->|Security Findings| SH
    WA3 -->|Security Findings| SH

    WA1 -->|Threat Detection| GD
    WA2 -->|Threat Detection| GD
    WA3 -->|Threat Detection| GD
```

| Service | Delegation | Purpose |
|---------|-----------|---------|
| CloudTrail | Organization Trail → Log Archive | API activity logging across all accounts |
| AWS Config | Aggregator → Log Archive | Resource configuration tracking |
| Security Hub | Delegated Admin → Audit Account | Centralized security findings |
| GuardDuty | Delegated Admin → Audit Account | Threat detection across accounts |
| IAM Access Analyzer | Audit Account | Cross-account access analysis |

## Hands-on Implementation

### SCP: Region Restriction

Hanya izinkan `ap-southeast-1` dan `ap-southeast-3`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyNonApprovedRegions",
      "Effect": "Deny",
      "NotAction": [
        "iam:*",
        "organizations:*",
        "route53:*",
        "cloudfront:*",
        "sts:*",
        "support:*",
        "budgets:*",
        "waf:*",
        "wafv2:*"
      ],
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": [
            "ap-southeast-1",
            "ap-southeast-3"
          ]
        }
      }
    }
  ]
}
```

### SCP: Root Account Protection

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRootUserActions",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "aws:PrincipalArn": ["arn:aws:iam::*:root"]
        }
      }
    }
  ]
}
```

### SCP: Require Encryption & IMDSv2

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyUnencryptedEBSVolumes",
      "Effect": "Deny",
      "Action": "ec2:CreateVolume",
      "Resource": "*",
      "Condition": {
        "Bool": { "ec2:Encrypted": "false" }
      }
    },
    {
      "Sid": "DenyEC2WithoutIMDSv2",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotEquals": { "ec2:MetadataHttpTokens": "required" }
      }
    }
  ]
}
```

### AFT Module Deployment

```hcl
# terraform/aft/main.tf
module "aft" {
  source = "github.com/aws-ia/terraform-aws-control_tower_account_factory"

  ct_management_account_id    = "111111111111"
  log_archive_account_id      = "222222222222"
  audit_account_id            = "333333333333"
  aft_management_account_id   = "444444444444"
  ct_home_region              = "ap-southeast-1"
  tf_backend_secondary_region = "ap-southeast-3"

  aft_vpc_cidr                   = "10.100.0.0/22"
  aft_vpc_private_subnet_01_cidr = "10.100.0.0/24"
  aft_vpc_private_subnet_02_cidr = "10.100.1.0/24"
  aft_vpc_public_subnet_01_cidr  = "10.100.2.0/24"
  aft_vpc_public_subnet_02_cidr  = "10.100.3.0/24"

  vcs_provider                                  = "codecommit"
  account_request_repo_name                     = "aft-account-request"
  global_customizations_repo_name               = "aft-global-customizations"
  account_customizations_repo_name              = "aft-account-customizations"
  account_provisioning_customizations_repo_name = "aft-account-provisioning-customizations"

  aft_feature_cloudtrail_data_events      = true
  aft_feature_enterprise_support          = false
  aft_feature_delete_default_vpcs_enabled = true
  maximum_concurrent_customizations       = 5

  tags = {
    Environment = "management"
    ManagedBy   = "terraform"
    Project     = "landing-zone"
  }
}
```

### AFT Account Request

```hcl
# aft-account-request/terraform/tsi-prod-malaysia.tf
module "tsi_prod_malaysia" {
  source = "./modules/aft-account-request"

  control_tower_parameters = {
    AccountEmail              = "aws-prod-my@techstartup.id"
    AccountName               = "tsi-prod-malaysia"
    ManagedOrganizationalUnit = "Workloads"
    SSOUserEmail              = "devops@techstartup.id"
    SSOUserFirstName          = "DevOps"
    SSOUserLastName           = "Team"
  }

  account_tags = {
    Environment  = "production"
    Region       = "malaysia"
    CostCenter   = "platform-engineering"
    Team         = "devops"
    BusinessUnit = "international"
    ManagedBy    = "aft"
  }

  account_customizations_name = "production-workload"

  change_management_parameters = {
    change_requested_by = "devops-team"
    change_reason       = "New production account for Malaysia expansion"
  }
}
```

### AFT Global Customizations — Security Baseline

```hcl
# aft-global-customizations/terraform/main.tf
# Applied to ALL accounts provisioned by AFT

resource "aws_securityhub_account" "this" {}

resource "aws_securityhub_standards_subscription" "aws_foundational" {
  standards_arn = "arn:aws:securityhub:ap-southeast-1::standards/aws-foundational-security-best-practices/v/1.0.0"
  depends_on    = [aws_securityhub_account.this]
}

resource "aws_guardduty_detector" "this" {
  enable                       = true
  finding_publishing_frequency = "FIFTEEN_MINUTES"

  datasources {
    s3_logs { enable = true }
    kubernetes { audit_logs { enable = true } }
  }
}

resource "aws_s3_account_public_access_block" "this" {
  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

resource "aws_ebs_encryption_by_default" "this" {
  enabled = true
}
```

### Organization CloudTrail

```hcl
# log-archive/cloudtrail.tf
resource "aws_cloudtrail" "organization" {
  name                          = "tsi-organization-trail"
  s3_bucket_name                = aws_s3_bucket.cloudtrail_logs.id
  s3_key_prefix                 = "AWSLogs"
  include_global_service_events = true
  is_multi_region_trail         = true
  is_organization_trail         = true
  enable_log_file_validation    = true

  event_selector {
    read_write_type           = "All"
    include_management_events = true

    data_resource {
      type   = "AWS::S3::Object"
      values = ["arn:aws:s3"]
    }
  }

  tags = {
    Environment = "security"
    ManagedBy   = "terraform"
    Purpose     = "organization-audit-trail"
  }
}

resource "aws_s3_bucket" "cloudtrail_logs" {
  bucket              = "tsi-org-cloudtrail-logs"
  object_lock_enabled = true

  tags = {
    Environment = "security"
    Purpose     = "cloudtrail-log-archive"
    Compliance  = "pci-dss"
  }
}

resource "aws_s3_bucket_object_lock_configuration" "cloudtrail_logs" {
  bucket = aws_s3_bucket.cloudtrail_logs.id

  rule {
    default_retention {
      mode = "COMPLIANCE"
      days = 2555  # 7 years for PCI-DSS
    }
  }
}
```

## Best Practices

### SCP Design

- Gunakan **deny-list pattern** — mulai dengan `FullAWSAccess` dan tambahkan explicit deny rules
- Test SCP baru di Sandbox OU sebelum apply ke production
- Gunakan AWS Policy Simulator untuk validasi impact

```bash
# Test SCP impact
aws iam simulate-custom-policy \
  --policy-input-list file://scp-policy.json \
  --action-names "ec2:RunInstances" "s3:PutObject" \
  --resource-arns "arn:aws:ec2:ap-southeast-1:*:instance/*"
```

### OU Design

- Organisasikan OU berdasarkan **function** (Security, Infrastructure, Workloads, Sandbox), bukan team
- Batasi OU nesting maksimal 3 level
- Apply SCPs at OU level, bukan individual accounts

### Account Provisioning

- Gunakan AFT dengan GitOps workflow — setiap account request melalui PR review
- Implementasikan global customizations untuk security baseline (Security Hub, GuardDuty, S3 block public access, EBS encryption)
- Setup Organization CloudTrail sejak awal

### Security

- Protect Log Archive dengan S3 Object Lock (Compliance mode)
- Delegate Security Hub dan GuardDuty ke Audit account
- Enable drift detection dan setup alerting untuk configuration drift

## Troubleshooting

### AFT Pipeline Timeout

**Problem:** Pipeline stuck di "Create Account" stage > 30 menit.

```bash
# Check pipeline status
aws codepipeline get-pipeline-state \
  --name "aft-account-request" \
  --region ap-southeast-1

# Check Step Functions execution
aws stepfunctions list-executions \
  --state-machine-arn "arn:aws:states:ap-southeast-1:444444444444:stateMachine:aft-account-provisioning" \
  --status-filter "RUNNING"
```

**Solusi:** Tingkatkan timeout di AFT configuration. Pastikan tidak ada SCP yang memblokir Service Catalog actions.

### SCP Blocks Legitimate Actions

**Problem:** Developer mendapat "Access Denied" setelah SCP baru diterapkan.

```bash
# Identify blocking SCP
aws organizations list-policies-for-target \
  --target-id "ou-xxxx-workloads" \
  --filter "SERVICE_CONTROL_POLICY"

# Test dengan Policy Simulator
aws iam simulate-custom-policy \
  --policy-input-list file://scp-deny-regions.json \
  --action-names "ec2:RunInstances" \
  --context-entries "ContextKeyName=aws:RequestedRegion,ContextKeyValues=ap-southeast-1,ContextKeyType=string"
```

**Solusi:** Rollback SCP, test di Sandbox OU, lalu re-apply setelah fix.

### Control Tower Drift

**Problem:** Dashboard menunjukkan "Drift" status pada OUs.

**Root Cause:** Seseorang mengubah configuration yang dikelola Control Tower secara manual.

**Solusi:** Re-register OU via Control Tower console. Gunakan SCP yang deny manual changes ke Control Tower-managed resources untuk mencegah drift.

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI pada Scale Phase (2022 Q1) perlu scaling account management dari 7 ke 12+ accounts untuk ekspansi ke Malaysia dan dedicated accounts untuk data analytics, dengan automated provisioning dan consistent governance.

### Apa yang Dilakukan

- Deploy AWS Control Tower dengan AFT untuk GitOps-driven account provisioning
- Implementasi SCPs: region restriction, root user protection, encryption enforcement, tag requirements
- Setup centralized logging dengan Organization CloudTrail dan S3 Object Lock
- Delegate Security Hub dan GuardDuty ke Audit account
- Phased migration dari manual setup ke automated — dimulai dari non-production accounts

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Account provisioning time | 2.5 hari | 45 menit | 97% faster |
| Manual steps per account | 8 steps (20 jam) | 1 step (PR review) | 96% reduction |
| Security Hub score | 65% | 94% | +29 points |
| GuardDuty coverage | 71% (5/7) | 100% (12/12) | Full coverage |
| Untagged resources | 35% | 2% | 94% reduction |
| Root user incidents | 3/bulan | 0/bulan | Eliminated |
| DevOps time on account mgmt | 30% capacity | 5% capacity | 83% freed |

### Lessons Learned

- GitOps-driven provisioning via AFT membuat semua account configuration reviewable dan auditable melalui PR process
- Jangan enable semua guardrails sekaligus — mulai dengan mandatory, tambahkan strongly recommended secara bertahap
- Jangan hardcode account IDs di Terraform — gunakan data sources dan SSM parameters
- Setup Organization CloudTrail sejak awal lebih mudah daripada mengkonsolidasikan per-account trails
- Tagging enforcement via SCP memastikan cost allocation accuracy dari hari pertama

## Selanjutnya

Artikel berikutnya: [Belajar AWS #13: Serverless Patterns at Scale](/posts/belajar-aws-13-serverless-patterns-at-scale/) — membangun serverless architecture di atas landing zone yang sudah ter-govern dengan Step Functions dan EventBridge patterns.

Topik terkait:
- [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [AFT Getting Started](https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html)
- [Organizing Your AWS Environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

## Referensi

1. [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
2. [Account Factory for Terraform (AFT)](https://docs.aws.amazon.com/controltower/latest/userguide/aft-overview.html)
3. [AFT Getting Started](https://docs.aws.amazon.com/controltower/latest/userguide/aft-getting-started.html)
4. [Service Control Policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
5. [SCP Examples](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_examples.html)
6. [AWS Control Tower Controls Reference](https://docs.aws.amazon.com/controltower/latest/controlreference/controls.html)
7. [Organizing Your AWS Environment Using Multiple Accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
8. [terraform-aws-control_tower_account_factory (GitHub)](https://github.com/aws-ia/terraform-aws-control_tower_account_factory)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #11: Well-Architected Framework](/posts/belajar-aws-11-well-architected-framework/)

➡️ **Selanjutnya:** [Belajar AWS #13: Serverless Patterns at Scale](/posts/belajar-aws-13-serverless-patterns-at-scale/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
