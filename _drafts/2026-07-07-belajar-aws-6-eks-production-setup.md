---
layout: post
title: "Belajar AWS #6: EKS Production Setup"
date: 2026-07-07T09:00:00+0700
description: "Setup EKS production-ready dengan Karpenter autoscaling, essential add-ons, IRSA, dan networking. Panduan lengkap untuk DevOps engineers."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - eks
image:
  path: https://picsum.photos/id/7/1920/1280.webp
  alt: Belajar AWS - EKS Production Setup dengan Karpenter dan autoscaling
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #6 dari 14 dalam seri Belajar AWS | Level: Advanced

Amazon EKS (Elastic Kubernetes Service) adalah managed Kubernetes platform yang paling banyak digunakan di production. Namun, membuat cluster EKS saja tidak cukup — kita perlu networking yang tepat, essential add-ons, autoscaling yang responsif, dan security configuration yang solid. Artikel ini membahas cara setup EKS cluster yang production-ready, termasuk migrasi dari Cluster Autoscaler ke Karpenter untuk scaling yang 80% lebih cepat.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #5: Networking Fundamentals](/posts/belajar-aws-5-networking-fundamentals/).

## Prerequisites

- Pemahaman dasar Kubernetes (pods, deployments, services)
- [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/) — EKS berjalan di dalam VPC
- [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/) — worker nodes menggunakan EC2 instances
- [Belajar AWS #5: Networking Fundamentals](/posts/belajar-aws-5-networking-fundamentals/) — load balancing dan traffic routing
- Terraform installed (untuk hands-on)
- kubectl dan AWS CLI v2

## EKS Architecture

EKS memisahkan control plane (managed oleh AWS) dari worker nodes (di VPC kita). Ini memberikan reliability tinggi tanpa overhead manage etcd dan API server.

```mermaid
flowchart TB
    subgraph AWS_Managed["AWS Managed"]
        CP[EKS Control Plane<br/>API Server, etcd, Scheduler, Controllers]
    end
    subgraph VPC["Your VPC"]
        subgraph Workers["Worker Nodes"]
            MNG_OD[Managed Node Group<br/>On-Demand]
            MNG_SPOT[Managed Node Group<br/>Spot]
            FARGATE[Fargate Profile]
        end
    end
    CP --> Workers
```

| Component | Managed By | Fungsi |
|-----------|-----------|--------|
| Control Plane | AWS | API Server, etcd, scheduler, controllers |
| Managed Node Groups | AWS + User | EC2 instances sebagai worker nodes |
| Fargate Profiles | AWS | Serverless pods tanpa manage nodes |
| VPC CNI | AWS (add-on) | Pod networking dengan VPC IP addresses |
| CoreDNS | AWS (add-on) | Service discovery dalam cluster |

## Create EKS Cluster dengan Terraform

Menggunakan official Terraform module untuk EKS:

```hcl
module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "production"
  cluster_version = "1.32"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  cluster_endpoint_public_access = true

  eks_managed_node_groups = {
    general = {
      desired_size = 2
      min_size     = 1
      max_size     = 10

      instance_types = ["m5.large"]
      capacity_type  = "ON_DEMAND"

      labels = {
        Environment = "production"
      }
    }

    spot = {
      desired_size = 2
      min_size     = 0
      max_size     = 20

      instance_types = ["m5.large", "m5a.large", "m4.large"]
      capacity_type  = "SPOT"

      labels = {
        Environment = "production"
        Lifecycle   = "spot"
      }

      taints = [{
        key    = "spot"
        value  = "true"
        effect = "NO_SCHEDULE"
      }]
    }
  }
}
```

> 💡 **Tip:** Gunakan multiple instance types untuk Spot node groups agar availability lebih tinggi saat capacity pool tertentu tidak tersedia.

## Essential Add-ons

Sebelum deploy workloads ke production, install add-ons berikut:

### AWS Load Balancer Controller

Mengelola ALB dan NLB untuk Kubernetes Ingress dan Services:

```hcl
resource "helm_release" "aws_lb_controller" {
  name       = "aws-load-balancer-controller"
  repository = "https://aws.github.io/eks-charts"
  chart      = "aws-load-balancer-controller"
  namespace  = "kube-system"

  set {
    name  = "clusterName"
    value = module.eks.cluster_name
  }

  set {
    name  = "serviceAccount.create"
    value = "false"
  }

  set {
    name  = "serviceAccount.name"
    value = "aws-load-balancer-controller"
  }
}
```

### EBS CSI Driver dan VPC CNI

```hcl
# EBS CSI Driver untuk persistent volumes
resource "aws_eks_addon" "ebs_csi" {
  cluster_name             = var.cluster_name
  addon_name               = "aws-ebs-csi-driver"
  addon_version            = "v1.38.0-eksbuild.1"
  service_account_role_arn = module.ebs_csi_irsa.iam_role_arn
  resolve_conflicts_on_update = "PRESERVE"
}

# VPC CNI dengan prefix delegation untuk more IPs per node
resource "aws_eks_addon" "vpc_cni" {
  cluster_name  = var.cluster_name
  addon_name    = "vpc-cni"
  addon_version = "v1.19.2-eksbuild.1"

  configuration_values = jsonencode({
    env = {
      ENABLE_PREFIX_DELEGATION = "true"
      WARM_PREFIX_TARGET       = "1"
    }
  })
}
```

| Add-on | Fungsi | Priority |
|--------|--------|----------|
| AWS Load Balancer Controller | ALB/NLB management | Critical |
| EBS CSI Driver | Persistent volumes | Critical |
| VPC CNI | Pod networking | Critical |
| CoreDNS | Service discovery | Critical |
| Metrics Server | HPA support | High |

## Karpenter: Next-Gen Autoscaler

Karpenter adalah autoscaler yang jauh lebih cepat dan fleksibel dibanding Cluster Autoscaler tradisional.

### Karpenter vs Cluster Autoscaler

| Feature | Cluster Autoscaler | Karpenter |
|---------|-------------------|-----------|
| Node provisioning | 3-5 menit | 45-60 detik |
| Instance type selection | Fixed per node group | Flexible, auto-select |
| Consolidation | Tidak ada | Otomatis |
| Bin-packing | Basic | Advanced |
| Configuration | Multiple node groups | NodePool CRD |

### NodePool Configuration

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: default
spec:
  template:
    spec:
      requirements:
        - key: karpenter.k8s.aws/instance-family
          operator: In
          values: ["m5", "m5a", "m5n", "c5", "c5a", "r5"]
        - key: karpenter.k8s.aws/instance-size
          operator: In
          values: ["large", "xlarge", "2xlarge"]
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: kubernetes.io/arch
          operator: In
          values: ["amd64"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  limits:
    cpu: 500
    memory: 1000Gi
  disruption:
    consolidationPolicy: WhenUnderutilized
    consolidateAfter: 30s
    budgets:
      - nodes: "20%"
```

> 💰 **Cost Tip:** Karpenter secara otomatis memilih instance type yang paling cost-effective untuk workload. Dengan consolidation enabled, nodes yang underutilized akan digabungkan untuk mengurangi waste.

### EC2NodeClass

```yaml
apiVersion: karpenter.k8s.aws/v1
kind: EC2NodeClass
metadata:
  name: default
spec:
  amiFamily: AL2023
  subnetSelectorTerms:
    - tags:
        karpenter.sh/discovery: production
  securityGroupSelectorTerms:
    - tags:
        karpenter.sh/discovery: production
  blockDeviceMappings:
    - deviceName: /dev/xvda
      ebs:
        volumeSize: 100Gi
        volumeType: gp3
        iops: 3000
        throughput: 125
        encrypted: true
        deleteOnTermination: true
  tags:
    Environment: production
    ManagedBy: karpenter
```

## IRSA (IAM Roles for Service Accounts)

IRSA memungkinkan setiap pod mendapatkan IAM permissions yang spesifik — bukan satu instance profile untuk semua pods di node yang sama.

```mermaid
flowchart LR
    Pod[Pod dengan<br/>ServiceAccount] -->|AssumeRoleWithWebIdentity| OIDC[EKS OIDC Provider]
    OIDC -->|Verify| IAM[IAM Role<br/>Specific Permissions]
    IAM -->|Access| S3[S3 Bucket]
```

```hcl
module "irsa_s3" {
  source = "terraform-aws-modules/iam/aws//modules/iam-role-for-service-accounts-eks"

  role_name = "s3-access-role"

  oidc_providers = {
    main = {
      provider_arn               = module.eks.oidc_provider_arn
      namespace_service_accounts = ["default:s3-access-sa"]
    }
  }

  role_policy_arns = {
    s3 = "arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess"
  }
}
```

> 🔐 **Security:** Selalu gunakan IRSA daripada instance profile. Dengan IRSA, setiap service account mendapat permissions minimal yang dibutuhkan — true least privilege per pod.

## Production Checklist

| Item | Priority | Notes |
|------|----------|-------|
| Private API endpoint | Critical | Restrict public access |
| Karpenter installed | Critical | Faster scaling |
| AWS Load Balancer Controller | Critical | ALB/NLB support |
| EBS CSI Driver | Critical | Persistent storage |
| CoreDNS optimized | High | Replicas ≥ 3 |
| IRSA configured | Critical | Per-pod permissions |
| Network policies | High | Pod-to-pod isolation |
| Logging enabled | High | CloudWatch/Loki |
| PodDisruptionBudgets | High | HA during disruptions |
| Spot interruption handler | High | Graceful termination |

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI memasuki fase Scale (Q1 2022) dengan 500K DAU dan flash sale bulanan yang menyebabkan 10x traffic spike. Cluster Autoscaler terlalu lambat (3-5 menit) untuk handle spike yang terjadi dalam hitungan detik, menyebabkan lost revenue $25,000 per incident.

### Apa yang Dilakukan

- Migrasi dari Cluster Autoscaler ke Karpenter v1.1.1
- Konfigurasi NodePool dengan multiple instance families (m5, c5, r5) dan spot preference
- Setup GPU NodePool terpisah untuk ML recommendation engine
- Implementasi PodDisruptionBudget untuk semua critical services
- Install AWS Node Termination Handler untuk graceful spot interruption
- Setup Grafana dashboard untuk monitoring Karpenter metrics

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Node Provisioning Time | 3-5 min | 45-60 sec | -80% |
| Scaling 0→100 pods | 8-10 min | < 2 min | -80% |
| Resource Utilization | 45% | 75% | +67% |
| Monthly Compute Cost | $13,500 | $8,100 | -40% |
| Spot Instance Usage | 30% | 70% | +133% |
| Flash Sale Errors | 15% users | 0% | Eliminated |

### Lessons Learned

- Migrasi gradual (staging dulu, baru production) mengurangi risiko downtime
- Spot instance diversification (multiple families) meningkatkan availability — jangan hanya satu instance type
- Set consolidation `consolidateAfter: 30s` untuk balance antara cost savings dan stability
- Pastikan semua critical workloads punya PodDisruptionBudget sebelum enable Karpenter disruption
- Jangan disable Cluster Autoscaler sebelum Karpenter verified working — install Karpenter dulu, verify, baru disable CA

## Selanjutnya

Artikel berikutnya: [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/) — event-driven architecture dengan AWS Lambda untuk async workloads.

Topik terkait:
- [Karpenter Documentation](https://karpenter.sh/docs/)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [AWS Node Termination Handler](https://github.com/aws/aws-node-termination-handler)

## Referensi

1. [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
2. [EKS Best Practices](https://aws.github.io/aws-eks-best-practices/)
3. [Karpenter Documentation](https://karpenter.sh/docs/)
4. [Karpenter Best Practices](https://aws.github.io/aws-eks-best-practices/karpenter/)
5. [AWS Load Balancer Controller](https://kubernetes-sigs.github.io/aws-load-balancer-controller/)
6. [EKS Blueprints for Terraform](https://aws-ia.github.io/terraform-aws-eks-blueprints/)
7. [IRSA Documentation](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #5: Networking Fundamentals](/posts/belajar-aws-5-networking-fundamentals/)

➡️ **Selanjutnya:** [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
