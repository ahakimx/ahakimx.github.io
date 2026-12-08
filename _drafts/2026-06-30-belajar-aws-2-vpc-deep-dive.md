---
layout: post
title: "Belajar AWS #2: VPC Deep Dive"
date: 2026-06-30T09:00:00+0700
description: "Pelajari cara mendesain VPC production-ready dengan subnets, route tables, NAT Gateway, dan security groups untuk infrastruktur AWS yang aman."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-foundation
  - vpc
image:
  path: https://picsum.photos/id/3/1920/1280.webp
  alt: Belajar AWS - VPC Deep Dive dan networking fundamentals
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #2 dari 14 dalam seri Belajar AWS | Level: Foundation

Virtual Private Cloud (VPC) adalah fondasi networking di AWS. Tanpa VPC yang didesain dengan benar, semua service yang kita deploy — EC2, EKS, RDS — tidak akan memiliki isolasi dan keamanan yang memadai. Artikel ini membahas cara mendesain dan mengimplementasikan VPC production-ready dengan subnets, route tables, internet gateway, dan NAT gateway.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/).

## Prerequisites

- AWS Account dengan IAM user yang sudah di-configure ([Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/))
- AWS CLI configured
- Basic networking knowledge (IP addressing, CIDR notation)

## Konsep Dasar VPC

### Apa itu VPC?

VPC adalah virtual network yang terisolasi di AWS cloud. Anda punya kontrol penuh atas IP range, subnets, route tables, dan network gateways.

### Key Components

| Component | Deskripsi | Use Case |
|-----------|-----------|----------|
| **VPC** | Virtual network container | Isolasi environment |
| **Subnet** | Segment dari VPC CIDR | Public/Private separation |
| **Route Table** | Rules untuk traffic routing | Control traffic flow |
| **Internet Gateway** | Gateway ke internet | Public internet access |
| **NAT Gateway** | Outbound internet untuk private subnet | Updates, API calls |
| **Security Group** | Stateful firewall di instance level | Allow/deny traffic |
| **NACL** | Stateless firewall di subnet level | Additional security layer |
| **VPC Endpoint** | Private connection ke AWS services | Akses S3/DynamoDB tanpa internet |
| **VPC Flow Logs** | Capture IP traffic logs | Network monitoring |

### CIDR Notation

VPC menggunakan CIDR blocks untuk mendefinisikan IP range:

| CIDR | Total IPs | Contoh Penggunaan |
|------|-----------|-------------------|
| 10.0.0.0/16 | 65,536 | VPC utama |
| 10.0.1.0/24 | 256 | Public Subnet AZ-a |
| 10.0.2.0/24 | 256 | Public Subnet AZ-b |
| 10.0.10.0/24 | 256 | Private Subnet AZ-a |
| 10.0.20.0/24 | 256 | Private Subnet AZ-b |
| 10.0.100.0/24 | 256 | Database Subnet |

### Security Groups vs NACLs

| Karakteristik | Security Group | Network ACL |
|---------------|---------------|-------------|
| Level | Instance level | Subnet level |
| Rule type | Allow rules only | Allow AND Deny rules |
| Evaluasi | Semua rules dievaluasi | Berurutan sampai match |
| Return traffic | Otomatis allowed (stateful) | Harus explicitly allowed (stateless) |
| Default | Deny all inbound, allow all outbound | Allow all inbound & outbound |

```mermaid
flowchart LR
    A[Internet] --> B[Route Table]
    B --> C[NACL<br/>Subnet Level<br/>Stateless]
    C --> D[Security Group<br/>Instance Level<br/>Stateful]
    D --> E[EC2 Instance]
```

> 💡 **AWS Recommendation:** Security Groups sebagai primary mechanism, NACLs sebagai secondary control (defense-in-depth). NACLs berguna untuk deny specific traffic atau sebagai subnet-level guardrails.

### NAT Gateway Types

AWS menyediakan 3 mode NAT Gateway:

| Type | Connectivity | Use Case |
|------|-------------|----------|
| **Public (Zonal)** | Internet via IGW | Default, outbound internet per-AZ |
| **Private (Zonal)** | VPC-to-VPC atau on-premises | Transit Gateway, tanpa internet |
| **Regional (NEW)** | Internet via auto-managed IGW route | Auto multi-AZ HA, simplified setup |

> 💡 **Regional NAT Gateway** adalah opsi terbaru yang di-recommend untuk production. Auto-expand ke multiple AZs, support hingga 32 IP per AZ, dan HA by default tanpa manual management.

## VPC Architecture

### Production-Ready VPC Design

