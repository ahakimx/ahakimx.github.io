---
layout: post
title: "Belajar AWS #1: IAM Best Practices"
date: 2026-06-29T09:00:00+0700
description: "Pelajari cara setup AWS account yang aman dengan IAM best practices, MFA enforcement, least privilege policies, dan federation modern."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-foundation
  - iam
image:
  path: https://picsum.photos/id/2/1920/1280.webp
  alt: Belajar AWS - IAM Best Practices dan keamanan akun AWS
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #1 dari 14 dalam seri Belajar AWS | Level: Foundation

Identity and Access Management (IAM) adalah fondasi keamanan di AWS. Tanpa IAM yang di-configure dengan benar, semua resource yang kita deploy — EC2, S3, RDS — rentan terhadap unauthorized access. Artikel ini membahas cara setup AWS account yang aman dan implementasi IAM best practices untuk production environment, mulai dari root account protection hingga policy design yang mengikuti principle of least privilege.

## Prerequisites

- AWS Account (Free Tier cukup untuk hands-on)
- AWS CLI v2 installed
- Basic understanding of JSON

## Konsep Dasar IAM

### Apa itu AWS IAM?

AWS Identity and Access Management (IAM) adalah service yang mengontrol siapa (authentication) dan apa yang bisa dilakukan (authorization) di AWS account. IAM bersifat global — tidak terikat region tertentu.

### Key Components

| Component | Deskripsi | Use Case |
|-----------|-----------|----------|
| **Users** | Identity untuk orang atau aplikasi | Service account, legacy access |
| **Groups** | Kumpulan users dengan permissions sama | Developers group, Admins group |
| **Roles** | Identity untuk AWS services atau cross-account | EC2 instance, Lambda function |
| **Policies** | JSON document yang define permissions | S3 read-only, EC2 full access |
| **IAM Identity Center** | Centralized access management (SSO) | Human user access ke multiple accounts |
| **Permissions Boundaries** | Maximum permissions limit | Delegate permission management |

> ⚠️ **Update Penting (2024-2025):** AWS merekomendasikan **IAM Identity Center (SSO)** dengan federation untuk human users, bukan membuat IAM users langsung. IAM users sebaiknya hanya untuk workloads yang tidak bisa menggunakan IAM roles.

### Authentication vs Authorization

```mermaid
flowchart LR
    A[User/Role] -->|Credentials| B[Authentication<br/>Who?]
    B -->|Verified| C[Authorization<br/>What?]
    C -->|Policies| D[AWS Resource<br/>S3, EC2, RDS]
```

### Policy Evaluation Logic

AWS mengevaluasi policies dengan urutan:

1. **Explicit Deny** — Jika ada deny, langsung ditolak
2. **Explicit Allow** — Jika ada allow (dan tidak ada deny), diizinkan
3. **Implicit Deny** — Default: semua ditolak jika tidak ada allow

```mermaid
flowchart TD
    A[Request] --> B{Explicit Deny?}
    B -->|Yes| C[❌ DENIED]
    B -->|No| D{Explicit Allow?}
    D -->|Yes| E[✅ ALLOWED]
    D -->|No| F[❌ DENIED<br/>Implicit]
```

> 💡 **Key insight:** Deny selalu menang. Meskipun ada policy yang Allow, jika ada satu policy yang Deny action tersebut, request akan ditolak.

## AWS Account Security Setup

### Step 1: Secure Root Account

Root account adalah "god mode" di AWS. Jangan pernah gunakan untuk daily operations.

```bash
# ❌ JANGAN: Login sebagai root untuk daily tasks
# ✅ DO: Hanya gunakan root untuk:
#    - Initial account setup
#    - Billing settings
#    - Close account
#    - Change root email/password
```

**Root Account Checklist:**
- Enable MFA pada root account (gunakan hardware key jika memungkinkan)
- Hapus root access keys (jika ada)
- Set strong password (min 16 characters)
- Enable AWS CloudTrail untuk audit

### Step 2: Enable MFA

