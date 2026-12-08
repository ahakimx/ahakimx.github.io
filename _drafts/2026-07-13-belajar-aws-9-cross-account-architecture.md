---
layout: post
title: "Belajar AWS #9: Cross-Account Architecture"
date: 2026-07-13T09:00:00+0700
description: "Pelajari multi-account AWS architecture untuk security isolation, cross-account roles, CI/CD deployment, dan governance dengan Organizations."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - cross-account
image:
  path: https://picsum.photos/id/10/1920/1280.webp
  alt: Belajar AWS - Cross-Account Architecture untuk security isolation
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #9 dari 14 dalam seri Belajar AWS | Level: Advanced

Multi-account architecture adalah pendekatan yang direkomendasikan AWS untuk production workloads. Dengan memisahkan environment ke account terpisah, kita mendapatkan hard security boundaries, cost visibility yang akurat, dan compliance yang lebih mudah dicapai. Artikel ini membahas cara mendesain account structure, implement cross-account roles, dan setup CI/CD pipeline yang aman lintas account.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #8: Step Functions](/posts/belajar-aws-8-step-functions/).

## Prerequisites

- Pemahaman IAM roles dan policies ([Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/))
- Familiar dengan AWS Organizations concepts
- AWS CLI v2 dan Terraform installed
- Pemahaman dasar CI/CD pipeline

## Kenapa Multi-Account?

Single account untuk semua environment adalah resep disaster. Beberapa alasan utama untuk multi-account:

- **Security Isolation** — Hard boundary antara dev dan production, bukan hanya tag-based
- **Blast Radius Reduction** — Kesalahan di dev tidak bisa impact production
- **Cost Visibility** — Track cost per environment dengan 100% akurasi
- **Compliance** — PCI-DSS, SOC 2, ISO 27001 membutuhkan environment separation
- **Service Quotas** — Setiap account punya quota sendiri

## Account Structure

AWS merekomendasikan organizational unit (OU) structure yang memisahkan concerns:

```mermaid
flowchart TB
    ORG[AWS Organization<br/>Management Account] --> SEC_OU[Security OU]
    ORG --> INFRA_OU[Infrastructure OU]
    ORG --> WORK_OU[Workloads OU]

    SEC_OU --> SEC[Security Account<br/>GuardDuty, Security Hub]
    SEC_OU --> LOG[Log Archive Account<br/>CloudTrail, Config]

    INFRA_OU --> SHARED[Shared Services Account<br/>ECR, Secrets Manager, DNS]

    WORK_OU --> DEV[Dev Account]
    WORK_OU --> STG[Staging Account]
    WORK_OU --> PROD[Production Account]
```

| Account | Fungsi | Akses |
|---------|--------|-------|
| Management | Billing, SCPs, Organization management | Admin only |
| Security | GuardDuty, Security Hub, IAM Access Analyzer | Security team |
| Log Archive | CloudTrail, Config, VPC Flow Logs | Read-only audit |
| Shared Services | ECR, Secrets Manager, Route53 | CI/CD pipeline |
| Dev | Development workloads | Developers (full) |
| Staging | Pre-production testing | Developers (limited) |
| Production | Live workloads | CI/CD only, read-only untuk devs |

## Cross-Account Roles

Cross-account access menggunakan IAM roles dengan `sts:AssumeRole`. Ini memberikan temporary credentials yang auto-rotate, bukan long-lived access keys.

### Basic Cross-Account Role Pattern

```hcl
# Di target account — role yang bisa di-assume
resource "aws_iam_role" "cross_account" {
  name = "CrossAccountRole"
  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = { AWS = "arn:aws:iam::SOURCE_ACCOUNT:root" }
      Action = "sts:AssumeRole"
      Condition = { StringEquals = { "sts:ExternalId" = "secret-id" }}
    }]
  })
}

# Di source account — assume role ke target
provider "aws" {
  alias  = "target"
  region = "ap-southeast-1"
  assume_role {
    role_arn    = "arn:aws:iam::TARGET_ACCOUNT:role/CrossAccountRole"
    external_id = "secret-id"
  }
}
```