```mermaid
flowchart TB
    subgraph VPC["VPC (10.0.0.0/16)"]
        subgraph AZA["Availability Zone A"]
            PubA["Public Subnet<br/>10.0.1.0/24<br/>ALB, NAT GW"]
            PrivA["Private Subnet<br/>10.0.10.0/24<br/>App Server, EKS"]
            DBA["Database Subnet<br/>10.0.100.0/24<br/>RDS Primary"]
        end
        subgraph AZB["Availability Zone B"]
            PubB["Public Subnet<br/>10.0.2.0/24<br/>ALB, NAT GW"]
            PrivB["Private Subnet<br/>10.0.20.0/24<br/>App Server, EKS"]
            DBB["Database Subnet<br/>10.0.200.0/24<br/>RDS Standby"]
        end
    end

    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --> PubA
    IGW --> PubB
    PubA --> PrivA
    PubB --> PrivB
    PrivA --> DBA
    PrivB --> DBB
```

### Traffic Flow

```mermaid
flowchart TD
    Internet((Internet)) --> IGW[Internet Gateway]
    IGW --> ALB[Application Load Balancer]
    ALB -->|Public Subnet| App[App Servers]
    App -->|Private Subnet| DB[(Database)]
    App --> NAT[NAT Gateway]
    NAT --> IGW

    subgraph VPC
        subgraph Public
            ALB
            NAT
        end
        subgraph Private
            App
        end
        subgraph Database
            DB
        end
    end
```

**Routing rules:**
- Public Route Table: `0.0.0.0/0 → Internet Gateway`
- Private Route Table: `0.0.0.0/0 → NAT Gateway`
- Database Route Table: No internet route (isolated)

## Hands-on Implementation

### Step 1: Create VPC

```bash
# Create VPC
VPC_ID=$(aws ec2 create-vpc \
    --cidr-block 10.0.0.0/16 \
    --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=production-vpc}]' \
    --query 'Vpc.VpcId' \
    --output text)

# Enable DNS hostnames & support
aws ec2 modify-vpc-attribute \
    --vpc-id $VPC_ID \
    --enable-dns-hostnames '{"Value":true}'

aws ec2 modify-vpc-attribute \
    --vpc-id $VPC_ID \
    --enable-dns-support '{"Value":true}'
```

### Step 2: Create Internet Gateway

```bash
# Create dan attach IGW
IGW_ID=$(aws ec2 create-internet-gateway \
    --tag-specifications 'ResourceType=internet-gateway,Tags=[{Key=Name,Value=production-igw}]' \
    --query 'InternetGateway.InternetGatewayId' \
    --output text)

aws ec2 attach-internet-gateway \
    --internet-gateway-id $IGW_ID \
    --vpc-id $VPC_ID
```

### Step 3: Create Subnets

```bash
# Public Subnet AZ-a
PUBLIC_SUBNET_A=$(aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.1.0/24 \
    --availability-zone ap-southeast-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=public-subnet-a}]' \
    --query 'Subnet.SubnetId' \
    --output text)

# Private Subnet AZ-a
PRIVATE_SUBNET_A=$(aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.10.0/24 \
    --availability-zone ap-southeast-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=private-subnet-a}]' \
    --query 'Subnet.SubnetId' \
    --output text)

# Database Subnet AZ-a
DB_SUBNET_A=$(aws ec2 create-subnet \
    --vpc-id $VPC_ID \
    --cidr-block 10.0.100.0/24 \
    --availability-zone ap-southeast-1a \
    --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=db-subnet-a}]' \
    --query 'Subnet.SubnetId' \
    --output text)

# Enable auto-assign public IP untuk public subnets
aws ec2 modify-subnet-attribute \
    --subnet-id $PUBLIC_SUBNET_A \
    --map-public-ip-on-launch
```

### Step 4: Create NAT Gateway

```bash
# Allocate Elastic IP
EIP_ALLOC=$(aws ec2 allocate-address \
    --domain vpc \
    --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=nat-eip}]' \
    --query 'AllocationId' \
    --output text)

# Create NAT Gateway di public subnet
NAT_GW_ID=$(aws ec2 create-nat-gateway \
    --subnet-id $PUBLIC_SUBNET_A \
    --allocation-id $EIP_ALLOC \
    --tag-specifications 'ResourceType=natgateway,Tags=[{Key=Name,Value=production-nat}]' \
    --query 'NatGateway.NatGatewayId' \
    --output text)

# Wait sampai available
aws ec2 wait nat-gateway-available --nat-gateway-ids $NAT_GW_ID
```

### Step 5: Configure Route Tables