> 🔐 **AWS Recommendation (2024+):** Gunakan phishing-resistant MFA seperti **passkeys** atau **security keys (FIDO2)** jika memungkinkan.

| Type | Security Level | Example |
|------|---------------|---------|
| Passkeys/FIDO2 Security Keys | 🟢 Highest | YubiKey, Titan Security Key |
| Hardware TOTP Token | 🟡 High | Gemalto token |
| Virtual MFA (TOTP) | 🟠 Medium | Google Authenticator, Authy |

### Step 3: Create Admin IAM User

```bash
# Create admin user
aws iam create-user --user-name admin-user

# Create admin group
aws iam create-group --group-name Administrators

# Attach AdministratorAccess policy to group
aws iam attach-group-policy \
    --group-name Administrators \
    --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

# Add user to group
aws iam add-user-to-group \
    --user-name admin-user \
    --group-name Administrators

# Create login profile (console access)
aws iam create-login-profile \
    --user-name admin-user \
    --password 'TempPassword123!' \
    --password-reset-required
```

## IAM Architecture

### Recommended Account Structure

```mermaid
flowchart TB
    Mgmt[Management Account<br/>Billing, Organization policies] --> Security[Security Account<br/>IAM Users, SSO, Audit]
    Mgmt --> Dev[Development Account<br/>Dev Env, Testing]
    Mgmt --> Prod[Production Account<br/>Prod Env, Live Apps]
```

### IAM Entity Relationships

```mermaid
flowchart TD
    subgraph Policies["IAM Policies"]
        AWS_Managed[AWS Managed]
        Customer[Customer Managed]
        Inline[Inline Policies]
    end
    subgraph Entities["Attached To"]
        Users[Users]
        Groups[Groups]
        Roles[Roles]
    end
    AWS_Managed --> Entities
    Customer --> Entities
    Inline --> Entities
    Users <-->|Membership| Groups
```

## Hands-on Implementation

### Create Developer Group dengan Least Privilege

```bash
# Create developers group
aws iam create-group --group-name Developers
```

Custom policy untuk developers (`developer-policy.json`):

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "EC2ReadOnly",
            "Effect": "Allow",
            "Action": ["ec2:Describe*", "ec2:Get*"],
            "Resource": "*"
        },
        {
            "Sid": "S3DevelopmentBucket",
            "Effect": "Allow",
            "Action": ["s3:GetObject", "s3:PutObject", "s3:DeleteObject", "s3:ListBucket"],
            "Resource": ["arn:aws:s3:::company-dev-*", "arn:aws:s3:::company-dev-*/*"]
        },
        {
            "Sid": "DenyProductionAccess",
            "Effect": "Deny",
            "Action": "*",
            "Resource": ["arn:aws:s3:::company-prod-*", "arn:aws:s3:::company-prod-*/*"]
        }
    ]
}
```

```bash
# Create and attach the policy
aws iam create-policy \
    --policy-name DeveloperPolicy \
    --policy-document file://developer-policy.json

aws iam attach-group-policy \
    --group-name Developers \
    --policy-arn arn:aws:iam::ACCOUNT_ID:policy/DeveloperPolicy
```

### Create IAM Role untuk EC2

```bash
# Create the role with trust policy
aws iam create-role \
    --role-name EC2-S3-ReadOnly-Role \
    --assume-role-policy-document '{
        "Version": "2012-10-17",
        "Statement": [{
            "Effect": "Allow",
            "Principal": {"Service": "ec2.amazonaws.com"},
            "Action": "sts:AssumeRole"
        }]
    }'

# Attach S3 read-only policy
aws iam attach-role-policy \
    --role-name EC2-S3-ReadOnly-Role \
    --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess

# Create instance profile dan add role
aws iam create-instance-profile \
    --instance-profile-name EC2-S3-ReadOnly-Profile

aws iam add-role-to-instance-profile \
    --instance-profile-name EC2-S3-ReadOnly-Profile \
    --role-name EC2-S3-ReadOnly-Role
