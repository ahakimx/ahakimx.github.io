---
layout: post
title: "Belajar AWS #4: S3 Storage"
date: 2026-07-03T09:00:00+0700
description: "Panduan S3 storage: lifecycle policies, versioning, encryption, dan cost optimization untuk mengelola object storage di AWS secara efisien."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-foundation
  - s3
image:
  path: https://picsum.photos/id/5/1920/1280.webp
  alt: Belajar AWS - S3 Storage lifecycle policies dan cost optimization
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #4 dari 14 dalam seri Belajar AWS | Level: Foundation

Amazon S3 (Simple Storage Service) adalah object storage yang highly scalable dan durable — backbone untuk menyimpan data di AWS. Artikel ini membahas lifecycle policies, versioning, encryption, storage classes, dan cost optimization strategies yang langsung bisa diterapkan di production.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/).

## Prerequisites

- AWS Account dengan IAM user yang sudah di-setup ([Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/))
- AWS CLI configured
- Basic understanding tentang EC2 dan VPC ([Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/), [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/))

## Konsep Dasar S3

### Key Concepts

| Concept | Description |
|---------|-------------|
| **Bucket** | Container untuk objects |
| **Object** | File + metadata |
| **Key** | Unique identifier (path) |
| **Version ID** | Unique ID untuk setiap version |
| **Storage Class** | Tier penyimpanan dengan harga berbeda |

S3 menyediakan strong read-after-write consistency untuk semua operasi — artinya setelah PUT berhasil, GET langsung mengembalikan data terbaru.

## Storage Classes

S3 menyediakan beberapa storage class dengan trade-off antara harga, availability, dan retrieval time:

```mermaid
flowchart TD
    A[Data Masuk S3] --> B{Access Pattern?}
    B -->|Sering diakses| C[S3 Standard<br/>$0.023/GB]
    B -->|Tidak pasti| D[S3 Intelligent-Tiering<br/>Auto-tiering]
    B -->|Jarang diakses| E{Butuh multi-AZ?}
    E -->|Ya| F[S3 Standard-IA<br/>$0.0125/GB]
    E -->|Tidak| G[S3 One Zone-IA<br/>$0.01/GB]
    B -->|Archive| H{Retrieval speed?}
    H -->|Milidetik| I[Glacier Instant Retrieval<br/>$0.004/GB]
    H -->|Jam| J[Glacier Deep Archive<br/>$0.00099/GB]
```

### Perbandingan Storage Classes

| Storage Class | Harga/GB | Min Duration | Retrieval | Use Case |
|---------------|----------|--------------|-----------|----------|
| Standard | $0.023 | - | Instant | Hot data, frequently accessed |
| Intelligent-Tiering | Auto | - | Instant | Unknown access patterns |
| Standard-IA | $0.0125 | 30 days | Instant | Infrequent, multi-AZ |
| One Zone-IA | $0.01 | 30 days | Instant | Infrequent, single-AZ |
| Glacier Instant | $0.004 | 90 days | Milliseconds | Archive, instant access |
| Glacier Deep Archive | $0.00099 | 180 days | 12 hours | Long-term compliance |

> 💰 Semua storage class memiliki durability 99.999999999% (11 nines). Perbedaan utama ada di availability dan retrieval time.

## Hands-on Implementation

### Create Bucket dengan Versioning

```bash
BUCKET_NAME="company-data-$(date +%s)"

# Create bucket
aws s3api create-bucket \
    --bucket $BUCKET_NAME \
    --region ap-southeast-1 \
    --create-bucket-configuration LocationConstraint=ap-southeast-1

# Enable versioning
aws s3api put-bucket-versioning \
    --bucket $BUCKET_NAME \
    --versioning-configuration Status=Enabled
```

### Enable Server-Side Encryption

```bash
# Enable default encryption (SSE-S3)
aws s3api put-bucket-encryption \
    --bucket $BUCKET_NAME \
    --server-side-encryption-configuration '{
        "Rules": [{
            "ApplyServerSideEncryptionByDefault": {
                "SSEAlgorithm": "AES256"
            },
            "BucketKeyEnabled": true
        }]
    }'
```

### Block Public Access

```bash
aws s3api put-public-access-block \
    --bucket $BUCKET_NAME \
    --public-access-block-configuration '{
        "BlockPublicAcls": true,
        "IgnorePublicAcls": true,
        "BlockPublicPolicy": true,
        "RestrictPublicBuckets": true
    }'
```

> 🔐 Selalu block public access by default. Gunakan CloudFront + OAI jika perlu serve content ke public.

### Lifecycle Policy

Lifecycle policies otomatis memindahkan objects ke storage class yang lebih murah berdasarkan umur:

