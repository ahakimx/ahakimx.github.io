---
layout: post
title: "Belajar AWS #10: AWS Organizations"
date: 2026-07-14T09:00:00+0700
description: "Pelajari AWS Organizations dan Control Tower untuk governance multi-account, SCPs, consolidated billing, dan account factory automation."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - organizations
image:
  path: https://picsum.photos/id/11/1920/1280.webp
  alt: Belajar AWS - AWS Organizations dan governance multi-account environment
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #10 dari 14 dalam seri Belajar AWS | Level: Advanced

AWS Organizations adalah service untuk governance multi-account environment di AWS. Ketika perusahaan berkembang dan memiliki banyak AWS accounts, mengelola security policies, billing, dan compliance secara manual menjadi tidak scalable. Artikel ini membahas cara implement AWS Organizations dengan Service Control Policies (SCPs), Control Tower untuk automated governance, dan consolidated billing untuk cost visibility.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/).

## Prerequisites

- Pemahaman dasar [Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/)
- Familiar dengan [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/)
- AWS Account dengan akses Management Account
- Terraform installed (untuk hands-on)

## Konsep AWS Organizations

### Apa itu AWS Organizations?

AWS Organizations memungkinkan kita mengelola multiple AWS accounts secara terpusat. Dengan Organizations, kita bisa:
- **Centralized governance** — enforce security policies di semua accounts
- **Consolidated billing** — satu invoice, volume discounts
- **Account factory** — provisioning accounts baru secara automated
- **Compliance guardrails** — preventive dan detective controls

### Komponen Utama

| Component | Deskripsi | Fungsi |
|-----------|-----------|--------|
| **Organization** | Container untuk semua accounts | Root entity |
| **Organizational Unit (OU)** | Grouping accounts | Apply policies per group |
| **Service Control Policy (SCP)** | Permission boundaries | Restrict actions organization-wide |
| **Management Account** | Account utama | Billing, organization admin |
| **Member Account** | Account dalam organization | Workload accounts |

### Bagaimana SCP Bekerja

SCP adalah guardrails yang **tidak bisa di-bypass**, bahkan oleh admin dengan full IAM access. SCP restrict — bukan grant — permissions.

```mermaid
flowchart LR
    A[IAM Policy<br/>What you CAN do] --> B{SCP Filter}
    B -->|Allowed by SCP| C[✅ Access Granted]
    B -->|Denied by SCP| D[❌ Access Denied]
```

> 💡 **Key insight:** SCP berlaku untuk semua principals di account (termasuk root user), kecuali Management Account yang tidak terpengaruh SCP.

## Organization Structure Design

### Recommended OU Structure

```mermaid
flowchart TB
    Root[Root OU<br/>Organization] --> Security[Security OU<br/>Log Archive, Security Tooling]
    Root --> Infra[Infrastructure OU<br/>Network Hub, Shared Services]
    Root --> Workloads[Workloads OU<br/>Dev, Staging, Production]
    Root --> Sandbox[Sandbox OU<br/>Experimentation]
```

**Best practices untuk OU design:**
- Keep OU structure simple (max 3 levels)
- Group by workload type, bukan by team
- Create Sandbox OU untuk experimentation tanpa restrictions ketat
- Apply SCPs di level OU, bukan individual accounts

## Service Control Policies (SCPs)

### Essential SCPs

Berikut SCPs yang wajib di-implement untuk security baseline:

**SCP 1: Deny Root User Access**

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
    }
  ]
}
```

**SCP 2: Restrict AWS Regions**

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
        "support:*",
        "sts:*",
        "cloudfront:*",
        "route53:*",
        "waf:*",
        "wafv2:*",
        "budgets:*",
        "ce:*"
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

**SCP 3: Require IMDSv2 for EC2**

```json
{
  "Version": "2012-10-17",
  "Statement": [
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

**SCP 4: Require Mandatory Tags**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "RequireMandatoryTags",
      "Effect": "Deny",
      "Action": [
        "ec2:RunInstances",
        "ec2:CreateVolume",
        "rds:CreateDBInstance",
        "elasticloadbalancing:CreateLoadBalancer",
        "eks:CreateCluster"
      ],
      "Resource": "*",
      "Condition": {
        "Null": {
          "aws:RequestTag/Environment": "true",
          "aws:RequestTag/Team": "true",
          "aws:RequestTag/CostCenter": "true"
        }
      }
    }
  ]
}
```

> 🔐 **Security tip:** Selalu test SCPs di Sandbox OU terlebih dahulu sebelum apply ke Production. Gunakan SCP simulator untuk validasi.

## Implementasi dengan Terraform

### Organizations Setup

```hcl
resource "aws_organizations_organization" "main" {
  aws_service_access_principals = [
    "cloudtrail.amazonaws.com",
    "config.amazonaws.com",
    "sso.amazonaws.com",
    "securityhub.amazonaws.com",
    "guardduty.amazonaws.com",
    "ram.amazonaws.com"
  ]

  feature_set = "ALL"

  enabled_policy_types = [
    "SERVICE_CONTROL_POLICY",
    "TAG_POLICY"
  ]
}

