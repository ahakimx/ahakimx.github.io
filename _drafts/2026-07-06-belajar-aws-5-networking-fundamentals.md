---
layout: post
title: "Belajar AWS #5: Networking Fundamentals"
date: 2026-07-06T09:00:00+0700
description: "Panduan memilih ALB, NLB, dan API Gateway untuk arsitektur AWS. Pelajari kapan menggunakan masing-masing load balancer secara tepat."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-foundation
  - networking
image:
  path: https://picsum.photos/id/6/1920/1280.webp
  alt: Belajar AWS - Networking fundamentals dan load balancing di AWS
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #5 dari 14 dalam seri Belajar AWS | Level: Foundation

Memilih load balancer yang tepat adalah keputusan arsitektur yang krusial. Salah pilih bisa berarti latency tinggi, biaya membengkak, atau fitur yang tidak terpakai. Artikel ini membandingkan ALB, NLB, dan API Gateway — tiga opsi utama untuk distribute traffic di AWS — dan memberikan panduan kapan menggunakan masing-masing.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #4: S3 Storage](/posts/belajar-aws-4-s3-storage/).

## Prerequisites

- Pemahaman dasar tentang [Belajar AWS #2: VPC Deep Dive](/posts/belajar-aws-2-vpc-deep-dive/)
- AWS Account dengan VPC yang sudah di-setup
- Basic understanding of OSI model (Layer 4 vs Layer 7)
- Familiar dengan [Belajar AWS #3: EC2 Essentials](/posts/belajar-aws-3-ec2-essentials/)

## Perbandingan Load Balancer

Sebelum masuk ke detail, berikut perbandingan high-level ketiga opsi:

| Feature | ALB | NLB | API Gateway |
|---------|-----|-----|-------------|
| OSI Layer | Layer 7 (HTTP) | Layer 4 (TCP/UDP) | Layer 7 (HTTP) |
| Protocol | HTTP, HTTPS, gRPC | TCP, UDP, TLS | HTTP, WebSocket |
| Latency | ~400ms added | ~100μs added | Variable |
| Static IP | No (use Global Accelerator) | Yes | No |
| Use Case | Web apps, microservices | Gaming, IoT, extreme perf | REST APIs, serverless |
| Pricing | Per hour + LCU | Per hour + NLCU | Per request |

## Arsitektur Load Balancer

Berikut bagaimana masing-masing load balancer bekerja dalam arsitektur AWS:

```mermaid
flowchart TD
    subgraph ALB["Application Load Balancer (ALB)"]
        direction LR
        C1[Client] --> A1[ALB]
        A1 -->|"/api/*"| API[API Servers]
        A1 -->|"/web/*"| WEB[Web Servers]
        A1 -->|"/admin/*"| ADM[Admin Servers]
    end

    subgraph NLB["Network Load Balancer (NLB)"]
        direction LR
        C2[Client] --> N1[NLB<br/>Static IP]
        N1 -->|"TCP:3306"| MySQL[MySQL]
        N1 -->|"TCP:6379"| Redis[Redis]
    end

    subgraph APIGW["API Gateway"]
        direction LR
        C3[Client] --> GW[API GW]
        GW --> Lambda[Lambda]
        GW --> HTTP[HTTP Backend]
        GW --> SVC[AWS Services]
    end
```

## Kapan Menggunakan ALB

Application Load Balancer beroperasi di Layer 7 dan memahami HTTP/HTTPS traffic:

- **Path-based routing** — route `/api/*` ke API servers, `/web/*` ke web servers
- **Host-based routing** — `api.domain.com` vs `web.domain.com`
- **WebSocket support** — persistent connections untuk real-time features
- **HTTP header inspection** — routing berdasarkan headers, cookies, query strings
- **Microservices architecture** — satu ALB untuk multiple services

## Kapan Menggunakan NLB

Network Load Balancer beroperasi di Layer 4 dengan ultra-low latency:

- **Extreme performance** — handle millions of requests per second
- **Static IP required** — untuk firewall rules dan DNS whitelisting
- **Non-HTTP protocols** — TCP, UDP, TLS (database connections, gaming)
- **Preserve source IP** — client IP tidak di-mask oleh load balancer
- **Financial trading, gaming, IoT** — di mana setiap microsecond matters

## Kapan Menggunakan API Gateway

API Gateway cocok untuk serverless architecture dengan built-in features:

- **REST/HTTP APIs** — dengan automatic SDK generation
- **Serverless (Lambda)** — native integration tanpa server management
- **Built-in auth** — Cognito, Lambda Authorizer, IAM
- **Throttling & caching** — rate limiting dan response caching
- **Request transformation** — modify request/response tanpa code changes

## Decision Flowchart

```mermaid
flowchart TD
    A{HTTP Traffic?} -->|Yes| B{Need API features?<br/>Auth, throttling, caching}
    A -->|No| C{Need extreme<br/>performance?}
    B -->|Yes| D[API Gateway]
    B -->|No| E[ALB]
    C -->|Yes| F[NLB]
    C -->|No| G[ALB<br/>still works]
```

## Hands-On: Create ALB

Berikut langkah membuat ALB dengan AWS CLI:

```bash
# Create ALB
ALB_ARN=$(aws elbv2 create-load-balancer \
    --name production-alb \
    --subnets $PUBLIC_SUBNET_A $PUBLIC_SUBNET_B \
    --security-groups $ALB_SG \
    --scheme internet-facing \
    --type application \
    --query 'LoadBalancers[0].LoadBalancerArn' \
    --output text)

# Create Target Group
TG_ARN=$(aws elbv2 create-target-group \
    --name app-targets \
    --protocol HTTP \
    --port 8080 \
    --vpc-id $VPC_ID \
    --target-type instance \
    --health-check-path /health \
    --query 'TargetGroups[0].TargetGroupArn' \
    --output text)

# Create Listener
aws elbv2 create-listener \
    --load-balancer-arn $ALB_ARN \
    --protocol HTTP \
    --port 80 \
    --default-actions Type=forward,TargetGroupArn=$TG_ARN

# Register targets
aws elbv2 register-targets \
    --target-group-arn $TG_ARN \
    --targets Id=$INSTANCE_ID
```

## Best Practices

### ALB
- Enable access logs ke S3 untuk audit dan troubleshooting
- Gunakan HTTPS listener dengan ACM certificate (free, auto-renewal)
- Configure health checks dengan dedicated `/health` endpoint
- Disable sticky sessions kecuali benar-benar diperlukan

### NLB
- Enable cross-zone load balancing untuk distribusi merata
- Gunakan TLS termination untuk encrypt in-transit
- Monitor connection count via CloudWatch metrics

### API Gateway
- Enable caching untuk GET requests (reduce Lambda invocations)
- Set throttling limits per API key/usage plan
- Enable CloudWatch logging untuk debugging
- Gunakan usage plans untuk manage API consumers


## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI membutuhkan load balancing untuk distribute traffic ke Auto Scaling Group setelah infrastruktur dasar (VPC, EC2, S3) siap. Dengan 50K requests/minute untuk web dan 100K requests/minute untuk API, single EC2 instance tidak lagi memadai.

### Apa yang Dilakukan

- Implementasi ALB untuk HTTP/HTTPS traffic dengan path-based routing (`/api/*`, `/web/*`, `/ws/*`, `/admin/*`)
- Deploy NLB internal untuk database connections (PostgreSQL, Redis, MongoDB) dengan static IP
- Centralized SSL termination di ALB menggunakan ACM certificate
- Setup health checks dengan dedicated endpoint di setiap service
- Enable access logs ke S3 untuk security analysis dan troubleshooting

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Availability | 99.5% | 99.99% | +0.49% |
| Failover Time | Manual | < 30 detik | Automatic |
| Response Time (p99) | 500ms | 150ms | -70% |
| SSL Management | Per instance | Centralized | Simplified |
| Monthly Cost | - | $95/bulan | ALB $25 + NLB $20 + CDN $50 |

### Lessons Learned

- **ALB untuk HTTP, NLB untuk TCP** — TSI awalnya mencoba ALB untuk database connections dan gagal. NLB adalah pilihan tepat untuk TCP protocols
- **Sticky sessions hati-hati** — Enable untuk WebSocket, disable untuk stateless API calls agar distribusi merata
- **Health checks krusial** — Dedicated `/health` endpoint mencegah traffic ke unhealthy instances
- **SSL termination di ALB** — ACM auto-renewal menghilangkan maintenance SSL certificates di setiap instance
- **Access logs untuk debugging** — ALB logs ke S3 sangat membantu untuk troubleshooting dan security analysis

## Selanjutnya

> 🎉 Ini adalah artikel terakhir di level **Foundation**. Selanjutnya kita masuk ke level **Advanced**!

Artikel berikutnya: [Belajar AWS #6: EKS Production Setup](/posts/belajar-aws-6-eks-production-setup/) — setup production-ready Kubernetes cluster di AWS dengan EKS, networking, dan autoscaling.

Topik terkait:
- [AWS ELB Best Practices](https://docs.aws.amazon.com/elasticloadbalancing/latest/userguide/load-balancer-best-practices.html)
- [API Gateway vs ALB Cost Comparison](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api-vs-rest.html)
- [AWS Well-Architected - Reliability Pillar](https://docs.aws.amazon.com/wellarchitected/latest/reliability-pillar/welcome.html)

## Referensi

1. [Elastic Load Balancing Documentation](https://docs.aws.amazon.com/elasticloadbalancing/)
2. [Application Load Balancer - How It Works](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/introduction.html)
3. [Network Load Balancer - How It Works](https://docs.aws.amazon.com/elasticloadbalancing/latest/network/introduction.html)
4. [Amazon API Gateway Documentation](https://docs.aws.amazon.com/apigateway/)
5. [ELB Pricing](https://aws.amazon.com/elasticloadbalancing/pricing/)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #4: S3 Storage](/posts/belajar-aws-4-s3-storage/)

➡️ **Selanjutnya:** [Belajar AWS #6: EKS Production Setup](/posts/belajar-aws-6-eks-production-setup/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
