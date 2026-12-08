---
layout: post
title: "Belajar AWS #14: Serverless Containers"
date: 2026-07-21T09:00:00+0700
description: "Pelajari cara menjalankan container tanpa kelola server menggunakan AWS Fargate, ECS, dan EKS dengan event-driven scaling dan cost optimization."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - serverless
image:
  path: https://picsum.photos/id/15/1920/1280.webp
  alt: Belajar AWS - Serverless Containers dengan ECS dan Fargate
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #14 dari 14 dalam seri Belajar AWS | Level: Advanced

Serverless containers memungkinkan Anda menjalankan containerized workloads tanpa mengelola compute infrastructure. Tidak perlu patching nodes, tidak perlu capacity planning — push container image dan platform yang menangani scheduling, scaling, dan node lifecycle. Artikel ini membahas AWS Fargate sebagai solusi serverless container utama di ekosistem AWS, termasuk integrasi dengan ECS dan EKS, cost optimization, dan event-driven scaling patterns.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #13: Serverless Patterns at Scale](/posts/belajar-aws-13-serverless-patterns-at-scale/).

## Prerequisites

- Familiar dengan [Belajar AWS #6: EKS Production Setup](/posts/belajar-aws-6-eks-production-setup/) — container orchestration dan Kubernetes
- Memahami [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/) — serverless compute patterns
- AWS Account dengan ECS/EKS permissions
- Terraform >= 1.5, Docker, dan AWS CLI sudah di-configure

## Apa itu Serverless Containers?

Berbeda dengan Lambda yang membatasi runtime dan execution time, serverless containers memungkinkan Anda membawa runtime apapun, bahasa apapun, binary apapun dalam standard container image — tanpa mengelola underlying infrastructure.

```mermaid
flowchart LR
    subgraph Fargate["AWS Fargate"]
        A[ECS/EKS<br/>Orchestrator] --> B[Fargate Task<br/>microVM]
    end
    subgraph CloudRun["Google Cloud Run"]
        C[Cloud Run<br/>Service] --> D[Container<br/>Instance]
    end
    subgraph KN["Knative"]
        E[Knative<br/>Serving] --> F[Pod +<br/>queue-proxy]
    end
    B --> G[No EC2 to manage<br/>Pay per vCPU/mem]
    D --> H[Scale to zero<br/>Pay per request]
    F --> I[Any K8s cluster<br/>Open-source]
```

AWS Fargate adalah compute engine untuk Amazon ECS dan Amazon EKS yang menjalankan containers tanpa perlu mengelola EC2 instances. Setiap Fargate task mendapatkan ENI sendiri dengan private IP dari VPC subnet — tasks menjadi first-class VPC citizens dengan security groups.

## ECS Fargate vs EKS Fargate

| Aspect | ECS Fargate | EKS Fargate |
|--------|-------------|-------------|
| Orchestrator | ECS (AWS-native) | Kubernetes |
| Unit of work | Task | Pod |
| Networking | awsvpc (ENI per task) | awsvpc (ENI per pod) |
| Config format | Task Definition (JSON) | Pod spec (YAML) |
| DaemonSets | Not supported | Not supported |
| Storage | EFS + ephemeral (20-200GB) | EFS + ephemeral (20-200GB) |
| Use case | AWS-native workloads | Existing K8s investment |

> 💡 **Kapan pilih ECS vs EKS Fargate?** Jika tim sudah invest di Kubernetes ecosystem, gunakan EKS Fargate. Jika memulai dari nol atau prefer AWS-native tooling, ECS Fargate lebih simple.

## Platform Comparison

| Feature | Fargate | Cloud Run | Knative | Lambda Container |
|---------|---------|-----------|---------|-----------------|
| Scale to zero | No | Yes | Yes | Yes |
| Max timeout | Unlimited | 60 min | Configurable | 15 min |
| Max memory | 120 GB | 32 GB | Node limit | 10 GB |
| Max vCPU | 16 | 8 | Node limit | 6 |
| GPU support | EKS only | Yes (L4) | Yes | No |
| Cold start | 30-60s | 1-5s | 1-10s | 1-10s |
| Pricing | vCPU-hr + mem-hr | Per request + CPU/mem | Cluster cost | Per request |
| Vendor lock-in | High | Medium | Low | High |

> ⚠️ Fargate tidak mendukung scale-to-zero secara native. Untuk workloads dengan idle periods yang panjang, pertimbangkan Cloud Run atau Lambda containers.

## Hands-on: ECS Fargate dengan Terraform

### Networking Setup

```hcl
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  tags = { Name = "fargate-vpc" }
}

resource "aws_subnet" "private" {
  count             = 2
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(aws_vpc.main.cidr_block, 8, count.index)
  availability_zone = data.aws_availability_zones.available.names[count.index]
}
```

### ECS Cluster dan Service

```hcl
resource "aws_ecs_cluster" "main" {
  name = "fargate-cluster"
  setting { name = "containerInsights"; value = "enabled" }
}

resource "aws_ecs_task_definition" "api" {
  family                   = "my-api"
  network_mode             = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  cpu                      = "512"
  memory                   = "1024"
  execution_role_arn       = aws_iam_role.ecs_execution.arn

  container_definitions = jsonencode([{
    name  = "api"
    image = "${aws_ecr_repository.api.repository_url}:latest"
    portMappings = [{ containerPort = 8080 }]
    logConfiguration = {
      logDriver = "awslogs"
      options = {
        "awslogs-group"         = aws_cloudwatch_log_group.ecs.name
        "awslogs-region"        = var.region
        "awslogs-stream-prefix" = "ecs"
      }
    }
  }])
}

resource "aws_ecs_service" "api" {
  name            = "my-api"
  cluster         = aws_ecs_cluster.main.id
  task_definition = aws_ecs_task_definition.api.arn
  desired_count   = 2
  launch_type     = "FARGATE"

  network_configuration {
    subnets         = aws_subnet.private[*].id
    security_groups = [aws_security_group.ecs_tasks.id]
  }

  load_balancer {
    target_group_arn = aws_lb_target_group.api.arn
    container_name   = "api"
    container_port   = 8080
  }
}
```

### Auto Scaling

```hcl
resource "aws_appautoscaling_target" "ecs" {
  max_capacity       = 10
  min_capacity       = 2
  resource_id        = "service/${aws_ecs_cluster.main.name}/${aws_ecs_service.api.name}"
  scalable_dimension = "ecs:service:DesiredCount"
  service_namespace  = "ecs"
}

resource "aws_appautoscaling_policy" "cpu" {
  name               = "cpu-scaling"
  policy_type        = "TargetTrackingScaling"
  resource_id        = aws_appautoscaling_target.ecs.resource_id
  scalable_dimension = aws_appautoscaling_target.ecs.scalable_dimension
  service_namespace  = aws_appautoscaling_target.ecs.service_namespace

  target_tracking_scaling_policy_configuration {
    predefined_metric_specification {
      predefined_metric_type = "ECSServiceAverageCPUUtilization"
    }
    target_value = 70.0
  }
}
```

## Hands-on: EKS Fargate

### Fargate Profile

```hcl
resource "aws_eks_fargate_profile" "app" {
  cluster_name           = aws_eks_cluster.main.name
  fargate_profile_name   = "app-profile"
  pod_execution_role_arn = aws_iam_role.fargate_pod.arn
  subnet_ids             = aws_subnet.private[*].id

  selector {
    namespace = "app"
    labels    = { compute = "fargate" }
  }
}
```

### Pod Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-api
  namespace: app
spec:
  replicas: 2
  selector:
    matchLabels: { app: my-api, compute: fargate }
  template:
    metadata:
      labels: { app: my-api, compute: fargate }
    spec:
      containers:
        - name: api
          image: 123456789.dkr.ecr.us-east-1.amazonaws.com/my-api:latest
          ports: [{ containerPort: 8080 }]
          resources:
            requests: { cpu: "256m", memory: "512Mi" }
            limits: { cpu: "512m", memory: "1Gi" }
```

> ⚠️ EKS Fargate tidak mendukung DaemonSets atau privileged containers. Gunakan sidecars untuk log collection.

## Cost Optimization

### Steady-State Workload (1 vCPU, 2GB RAM, 24/7)

| Platform | Monthly Cost | Notes |
|----------|-------------|-------|
| Fargate On-Demand | ~$36 | Per task, no node overhead |
| Fargate Spot | ~$11 | 70% savings, risiko interruption |
| EC2 t3.small | ~$15 | Harus mengelola instance |
| EC2 Reserved (1yr) | ~$10 | Commitment required |

### Bursty API (avg 100 req/s, 200ms each, idle 8hrs/day)

| Platform | Monthly Cost | Notes |
|----------|-------------|-------|
| Fargate (2 tasks) | ~$72 | Always running |
| Cloud Run | ~$25 | Scale-to-zero saat idle |
| Lambda | ~$18 | Per-invocation only |

> 💰 Fargate unggul untuk steady-state workloads. Untuk bursty workloads dengan idle periods, pertimbangkan Lambda atau Cloud Run.

## When to Use What

| Workload | Best Fit | Alasan |
|----------|----------|--------|
| Long-running services (24/7) | Fargate | No timeout, full VPC integration |
| Bursty HTTP APIs | Cloud Run / Lambda | Scale-to-zero billing |
| Short event-driven tasks | Lambda | Sub-second billing |
| Batch processing (min-hours) | Fargate | No 15-min limit |
| Multi-cloud portability | Knative | Open-source, any cluster |
| Existing K8s investment | EKS Fargate | K8s APIs tanpa node management |

## Limitations dan Workarounds

| Platform | Limitation | Workaround |
|----------|-----------|------------|
| Fargate | 30-60s cold start | Pertahankan min tasks > 0 untuk latency-sensitive services |
| Fargate | 200GB max ephemeral storage | Gunakan EFS untuk datasets lebih besar |
| Fargate | No DaemonSets | Gunakan sidecar pattern untuk agents |
| Fargate | ENI per task | Subnet sizing penting — /24 = 251 concurrent tasks |
| EKS Fargate | No privileged containers | Gunakan init containers untuk setup |
| EKS Fargate | No GPU (ECS only) | Gunakan ECS Fargate untuk GPU workloads |

## Best Practices

1. **Right-size tasks** — Mulai kecil, load test, scale up. Fargate billing dalam fixed increments (0.25 vCPU minimum)
2. **Fargate Spot** — Gunakan untuk fault-tolerant workloads (batch, queue workers). Hemat hingga 70%
3. **ARM64 (Graviton)** — ~20% price-performance lebih baik:
   ```json
   "runtimePlatform": { "cpuArchitecture": "ARM64", "operatingSystemFamily": "LINUX" }
   ```
4. **Small images** — Lebih kecil = cold starts lebih cepat. Gunakan multi-stage builds + distroless bases
5. **Selalu configure logging** — Tanpa `awslogs` driver, container output hilang
6. **Secrets via SSM/Secrets Manager** — Jangan pernah bake secrets ke dalam images
7. **Subnet sizing** — Rencanakan /24 per AZ minimum untuk production scale

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| Task stuck PROVISIONING | Tidak ada IP available di subnet | Gunakan subnet lebih besar atau lebih banyak AZs |
| Task fails immediately | Image pull error atau OOM | Cek CloudWatch, verify ECR permissions dan memory limits |
| No internet access | Missing NAT Gateway | Add NAT GW ke private subnet route table |
| EKS pod pending | Tidak ada matching Fargate profile | Verify namespace + label selectors |
| High cold start | Image terlalu besar | Reduce image size, keep min tasks > 0 |
| Container exits immediately | Bad CMD/ENTRYPOINT | Cek logs, verify Dockerfile |

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI memasuki Optimization Phase (2023) dengan batch processing services (report generation, image processing, data reconciliation) yang masih berjalan di EC2 instances idle 70% waktu — menghabiskan $6,000/bulan untuk compute yang hanya digunakan 30%.

### Apa yang Dilakukan

- Migrasi 4 batch services ke ECS Fargate dengan event-driven scaling (SQS-based)
- Optimasi container images dari 1.2GB ke 180MB menggunakan multi-stage builds
- Implementasi auto-scaling 0-50 tasks berdasarkan SQS queue depth
- Setup centralized logging via CloudWatch (menghilangkan kebutuhan SSH debugging)
- Konfigurasi Fargate Spot untuk non-critical workloads (report generation)

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Monthly batch cost | $6,000 | $3,900 | -35% |
| Avg CPU utilization | 12% | 78% | +550% |
| Scale-out time | 8-12 min | 35 sec | -95% |
| Operational hours/week | 8 hrs | 1.5 hrs | -81% |
| Failed job debug time | 45 min | 5 min | -89% |
| Max concurrent tasks | 6 (fixed) | 50 | +733% |

### Lessons Learned

- Start dengan non-critical batch services sebelum migrate payment reconciliation
- SQS-based scaling: aggressive scale-out (30s cooldown), conservative scale-in (120s)
- Multi-stage Docker builds reduce cold start dari 45s ke 8s
- Jangan set min_capacity=1 "just in case" — mengalahkan tujuan scale-to-zero
- Selalu set task timeout — satu stuck task bisa berjalan 18 jam tanpa batas
- Gunakan Fargate Spot untuk report generation (tolerates retry) tetapi on-demand untuk financial reconciliation

## Selanjutnya

Selamat! Anda telah menyelesaikan seluruh seri **Belajar AWS** dari Foundation hingga Advanced. Berikut resources untuk melanjutkan perjalanan belajar Anda:

Topik lanjutan:
- [AWS Fargate Best Practices](https://docs.aws.amazon.com/AmazonECS/latest/bestpracticesguide/fargate-task-size.html) — panduan resmi AWS untuk optimasi Fargate tasks
- [AWS Well-Architected Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html) — framework untuk evaluasi arsitektur serverless
- [AWS Containers Roadmap (GitHub)](https://github.com/aws/containers-roadmap) — fitur-fitur container yang sedang dikembangkan AWS
- [ECS Workshop](https://ecsworkshop.com/) — hands-on workshop untuk memperdalam ECS dan Fargate
- [Serverless Land](https://serverlessland.com/) — patterns, blogs, dan resources dari AWS serverless community

## Referensi

1. [AWS Fargate Documentation](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
2. [EKS Fargate User Guide](https://docs.aws.amazon.com/eks/latest/userguide/fargate.html)
3. [AWS Fargate Pricing](https://aws.amazon.com/fargate/pricing/)
4. [Fargate Capacity Providers (Spot)](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/fargate-capacity-providers.html)
5. [Graviton on Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task_definition_parameters.html#runtime-platform)
6. [ECS Task Networking](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/task-networking.html)
7. [Knative Documentation](https://knative.dev/docs/)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #13: Serverless Patterns at Scale](/posts/belajar-aws-13-serverless-patterns-at-scale/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
