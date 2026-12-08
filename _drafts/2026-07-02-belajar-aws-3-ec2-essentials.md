---
layout: post
title: "Belajar AWS #3: EC2 Essentials"
date: 2026-07-02T09:00:00+0700
description: "Panduan lengkap EC2: instance types, AMI, security groups, auto scaling, dan cost optimization untuk production workloads di AWS."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-foundation
  - ec2
image:
  path: https://picsum.photos/id/4/1920/1280.webp
  alt: Belajar AWS - EC2 Essentials untuk production workloads
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #3 dari 14 dalam seri Belajar AWS | Level: Foundation

Amazon EC2 (Elastic Compute Cloud) adalah backbone compute di AWS. Di artikel ini, kita membahas cara memilih instance type yang tepat, membuat AMI, mengkonfigurasi security groups, dan menerapkan auto scaling untuk production workloads yang cost-effective.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/).

## Prerequisites

- AWS Account dengan IAM user yang sudah di-setup ([Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/))
- VPC sudah di-setup ([Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/))
- AWS CLI configured

## Konsep Dasar EC2

### Key Components

| Component | Description |
|-----------|-------------|
| **Instance** | Virtual server |
| **AMI** | Amazon Machine Image (OS template) |
| **Instance Type** | CPU, memory, storage, network capacity |
| **Security Group** | Virtual firewall |
| **Key Pair** | SSH authentication |
| **EBS** | Block storage volumes |

### EC2 Lifecycle

```mermaid
flowchart LR
    A[Pending] --> B[Running]
    B --> C[Stopping]
    C --> D[Stopped]
    B --> E[Terminated]
    D --> E
```

Instance bisa di-stop dan di-start kembali (EBS-backed), atau langsung di-terminate jika sudah tidak diperlukan.

## Instance Types

### Naming Convention

Format penamaan EC2 instance type: `m5.xlarge`

| Bagian | Contoh | Keterangan |
|--------|--------|------------|
| Family | `m` | m=general, c=compute, r=memory, t=burstable |
| Generation | `5` | Newer = better price/performance |
| Size | `xlarge` | nano, micro, small, medium, large, xlarge, 2xlarge... |

### Instance Families

| Family | Use Case | Example |
|--------|----------|---------|
| **T3/T3a** | Burstable, dev/test | Web servers, small DBs |
| **M6i/M7i** | General purpose | App servers, medium DBs |
| **C6i/C7i** | Compute optimized | Batch processing, gaming |
| **R6i/R7i** | Memory optimized | In-memory caching, big data |
| **I3/I4i** | Storage optimized | Data warehousing |
| **G4/G5** | GPU instances | ML training, graphics |

> 💡 Gunakan T3a (AMD) sebagai alternatif T3 — spesifikasi sama, 10% lebih murah.

### Pricing Models

| Model | Discount | Commitment | Use Case |
|-------|----------|------------|----------|
| On-Demand | 0% | None | Short-term, unpredictable |
| Reserved | 30-72% | 1-3 years | Steady-state workloads |
| Spot | Up to 90% | None | Fault-tolerant, flexible |
| Savings Plans | Up to 72% | 1-3 years | Flexible commitment |

> 💰 Production baseline gunakan Reserved Instance, variable load gunakan Spot, dan workload baru yang belum jelas pattern-nya gunakan On-Demand.

## Hands-on Implementation

### Create Key Pair

```bash
aws ec2 create-key-pair \
    --key-name production-key \
    --query 'KeyMaterial' \
    --output text > ~/.ssh/production-key.pem

chmod 400 ~/.ssh/production-key.pem
```

### Find Latest AMI

```bash
AMI_ID=$(aws ec2 describe-images \
    --owners amazon \
    --filters "Name=name,Values=al2023-ami-2023*-x86_64" \
              "Name=state,Values=available" \
    --query 'sort_by(Images, &CreationDate)[-1].ImageId' \
    --output text)

echo "AMI ID: $AMI_ID"
```

### Launch EC2 Instance

```bash
INSTANCE_ID=$(aws ec2 run-instances \
    --image-id $AMI_ID \
    --instance-type t3.medium \
    --key-name production-key \
    --subnet-id $PRIVATE_SUBNET_A \
    --security-group-ids $APP_SG \
    --iam-instance-profile Name=EC2-S3-ReadOnly-Profile \
    --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=app-server-1}]' \
    --user-data file://user-data.sh \
    --query 'Instances[0].InstanceId' \
    --output text)

echo "Instance ID: $INSTANCE_ID"
```

### User Data Script

```bash
#!/bin/bash
yum update -y
yum install -y docker
systemctl start docker
systemctl enable docker
usermod -aG docker ec2-user

# Install CloudWatch agent
yum install -y amazon-cloudwatch-agent
```

### Create Launch Template

```bash
aws ec2 create-launch-template \
    --launch-template-name app-server-template \
    --version-description "v1" \
    --launch-template-data '{
        "ImageId": "'$AMI_ID'",
        "InstanceType": "t3.medium",
        "KeyName": "production-key",
        "SecurityGroupIds": ["'$APP_SG'"],
        "IamInstanceProfile": {"Name": "EC2-S3-ReadOnly-Profile"},
        "TagSpecifications": [{
            "ResourceType": "instance",
            "Tags": [{"Key": "Name", "Value": "app-server"}]
        }],
        "MetadataOptions": {
            "HttpTokens": "required",
            "HttpEndpoint": "enabled"
        }
    }'
```