```

### Setup Password Policy

```bash
aws iam update-account-password-policy \
    --minimum-password-length 14 \
    --require-symbols \
    --require-numbers \
    --require-uppercase-characters \
    --require-lowercase-characters \
    --allow-users-to-change-password \
    --max-password-age 90 \
    --password-reuse-prevention 12
```

## IAM Best Practices Checklist

### 🔐 Root Account Security

| Practice | Priority |
|----------|----------|
| Enable MFA (passkey/security key preferred) | Critical |
| Delete root access keys | Critical |
| Use root only for account-level tasks | Critical |
| Set up alternate contact info | High |

### 👤 Human User Access (Federation)

| Practice | Priority |
|----------|----------|
| Use IAM Identity Center (SSO) untuk human users | Critical |
| Federate dengan identity provider (IdP) | Critical |
| Gunakan temporary credentials via federation | Critical |
| Enable phishing-resistant MFA (passkeys/security keys) | Critical |
| Hindari membuat IAM users untuk human access | High |

### 🤖 Workload Access

| Practice | Priority |
|----------|----------|
| Use IAM roles untuk workloads di AWS (EC2, Lambda, ECS) | Critical |
| Use IAM Roles Anywhere untuk workloads di luar AWS | High |
| Gunakan temporary credentials, hindari long-term access keys | Critical |

### 📜 Policy Design

| Practice | Priority |
|----------|----------|
| Apply least privilege principle | Critical |
| Start dengan AWS managed policies, lalu refine | High |
| Use IAM Access Analyzer untuk generate least-privilege policies | High |
| Use conditions in policies untuk restrict access | Medium |
| Regularly review dan remove unused permissions | High |

### 📊 Monitoring & Audit

| Practice | Priority |
|----------|----------|
| Enable CloudTrail (all regions) | Critical |
| Use IAM Access Analyzer | High |
| Monitor with CloudWatch | High |
| Set up alerts for root login | Critical |

## Modern IAM: Federation & IAM Identity Center

AWS secara resmi merekomendasikan: **"Require human users to use federation with an identity provider to access AWS using temporary credentials."**

### Traditional vs Modern Approach

| Aspek | ❌ Traditional (Legacy) | ✅ Modern (Recommended) |
|-------|------------------------|------------------------|
| Method | Create IAM Users per person | IAM Identity Center + Federation |
| Credentials | Long-term (password + access keys) | Temporary (auto-rotation) |
| MFA | Password + MFA per user | SSO login, centralized MFA |
| Management | Per-account users | Central identity store |
| Rotation | Manual | Automatic |

```mermaid
flowchart TB
    IdP[Identity Provider<br/>Okta, Azure AD, Google] -->|SAML/OIDC| IC[IAM Identity Center]
    IC --> Dev[Dev Account<br/>Permission Set: Admin]
    IC --> Staging[Staging Account<br/>Permission Set: Deploy]
    IC --> Prod[Production Account<br/>Permission Set: ReadOnly]
```

### Kapan Masih Pakai IAM Users

- Workloads yang tidak bisa pakai IAM roles
- Third-party tools yang butuh access keys
- Emergency/break-glass access

### IAM Roles Anywhere

Untuk workloads di on-premise atau cloud lain, gunakan **IAM Roles Anywhere** — temporary credentials tanpa access keys menggunakan X.509 certificates.

### Permissions Boundaries

Permissions boundaries memungkinkan delegation permission management ke developers tanpa risiko privilege escalation:

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "AllowSelectedServices",
            "Effect": "Allow",
            "Action": ["s3:*", "logs:*", "lambda:*", "dynamodb:*"],
            "Resource": "*"
        },
        {
            "Sid": "DenyIAMChanges",
            "Effect": "Deny",
            "Action": [
                "iam:CreateUser", "iam:DeleteUser",
                "iam:CreateRole", "iam:DeleteRole",
                "iam:AttachRolePolicy",
                "iam:PutRolePermissionsBoundary"
            ],
            "Resource": "*"
        }
    ]
}
```

## Useful IAM CLI Commands