```bash
# Public Route Table → Internet Gateway
PUBLIC_RT=$(aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=public-rt}]' \
    --query 'RouteTable.RouteTableId' \
    --output text)

aws ec2 create-route \
    --route-table-id $PUBLIC_RT \
    --destination-cidr-block 0.0.0.0/0 \
    --gateway-id $IGW_ID

aws ec2 associate-route-table --route-table-id $PUBLIC_RT --subnet-id $PUBLIC_SUBNET_A

# Private Route Table → NAT Gateway
PRIVATE_RT=$(aws ec2 create-route-table \
    --vpc-id $VPC_ID \
    --tag-specifications 'ResourceType=route-table,Tags=[{Key=Name,Value=private-rt}]' \
    --query 'RouteTable.RouteTableId' \
    --output text)

aws ec2 create-route \
    --route-table-id $PRIVATE_RT \
    --destination-cidr-block 0.0.0.0/0 \
    --nat-gateway-id $NAT_GW_ID

aws ec2 associate-route-table --route-table-id $PRIVATE_RT --subnet-id $PRIVATE_SUBNET_A
```

### Step 6: Create Security Groups

```bash
# ALB Security Group - allow HTTP/HTTPS dari internet
ALB_SG=$(aws ec2 create-security-group \
    --group-name alb-sg \
    --description "Security group for ALB" \
    --vpc-id $VPC_ID \
    --query 'GroupId' \
    --output text)

aws ec2 authorize-security-group-ingress \
    --group-id $ALB_SG \
    --protocol tcp --port 443 --cidr 0.0.0.0/0

# App Security Group - allow traffic hanya dari ALB
APP_SG=$(aws ec2 create-security-group \
    --group-name app-sg \
    --description "Security group for App servers" \
    --vpc-id $VPC_ID \
    --query 'GroupId' \
    --output text)

aws ec2 authorize-security-group-ingress \
    --group-id $APP_SG \
    --protocol tcp --port 8080 --source-group $ALB_SG

# Database Security Group - allow traffic hanya dari App
DB_SG=$(aws ec2 create-security-group \
    --group-name db-sg \
    --description "Security group for Database" \
    --vpc-id $VPC_ID \
    --query 'GroupId' \
    --output text)

aws ec2 authorize-security-group-ingress \
    --group-id $DB_SG \
    --protocol tcp --port 5432 --source-group $APP_SG
```

## Best Practices

### Network Design

- Gunakan minimal 2 AZ untuk production (high availability)
- Pisahkan public, private, dan database subnets (3-tier)
- Plan CIDR blocks dari awal — hindari overlap dengan on-premises atau VPC lain
- Gunakan **IPAM** untuk manage IP addresses di scale besar
- Tag semua resources secara konsisten

### Security

- **Security Groups** sebagai primary mechanism untuk access control
- **Network ACLs** sebagai secondary control (defense-in-depth)
- Enable **VPC Flow Logs** untuk monitoring traffic
- Gunakan **AWS PrivateLink** untuk akses AWS services via private IP
- Enable **GuardDuty** untuk threat detection via Flow Logs analysis

### Cost Optimization

| Resource | Cost | Optimization |
|----------|------|--------------|
| NAT Gateway | ~$0.045/hour + data | Gunakan Regional NAT GW atau NAT Instance untuk dev |
| VPC Gateway Endpoint | Free (S3, DynamoDB) | Selalu gunakan untuk S3/DynamoDB traffic |
| VPC Interface Endpoint | ~$0.01/hour + data | Gunakan untuk high-traffic services (ECR, CloudWatch) |
| Elastic IP | Free jika attached | Release unused EIPs |

> 💰 **Cost tip:** VPC Gateway Endpoint untuk S3 dan DynamoDB itu gratis. Selalu aktifkan untuk mengurangi NAT Gateway data transfer cost.

## Modern VPC Features

### Regional NAT Gateway

Regional NAT Gateway otomatis expand ke multiple AZs tanpa perlu manage per-AZ:

```bash
# Create Regional NAT Gateway
REGIONAL_NAT=$(aws ec2 create-nat-gateway \
    --vpc-id $VPC_ID \
    --availability-mode regional \
    --query 'NatGateway.NatGatewayId' \
    --output text)

# Cukup 1 route untuk semua private subnets
aws ec2 create-route \
    --route-table-id $PRIVATE_RT \
    --destination-cidr-block 0.0.0.0/0 \
    --nat-gateway-id $REGIONAL_NAT
```

Keuntungan:
- Tidak perlu public subnet untuk host NAT Gateway
- Auto-expand berdasarkan workload presence di AZ
- Support hingga 32 IP addresses per AZ
- HA by default