> 🔐 Selalu set `HttpTokens: required` untuk enforce IMDSv2 dan mencegah SSRF attacks.

## Best Practices

- Gunakan **Launch Templates** (bukan Launch Configurations yang sudah legacy)
- Enable **IMDSv2** (`HttpTokens: required`) di semua instances
- Gunakan **IAM roles** — jangan simpan access keys di instance
- Enable **detailed monitoring** untuk production workloads
- Gunakan **EBS-optimized instances** untuk consistent I/O performance
- Implement **tagging strategy** yang konsisten (Name, Environment, Application, ManagedBy)
- Prefer **SSM Session Manager** daripada SSH — eliminasi kebutuhan bastion host

> ⚠️ Jangan pernah open SSH (port 22) ke `0.0.0.0/0`. Gunakan SSM Session Manager atau batasi akses ke IP tertentu.

## Auto Scaling

Auto Scaling Group (ASG) memungkinkan EC2 instances scale secara otomatis berdasarkan demand.

```mermaid
flowchart TD
    ALB[Application Load Balancer] --> ASG[Auto Scaling Group]
    ASG --> AZA[AZ-A Instances]
    ASG --> AZB[AZ-B Instances]
    ASG --> AZC[AZ-C Instances]
    
    SP[Scaling Policies] --> ASG
    SP --> TT[Target Tracking<br/>CPU 60%]
    SP --> SS[Scheduled Scaling<br/>Peak Hours]
```

Konfigurasi ASG yang umum:
- **Min size**: 2 (high availability)
- **Desired capacity**: sesuai baseline traffic
- **Max size**: sesuai peak capacity yang dibutuhkan
- **Health check type**: ELB (lebih reliable dari EC2 health check)

### Mixed Instances Policy

Kombinasi On-Demand dan Spot instances untuk cost optimization:

```hcl
mixed_instances_policy {
  instances_distribution {
    on_demand_base_capacity                  = 2
    on_demand_percentage_above_base_capacity = 20
    spot_allocation_strategy                 = "capacity-optimized"
  }
}
```

Dengan konfigurasi ini, 2 instance pertama selalu On-Demand (baseline), sisanya 80% Spot untuk penghematan signifikan.

## Troubleshooting

### Instance Stuck in Pending

- Check subnet masih punya available IP addresses
- Verify IAM role/instance profile exists
- Check EC2 service quotas di region tersebut

### Can't Connect via SSH

```bash
# Check instance status
aws ec2 describe-instance-status --instance-ids $INSTANCE_ID

# Check security group rules
aws ec2 describe-security-groups --group-ids $APP_SG
```

Pastikan: security group allow inbound port 22, instance punya public IP (jika akses dari internet), dan key pair sesuai.

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI perlu deploy aplikasi monolith (Node.js, 500K daily users) ke EC2 setelah VPC siap. Dengan traffic yang bervariasi (peak saat lunch dan evening), mereka membutuhkan compute infrastructure yang scalable dan cost-effective.

### Apa yang Dilakukan

- Migrasi dari single m5.2xlarge (over-provisioned) ke Auto Scaling Group dengan t3.medium
- Implementasi mixed instances policy: 80% Spot, 20% On-Demand dengan 2 On-Demand base capacity
- Setup scheduled scaling untuk predictable traffic patterns (lunch peak, evening peak)
- Enable IMDSv2, EBS encryption, dan SSM Session Manager di semua instances
- Deploy CloudWatch Agent untuk custom metrics (CPU, memory, disk)

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Availability | 99.5% | 99.99% | +0.49% |
| Monthly Cost | $280 | $180 | -36% |
| Deployment Downtime | 30 min | 0 min | -100% |
| Response Time (p99) | 500ms | 180ms | -64% |

### Lessons Learned

- **Right-sizing matters** — load testing menunjukkan t3.medium cukup untuk workload TSI, savings 70% per instance dibanding m5.2xlarge
- **Spot instances are gold** — dengan capacity-optimized strategy, interruption rate < 5% dan savings up to 90%
- **Scheduled scaling saves money** — predictable traffic pattern memungkinkan proactive scaling, lebih efisien dari reactive scaling
- **IMDSv2 is critical** — wajib untuk prevent SSRF attacks, sekarang default di semua launch templates
- **SSM Session Manager > SSH** — eliminasi bastion host dan SSH key management, plus full audit trail

## Selanjutnya

Artikel berikutnya: [Belajar AWS #4: S3 Storage](/posts/belajar-aws-4-s3-storage/) — membahas object storage, lifecycle policies, dan cost optimization untuk data management.

Topik terkait:
- [EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/) — referensi lengkap semua instance families
- [Auto Scaling Best Practices](https://docs.aws.amazon.com/autoscaling/ec2/userguide/auto-scaling-benefits.html) — panduan AWS untuk ASG
- [EC2 Spot Instances](https://aws.amazon.com/ec2/spot/) — detail pricing dan best practices Spot

## Referensi

1. [Amazon EC2 Instance Types](https://aws.amazon.com/ec2/instance-types/)
2. [EC2 Best Practices](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-best-practices.html)
3. [Auto Scaling User Guide](https://docs.aws.amazon.com/autoscaling/ec2/userguide/what-is-amazon-ec2-auto-scaling.html)
4. [EC2 Pricing](https://aws.amazon.com/ec2/pricing/)
5. [IMDSv2 Documentation](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-instance-metadata-service.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/)

➡️ **Selanjutnya:** [Belajar AWS #4: S3 Storage](/posts/belajar-aws-4-s3-storage/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