> 🔐 **Selalu gunakan External ID** untuk mencegah confused deputy attacks. External ID memastikan hanya caller yang mengetahui secret tersebut yang bisa assume role.

### CI/CD Cross-Account Role

Role khusus untuk deployment pipeline dengan least privilege:

```hcl
resource "aws_iam_role" "cicd_deploy" {
  name = "tsi-cicd-deploy-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${var.trusted_account_id}:root"
      }
      Action = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "sts:ExternalId" = "tsi-cicd-${var.environment}"
        }
        ArnLike = {
          "aws:PrincipalArn" = "arn:aws:iam::${var.trusted_account_id}:role/github-actions-*"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy" "cicd_deploy" {
  name = "tsi-cicd-deploy-policy"
  role = aws_iam_role.cicd_deploy.id

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "EKSAccess"
        Effect = "Allow"
        Action = [
          "eks:DescribeCluster",
          "eks:ListClusters",
          "eks:AccessKubernetesApi"
        ]
        Resource = "arn:aws:eks:ap-southeast-1:*:cluster/tsi-${var.environment}-*"
      },
      {
        Sid    = "ECRAccess"
        Effect = "Allow"
        Action = [
          "ecr:GetAuthorizationToken",
          "ecr:BatchCheckLayerAvailability",
          "ecr:GetDownloadUrlForLayer",
          "ecr:BatchGetImage"
        ]
        Resource = "*"
      }
    ]
  })
}
```

### Production Read-Only Access

Developers hanya mendapat read-only access ke production, dan wajib MFA:

```hcl
resource "aws_iam_role" "prod_readonly" {
  name = "tsi-prod-readonly-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Effect = "Allow"
      Principal = {
        AWS = "arn:aws:iam::${var.trusted_account_id}:root"
      }
      Action = "sts:AssumeRole"
      Condition = {
        StringEquals = {
          "aws:PrincipalTag/Team" = "devops"
        }
        Bool = {
          "aws:MultiFactorAuthPresent" = "true"
        }
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "prod_readonly" {
  role       = aws_iam_role.prod_readonly.name
  policy_arn = "arn:aws:iam::aws:policy/ReadOnlyAccess"
}
```

## CI/CD Cross-Account Deployment

GitHub Actions dengan OIDC federation untuk cross-account deployment tanpa long-lived credentials:

```yaml
# .github/workflows/deploy.yml
name: Deploy to AWS

on:
  push:
    branches: [develop, staging, main]

env:
  AWS_REGION: ap-southeast-1
  SHARED_ACCOUNT_ID: "444444444444"

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials (Shared Services)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::${{ env.SHARED_ACCOUNT_ID }}:role/github-actions-ecr
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to ECR
        id: ecr-login
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build and Push Image
        env:
          ECR_REGISTRY: ${{ steps.ecr-login.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/tsi-api:$IMAGE_TAG .
          docker push $ECR_REGISTRY/tsi-api:$IMAGE_TAG

  deploy-production:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials (Production)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::777777777777:role/tsi-cicd-deploy-role
          role-external-id: tsi-cicd-production
          aws-region: ${{ env.AWS_REGION }}

      - name: Deploy to Production EKS
        run: |
          aws eks update-kubeconfig --name tsi-prod-cluster --region ${{ env.AWS_REGION }}
          kubectl set image deployment/tsi-api \
            tsi-api=${{ env.SHARED_ACCOUNT_ID }}.dkr.ecr.${{ env.AWS_REGION }}.amazonaws.com/tsi-api:${{ github.sha }} \
            -n tsi-app
```

> 💡 **Key pattern:** Setiap environment punya role sendiri dengan external ID unik. GitHub Actions menggunakan OIDC federation — tidak ada access keys yang perlu di-rotate.