# Organizational Units
resource "aws_organizations_organizational_unit" "security" {
  name      = "Security"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "infrastructure" {
  name      = "Infrastructure"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "workloads" {
  name      = "Workloads"
  parent_id = aws_organizations_organization.main.roots[0].id
}

resource "aws_organizations_organizational_unit" "sandbox" {
  name      = "Sandbox"
  parent_id = aws_organizations_organization.main.roots[0].id
}
```

### SCP Management Module

```hcl
# modules/scp/main.tf
variable "scps" {
  description = "Map of SCPs to create"
  type = map(object({
    name        = string
    description = string
    content     = string
    target_ids  = list(string)
  }))
}

resource "aws_organizations_policy" "scp" {
  for_each = var.scps

  name        = each.value.name
  description = each.value.description
  content     = each.value.content
  type        = "SERVICE_CONTROL_POLICY"

  tags = {
    ManagedBy = "Terraform"
    Team      = "DevOps"
  }
}

resource "aws_organizations_policy_attachment" "scp" {
  for_each = { for idx, attachment in local.scp_attachments :
               "${attachment.policy_key}-${attachment.target_id}" => attachment }

  policy_id = aws_organizations_policy.scp[each.value.policy_key].id
  target_id = each.value.target_id
}

locals {
  scp_attachments = flatten([
    for policy_key, policy in var.scps : [
      for target_id in policy.target_ids : {
        policy_key = policy_key
        target_id  = target_id
      }
    ]
  ])
}
```

## Control Tower

### Apa yang Disediakan Control Tower

Control Tower adalah layer di atas Organizations yang menyediakan:

| Feature | Deskripsi |
|---------|-----------|
| **Landing Zone** | Pre-configured multi-account environment |
| **Account Factory** | Automated account provisioning |
| **Guardrails** | Preventive (SCPs) + Detective (Config Rules) |
| **Dashboard** | Compliance visibility |

### Guardrails: Preventive vs Detective

```mermaid
flowchart LR
    subgraph Preventive["Preventive (SCPs)"]
        P1[Block actions<br/>BEFORE they happen]
    end
    subgraph Detective["Detective (Config Rules)"]
        D1[Detect non-compliance<br/>AFTER the fact]
    end
    Preventive --> Result1[❌ Action Denied]
    Detective --> Result2[⚠️ Alert Generated]
```

**Preventive guardrails** — "You SHALL NOT create public S3 bucket"
**Detective guardrails** — "Alert: S3 bucket is publicly accessible"

### Account Factory dengan Terraform

```hcl
resource "aws_servicecatalog_provisioned_product" "new_account" {
  name                       = "prod-malaysia"
  product_name               = "AWS Control Tower Account Factory"
  provisioning_artifact_name = "AWS Control Tower Account Factory"

  provisioning_parameters {
    key   = "AccountName"
    value = "tsi-prod-malaysia"
  }

  provisioning_parameters {
    key   = "AccountEmail"
    value = "aws-prod-my@company.co.id"
  }

  provisioning_parameters {
    key   = "SSOUserEmail"
    value = "devops@company.co.id"
  }

  provisioning_parameters {
    key   = "ManagedOrganizationalUnit"
    value = "Workloads"
  }

  tags = {
    Environment = "production"
    Region      = "malaysia"
    ManagedBy   = "Terraform"
  }
}
```

> 💰 **Cost note:** Control Tower sendiri gratis, tapi services yang di-enable (CloudTrail, Config, etc.) memiliki biaya masing-masing.

## Consolidated Billing

### Setup Cost Allocation Tags

```hcl
resource "aws_ce_cost_allocation_tag" "environment" {
  tag_key = "Environment"
  status  = "Active"
}

resource "aws_ce_cost_allocation_tag" "team" {
  tag_key = "Team"
  status  = "Active"
}

resource "aws_ce_cost_allocation_tag" "cost_center" {
  tag_key = "CostCenter"
  status  = "Active"
}
```

### Budget Alerts per Account

```hcl
resource "aws_budgets_budget" "account_budgets" {
  for_each = {
    dev     = { amount = "5000", account_id = "111111111111" }
    staging = { amount = "8000", account_id = "222222222222" }
    prod    = { amount = "50000", account_id = "333333333333" }
  }

  name              = "monthly-${each.key}-budget"
  budget_type       = "COST"
  limit_amount      = each.value.amount
  limit_unit        = "USD"
  time_unit         = "MONTHLY"
  time_period_start = "2022-01-01_00:00"

  cost_filter {
    name   = "LinkedAccount"
    values = [each.value.account_id]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 80
    threshold_type             = "PERCENTAGE"
    notification_type          = "ACTUAL"
    subscriber_email_addresses = ["devops@company.co.id"]
  }

  notification {
    comparison_operator        = "GREATER_THAN"
    threshold                  = 100
    threshold_type             = "PERCENTAGE"
    notification_type          = "FORECASTED"
    subscriber_email_addresses = ["devops@company.co.id", "cto@company.co.id"]
  }
}
```

**Keuntungan consolidated billing:**
- Single invoice untuk semua accounts
- Volume discounts otomatis
- Reserved Instance sharing across accounts
- Cost allocation per team/project yang akurat

## Best Practices

- **Start with SCPs early** — implement sebelum ada banyak resources, lebih mudah enforce dari awal
- **Use deny-list approach** — deny specific actions, bukan allow-list yang restrictive
- **Test di Sandbox OU** — selalu test SCPs di sandbox sebelum apply ke production
- **Attach SCPs ke OUs, bukan accounts** — lebih scalable dan consistent
- **Enable consolidated billing + RI sharing** — potential savings 20-30%
- **Document setiap SCP** — clear purpose dan impact untuk audit trail
- **Gradual enforcement** — untuk existing resources, berikan grace period sebelum enforce

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI berkembang menjadi platform e-commerce dengan 500K DAU dan multiple AWS accounts (dev, staging, prod). Setelah implementasi cross-account architecture, TSI membutuhkan centralized governance untuk enforce security policies, consolidated billing, dan automated account provisioning untuk ekspansi ke Singapore dan Malaysia.

### Apa yang Dilakukan

- Setup AWS Organizations dengan 4 OUs (Security, Infrastructure, Workloads, Sandbox)
- Implement 5 essential SCPs: deny root, restrict regions, require IMDSv2, require tags, deny leave organization
- Enable Control Tower dengan Account Factory untuk automated provisioning
- Konfigurasi consolidated billing dengan cost allocation tags dan budget alerts per account
- Standardize account baseline (Security Hub, GuardDuty, CloudTrail) via automation

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Root user incidents | 5/month | 0/month | -100% |
| Untagged resources | 40% | 2% | -95% |
| Non-compliant EC2 (no IMDSv2) | 60% | 0% | -100% |
| Account setup time | 2-3 days | 2 hours | -95% |
| Cost allocation accuracy | 60% | 98% | +63% |
| Security Hub score | 65% | 92% | +42% |

### Lessons Learned

- SCPs harus di-implement sedini mungkin — remediate existing resources jauh lebih sulit daripada prevent dari awal
- Control Tower Account Factory menghemat waktu signifikan dan memastikan consistency di semua accounts
- Tag policy enforcement via SCP sangat efektif untuk cost allocation — tanpa mandatory tags, 40% resources tidak bisa di-track
- Gradual enforcement dengan grace period mengurangi developer resistance — sandbox OU untuk experimentation sangat membantu
- Centralized logging ke dedicated Security account menjadi requirement untuk PCI-DSS compliance

## Selanjutnya

Artikel berikutnya: [Belajar AWS #11: Well-Architected Framework](/posts/belajar-aws-11-well-architected-framework/) — comprehensive review framework dengan 6 pillars untuk evaluate dan improve AWS architecture.

Topik terkait:
- [AWS Organizations Documentation](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_introduction.html)
- [Control Tower Best Practices](https://docs.aws.amazon.com/controltower/latest/userguide/best-practices.html)
- [AWS Multi-Account Strategy](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

## Referensi

1. [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/)
2. [AWS Control Tower User Guide](https://docs.aws.amazon.com/controltower/latest/userguide/)
3. [Service Control Policies](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)
4. [AWS Cost Allocation Tags](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/cost-alloc-tags.html)
5. [Control Tower Guardrails Reference](https://docs.aws.amazon.com/controltower/latest/userguide/guardrails-reference.html)
6. [Organizing Your AWS Environment](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/organizing-your-aws-environment.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/)

➡️ **Selanjutnya:** [Belajar AWS #11: Well-Architected Framework](/posts/belajar-aws-11-well-architected-framework/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