```bash
# Generate credential report
aws iam generate-credential-report
aws iam get-credential-report --output text --query Content | base64 -d

# Find unused access keys (older than 90 days)
aws iam list-users --query 'Users[*].UserName' --output text | \
while read user; do
    aws iam list-access-keys --user-name $user \
        --query "AccessKeyMetadata[?CreateDate<='$(date -v-90d +%Y-%m-%d)']"
done

# Simulate policy (test if action is allowed)
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::ACCOUNT_ID:user/USERNAME \
    --action-names s3:GetObject \
    --resource-arns arn:aws:s3:::my-bucket/my-object

# Validate policy dengan IAM Access Analyzer
aws accessanalyzer validate-policy \
    --policy-document file://my-policy.json \
    --policy-type IDENTITY_POLICY
```

## Troubleshooting

### Access Denied Error

**Error:** `User is not authorized to perform: xxx:Action`

```bash
# Check user's policies
aws iam list-attached-user-policies --user-name myuser
aws iam list-groups-for-user --user-name myuser

# Simulate the action
aws iam simulate-principal-policy \
    --policy-source-arn arn:aws:iam::123456789012:user/myuser \
    --action-names xxx:Action
```

**Solusi:** Verify policy allows the action, check for explicit Deny statements, verify resource ARN matches.

### MFA Required but Not Provided

```bash
# Get session token with MFA
aws sts get-session-token \
    --serial-number arn:aws:iam::ACCOUNT_ID:mfa/USERNAME \
    --token-code 123456

# Export temporary credentials
export AWS_ACCESS_KEY_ID=ASIA...
export AWS_SECRET_ACCESS_KEY=...
export AWS_SESSION_TOKEN=...
```

### Invalid Principal in Trust Policy

**Solusi:** Verify service name (e.g., `ec2.amazonaws.com`), check account ID format, ensure ARN syntax is valid.

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI adalah perusahaan e-commerce dengan 5 DevOps engineers yang perlu setup AWS account aman dari awal. Sebelumnya semua engineer menggunakan root account credentials yang di-share via Slack, tanpa MFA dan audit trail.

### Apa yang Dilakukan

- Mengamankan root account dengan MFA dan menghapus access keys
- Membuat IAM groups (DevOps-Admin dan DevOps-Team) dengan least privilege policies
- Implement MFA enforcement policy untuk semua users
- Setup password policy (min 14 chars, rotation 90 hari)
- Enable CloudTrail untuk audit logging
- Membuat service roles untuk EC2 dan CI/CD pipeline

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Users dengan MFA | 0% | 100% | +100% |
| Shared credentials | 5 | 0 | Eliminated |
| Root account usage | Daily | Never | Secured |
| Audit trail coverage | 0% | 100% | Full visibility |
| Onboarding time | 2 days | 30 min | 96% faster |
| Security incidents | 2/month | 0 | Zero incidents |

### Lessons Learned

- Start dengan IAM dari Day 1 — migrasi dari shared credentials lebih sulit daripada setup dari awal
- MFA is non-negotiable — setelah satu insiden access key terexpose di GitHub, TSI mewajibkan MFA untuk semua users
- Groups lebih mudah dikelola daripada individual policies saat team berkembang
- Document everything — runbook untuk onboarding/offboarding mempercepat proses dari 2 hari menjadi 30 menit
- Regular audits — monthly credential report review membantu identify unused access keys

## Selanjutnya

Artikel berikutnya: [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/) — mendesain VPC production-ready dengan subnets, route tables, dan NAT Gateway.

Topik terkait:
- [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM Identity Center Getting Started](https://docs.aws.amazon.com/singlesignon/latest/userguide/getting-started.html)
- [AWS Security Hub](https://docs.aws.amazon.com/securityhub/latest/userguide/what-is-securityhub.html)

## Referensi

1. [AWS IAM Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/)
2. [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
3. [IAM Identity Center (SSO)](https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.html)
4. [IAM Roles Anywhere](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html)
5. [IAM Access Analyzer](https://docs.aws.amazon.com/IAM/latest/UserGuide/what-is-access-analyzer.html)
6. [Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html)
7. [Service Control Policies (SCPs)](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.html)

---

## Navigasi Series

➡️ **Selanjutnya:** [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