### VPC Endpoints

```mermaid
flowchart LR
    subgraph Free["Gateway Endpoint (Free)"]
        S3[S3]
        DDB[DynamoDB]
    end
    subgraph Paid["Interface Endpoint (~$0.01/hr)"]
        ECR[ECR]
        CW[CloudWatch]
        STS[STS]
    end
    App[Private Subnet<br/>App Servers] --> Free
    App --> Paid
```

```bash
# Gateway Endpoint untuk S3 (FREE)
aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --service-name com.amazonaws.ap-southeast-1.s3 \
    --route-table-ids $PRIVATE_RT $PUBLIC_RT \
    --vpc-endpoint-type Gateway

# Interface Endpoint untuk ECR (paid, tapi hemat NAT traffic)
aws ec2 create-vpc-endpoint \
    --vpc-id $VPC_ID \
    --service-name com.amazonaws.ap-southeast-1.ecr.api \
    --subnet-ids $PRIVATE_SUBNET_A \
    --security-group-ids $ENDPOINT_SG \
    --vpc-endpoint-type Interface \
    --private-dns-enabled
```

### VPC Flow Logs

```bash
# Flow Logs ke S3 (lebih murah untuk long-term storage)
aws ec2 create-flow-logs \
    --resource-type VPC \
    --resource-ids $VPC_ID \
    --traffic-type ALL \
    --log-destination-type s3 \
    --log-destination arn:aws:s3:::my-flow-logs-bucket/production/ \
    --max-aggregation-interval 60
```

## Troubleshooting

### Instance Tidak Bisa Akses Internet

**Gejala:** EC2 di private subnet tidak bisa download packages.

```bash
# Check route table
aws ec2 describe-route-tables --route-table-ids $PRIVATE_RT

# Check NAT Gateway status
aws ec2 describe-nat-gateways --nat-gateway-ids $NAT_GW_ID
```

**Solusi:**
- Pastikan NAT Gateway dalam state "available"
- Verifikasi route table punya entry `0.0.0.0/0 → NAT Gateway`
- Pastikan subnet ter-associate dengan route table yang benar

### Tidak Bisa SSH ke Instance

**Solusi:**
- Tambahkan port 22 ke Security Group
- Check NACL allows inbound/outbound traffic
- Verifikasi instance punya public IP atau gunakan bastion host

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** Setelah setup IAM, TSI perlu membangun network infrastructure untuk production environment dengan target 500K daily users dan rencana ekspansi multi-region. Default VPC yang digunakan sebelumnya memiliki database yang exposed ke internet dan single AZ deployment.

### Apa yang Dilakukan

- Mendesain VPC baru (10.0.0.0/16) dengan 3-tier subnet di 3 AZ
- Migrasi dari default VPC ke custom VPC dengan proper network segmentation
- Implement 2 NAT Gateways untuk high availability
- Setup VPC Endpoints untuk S3 dan ECR (cost optimization)
- Plan global CIDR allocation untuk multi-region expansion

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Availability | 99.5% | 99.95% | +0.45% |
| AZ Coverage | 1 AZ | 3 AZs | Full HA |
| Database Exposure | Public | Isolated | Secured |
| Data Transfer Cost | $500/mo | $350/mo | -30% |

### Lessons Learned

- Plan CIDR allocation dari awal untuk hindari conflict saat VPC peering multi-region
- Gunakan minimal 2 NAT Gateways di production — satu NAT down = downtime
- VPC Endpoints untuk S3 mengurangi data transfer cost 30% karena traffic tidak lewat NAT
- Tag semua resources secara konsisten untuk cost tracking per environment
- Database subnet yang completely isolated sangat membantu compliance audit (PCI-DSS)

## Selanjutnya

Artikel berikutnya: [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/) — deploy dan manage EC2 instances untuk production workloads.

Topik terkait:
- [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
- [VPC Security Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-best-practices.html)
- [NAT Gateway Pricing](https://aws.amazon.com/vpc/pricing/)

## Referensi

1. [AWS VPC Documentation](https://docs.aws.amazon.com/vpc/)
2. [VPC Security Best Practices](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-best-practices.html)
3. [VPC CIDR Blocks](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-cidr-blocks.html)
4. [NAT Gateways (Zonal & Regional)](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html)
5. [VPC Flow Logs](https://docs.aws.amazon.com/vpc/latest/userguide/flow-logs.html)
6. [Gateway Endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
7. [Infrastructure Security in VPC](https://docs.aws.amazon.com/vpc/latest/userguide/infrastructure-security.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/)

➡️ **Selanjutnya:** [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