## Shared ECR Pattern

ECR repository di-host di Shared Services account, workload accounts pull images via cross-account policy:

```hcl
resource "aws_ecr_repository" "tsi_api" {
  name                 = "tsi-api"
  image_tag_mutability = "IMMUTABLE"

  image_scanning_configuration {
    scan_on_push = true
  }

  encryption_configuration {
    encryption_type = "KMS"
    kms_key         = aws_kms_key.ecr.arn
  }
}

resource "aws_ecr_repository_policy" "tsi_api" {
  repository = aws_ecr_repository.tsi_api.name

  policy = jsonencode({
    Version = "2012-10-17"
    Statement = [
      {
        Sid    = "AllowCrossAccountPull"
        Effect = "Allow"
        Principal = {
          AWS = [
            "arn:aws:iam::555555555555:root",
            "arn:aws:iam::666666666666:root",
            "arn:aws:iam::777777777777:root"
          ]
        }
        Action = [
          "ecr:GetDownloadUrlForLayer",
          "ecr:BatchGetImage",
          "ecr:BatchCheckLayerAvailability"
        ]
      }
    ]
  })
}
```

## Service Control Policies (SCPs)

SCPs adalah guardrails di level Organization yang membatasi apa yang bisa dilakukan di member accounts:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyRootUser",
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringLike": {
          "aws:PrincipalArn": "arn:aws:iam::*:root"
        }
      }
    },
    {
      "Sid": "DenyLeavingOrganization",
      "Effect": "Deny",
      "Action": ["organizations:LeaveOrganization"],
      "Resource": "*"
    },
    {
      "Sid": "DenyDisablingCloudTrail",
      "Effect": "Deny",
      "Action": [
        "cloudtrail:DeleteTrail",
        "cloudtrail:StopLogging"
      ],
      "Resource": "arn:aws:cloudtrail:*:*:trail/tsi-organization-trail"
    },
    {
      "Sid": "RequireIMDSv2",
      "Effect": "Deny",
      "Action": "ec2:RunInstances",
      "Resource": "arn:aws:ec2:*:*:instance/*",
      "Condition": {
        "StringNotEquals": {
          "ec2:MetadataHttpTokens": "required"
        }
      }
    }
  ]
}
```

> ⚠️ **SCPs tidak memberikan permissions** — mereka hanya membatasi. Account tetap perlu IAM policies untuk allow actions. SCPs berfungsi sebagai maximum permissions boundary.

## Cross-Account Architecture Overview

```mermaid
flowchart TB
    subgraph Management["Management Account"]
        ORG[AWS Organizations]
        SCP[Service Control Policies]
        BILLING[Consolidated Billing]
    end

    subgraph Security["Security OU"]
        GD[GuardDuty]
        SH[Security Hub]
        CT[CloudTrail]
    end

    subgraph Infra["Infrastructure OU"]
        ECR[ECR Repository]
        SM[Secrets Manager]
        R53[Route53]
    end

    subgraph Workloads["Workloads OU"]
        DEV[Dev Account<br/>EKS Dev, RDS Dev]
        STG[Staging Account<br/>EKS Staging, RDS Staging]
        PROD[Production Account<br/>EKS Prod, RDS Prod]
    end

    ORG --> SCP
    SCP --> Security
    SCP --> Infra
    SCP --> Workloads

    ECR -.->|Cross-Account Pull| DEV
    ECR -.->|Cross-Account Pull| STG
    ECR -.->|Cross-Account Pull| PROD

    CT -.->|Centralized Logs| Workloads
    GD -.->|Security Monitoring| Workloads
```

## Developer AWS Profile Setup

Developers menggunakan named profiles untuk switch antar account:

```bash
# ~/.aws/config
[profile tsi-dev]
region = ap-southeast-1
role_arn = arn:aws:iam::555555555555:role/tsi-developer-access-role
source_profile = tsi-identity