```bash
aws s3api put-bucket-lifecycle-configuration \
    --bucket $BUCKET_NAME \
    --lifecycle-configuration '{
        "Rules": [
            {
                "ID": "TransitionToIA",
                "Status": "Enabled",
                "Filter": {"Prefix": "logs/"},
                "Transitions": [
                    {"Days": 30, "StorageClass": "STANDARD_IA"},
                    {"Days": 90, "StorageClass": "GLACIER"}
                ],
                "Expiration": {"Days": 365}
            },
            {
                "ID": "DeleteOldVersions",
                "Status": "Enabled",
                "Filter": {"Prefix": ""},
                "NoncurrentVersionExpiration": {"NoncurrentDays": 30}
            }
        ]
    }'
```

### Bucket Policy — Enforce HTTPS

```bash
aws s3api put-bucket-policy \
    --bucket $BUCKET_NAME \
    --policy '{
        "Version": "2012-10-17",
        "Statement": [
            {
                "Sid": "EnforceHTTPS",
                "Effect": "Deny",
                "Principal": "*",
                "Action": "s3:*",
                "Resource": [
                    "arn:aws:s3:::'$BUCKET_NAME'",
                    "arn:aws:s3:::'$BUCKET_NAME'/*"
                ],
                "Condition": {
                    "Bool": {"aws:SecureTransport": "false"}
                }
            }
        ]
    }'
```

## Best Practices

- **Enable versioning** untuk critical data — proteksi dari accidental delete dan overwrite
- **Lifecycle policies wajib** — tanpa lifecycle, logs dan old versions menumpuk tanpa batas
- **Block public access by default** — gunakan CloudFront untuk public content delivery
- **Encryption selalu aktif** — SSE-S3 (AES-256) sebagai minimum, SSE-KMS untuk compliance
- **S3 Intelligent-Tiering** untuk data dengan access pattern yang tidak diketahui
- **Abort incomplete multipart uploads** — set lifecycle rule untuk cleanup setelah 7 hari
- **VPC Endpoint untuk S3** — menghindari NAT Gateway charges untuk traffic ke S3

### Cost Optimization

| Strategy | Potential Savings |
|----------|-------------------|
| Lifecycle ke Glacier | Hingga 95% |
| S3 Intelligent-Tiering | Automatic optimization |
| Delete incomplete multipart uploads | Variable |
| S3 Select (query tanpa download) | Reduce data transfer |
| VPC Endpoint | Eliminate NAT charges |

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI sebagai e-commerce platform menyimpan jutaan product images dari 10,000+ sellers dengan pertumbuhan 500GB/bulan. Semua data awalnya disimpan di S3 Standard tanpa lifecycle policies — logs tidak pernah dihapus, tidak ada versioning, dan encryption belum aktif.

### Apa yang Dilakukan

- Implementasi multi-bucket strategy: pisahkan images, uploads, logs, dan backups ke bucket terpisah
- Setup lifecycle policies per bucket sesuai access pattern (Standard → IA → Glacier → Delete)
- Enable versioning dengan 30-day noncurrent version expiration
- Aktifkan SSE-S3 encryption dan block public access di semua buckets
- Deploy CloudFront di depan images bucket untuk reduce latency dan S3 request costs
- Implementasi Object Lock (compliance mode, 7 tahun) untuk database backups

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Monthly Storage Cost | $200 | $96 | -52% |
| Total Storage | 8.5TB | 6.1TB | -28% (cleaned logs) |
| Data Loss Incidents | 2/tahun | 0 | Zero loss |
| Compliance Status | Failed | Passed | Audit passed |
| Image Retrieval Time | 50ms | 20ms | -60% (CloudFront) |

### Lessons Learned

- **Lifecycle policies = penghematan terbesar** — TSI hemat 52% hanya dengan lifecycle. Logs yang tidak pernah dihapus adalah waste terbesar
- **Versioning menyelamatkan data** — berhasil recover 500+ images yang accidentally deleted oleh script bug
- **Pisahkan bucket berdasarkan access pattern** — mixing hot dan cold data membuat lifecycle policies terlalu kompleks
- **Object Lock untuk compliance** — memenuhi requirement "immutable backups" untuk PCI-DSS audit
- **CloudFront + S3 = fast & cheap** — reduce latency dari 50ms ke 20ms sekaligus kurangi S3 request costs

## Selanjutnya

Artikel berikutnya: [Belajar AWS #5: Networking Fundamentals](/posts/belajar-aws-5-networking-fundamentals/) — load balancing, Route 53, dan networking patterns untuk production workloads.

Topik terkait:
- [S3 Security Best Practices](https://docs.aws.amazon.com/AmazonS3/latest/userguide/security-best-practices.html)
- [S3 Cost Optimization with Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
- [CloudFront + S3 Origin Access](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

## Referensi

1. [Amazon S3 Documentation](https://docs.aws.amazon.com/s3/)
2. [S3 Storage Classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
3. [S3 Lifecycle Configuration](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lifecycle-mgmt.html)
4. [S3 Versioning](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
5. [S3 Pricing](https://aws.amazon.com/s3/pricing/)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/)

➡️ **Selanjutnya:** [Belajar AWS #5: Networking Fundamentals](/posts/belajar-aws-5-networking-fundamentals/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