[profile tsi-staging]
region = ap-southeast-1
role_arn = arn:aws:iam::666666666666:role/tsi-developer-access-role
source_profile = tsi-identity

[profile tsi-prod-readonly]
region = ap-southeast-1
role_arn = arn:aws:iam::777777777777:role/tsi-prod-readonly-role
source_profile = tsi-identity
mfa_serial = arn:aws:iam::111111111111:mfa/USERNAME
```

```bash
# Usage
aws s3 ls --profile tsi-dev           # Full access ke dev
aws s3 ls --profile tsi-staging       # Limited access ke staging
aws s3 ls --profile tsi-prod-readonly # Read-only, requires MFA
```

## Best Practices

- **Plan account structure early** — Migrasi dari single ke multi-account lebih sulit daripada start fresh
- **Use AWS SSO (IAM Identity Center)** — Centralized identity management lebih mudah daripada IAM users per account
- **Automate account provisioning** — Terraform untuk Organizations, OUs, dan member accounts
- **Start with SCPs** — Preventive controls lebih baik daripada detective controls
- **Centralize logging** — Single pane of glass untuk security dan compliance
- **Document assume role patterns** — Developers perlu clear guidance untuk cross-account access
- **Use External ID** — Mencegah confused deputy attacks pada cross-account roles

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI memasuki fase Scale (Q1 2022) dengan 500K DAU dan menghadapi masalah security isolation. Setelah insiden junior developer yang accidentally menghapus 5 S3 bucket production karena semua environment berada di satu account, TSI memutuskan migrasi ke multi-account architecture.

### Apa yang Dilakukan

- Membuat AWS Organization dengan OU structure (Security, Infrastructure, Workloads)
- Memisahkan Dev, Staging, dan Production ke account terpisah
- Implement cross-account IAM roles untuk CI/CD pipeline
- Setup centralized ECR di Shared Services account
- Menerapkan SCPs sebagai guardrails (deny root, deny leave org, require IMDSv2)
- Configure AWS profiles untuk developer access dengan MFA requirement untuk production

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Cross-env incidents | 3 per 6 bulan | 0 | 100% ↓ |
| IAM policies | 150 | 45 | 70% ↓ |
| Access review time | 8 jam/quarter | 1 jam/quarter | 87% ↓ |
| Developer onboarding | 2 hari | 4 jam | 75% ↓ |
| Cost visibility | Tag-based (unreliable) | Account-based (100% accurate) | ✅ |
| PCI-DSS compliance | Failed | Passed | ✅ |

### Lessons Learned

- Hard boundaries (separate accounts) jauh lebih reliable daripada tag-based access control
- Developers seharusnya tidak punya write access ke production — CI/CD adalah satu-satunya deployment path
- Automate everything — account provisioning, baseline config, cross-account roles harus via Terraform
- Start with SCPs dari awal — lebih mudah prevent daripada detect dan remediate
- Centralized logging ke Log Archive account memastikan developers tidak bisa menghapus audit trail

## Selanjutnya

Artikel berikutnya: [Belajar AWS #10: AWS Organizations](/posts/belajar-aws-10-aws-organizations/) — deep dive ke Organizations management, consolidated billing, dan advanced SCP patterns.

Topik terkait:
- [AWS Multi-Account Strategy Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
- [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [IAM Roles for Cross-Account Access](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)

## Referensi

1. [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
2. [AWS Multi-Account Strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)
3. [Cross-Account IAM Roles Tutorial](https://docs.aws.amazon.com/IAM/latest/UserGuide/tutorial_cross-account-with-roles.html)
4. [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
5. [AWS Control Tower](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
6. [ECR Cross-Account Access](https://docs.aws.amazon.com/AmazonECR/latest/userguide/repository-policy-examples.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #8: Step Functions](/posts/belajar-aws-8-step-functions/)

➡️ **Selanjutnya:** [Belajar AWS #10: AWS Organizations](/posts/belajar-aws-10-aws-organizations/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
