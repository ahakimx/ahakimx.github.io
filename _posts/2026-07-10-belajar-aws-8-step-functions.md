---
layout: post
title: "Belajar AWS #8: Step Functions"
date: 2026-07-10T09:00:00+0700
description: "Pelajari AWS Step Functions untuk workflow orchestration dengan visual state machines, error handling, dan retry patterns di production."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - step-functions
image:
  path: https://picsum.photos/id/9/1920/1280.webp
  alt: Belajar AWS - Step Functions untuk workflow orchestration serverless
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #8 dari 14 dalam seri Belajar AWS | Level: Advanced

AWS Step Functions adalah layanan serverless untuk orchestrate complex workflows menggunakan visual state machines. Ketika business logic berkembang menjadi multi-step process — validasi order, cek inventory, proses payment, kirim notifikasi — mengelola semua itu dalam satu Lambda function menjadi nightmare. Step Functions memecah workflow menjadi discrete states yang bisa di-monitor, di-debug, dan di-retry secara independen.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/).

## Prerequisites

- AWS Account dengan IAM permissions untuk Step Functions dan Lambda
- Pemahaman [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/) — Lambda execution model dan deployment
- Basic knowledge JSON dan Python/Node.js

## Konsep Step Functions

### Apa itu Step Functions?

Step Functions memungkinkan kita mendefinisikan workflow sebagai state machine menggunakan Amazon States Language (ASL) — format JSON yang mendeskripsikan setiap step, transisi, dan error handling. Setiap execution menghasilkan visual representation yang menunjukkan exactly di mana workflow berada.

### State Types

| State Type | Deskripsi | Use Case |
|------------|-----------|----------|
| **Task** | Execute work (Lambda, API, SDK) | Business logic execution |
| **Choice** | Branching logic berdasarkan input | Conditional workflows |
| **Parallel** | Execute branches secara concurrent | Independent parallel tasks |
| **Wait** | Delay execution untuk durasi tertentu | Scheduled delays, polling |
| **Pass** | Pass input ke output dengan transformasi | Data transformation |
| **Succeed** | Terminal success state | Workflow completion |
| **Fail** | Terminal failure state | Error handling |
| **Map** | Iterate over array items | Batch processing |

### Workflow Execution Flow

```mermaid
flowchart LR
    A[Start] --> B[Task State]
    B --> C{Choice State}
    C -->|Condition True| D[Task State 2]
    C -->|Condition False| E[Fail State]
    D --> F[Succeed State]
```

## Standard vs Express Workflows

Step Functions menyediakan dua tipe workflow yang berbeda untuk use case yang berbeda:

| Aspek | Standard Workflow | Express Workflow |
|-------|-------------------|-----------------|
| **Duration** | Hingga 1 tahun | Hingga 5 menit |
| **Execution model** | Exactly-once | At-least-once |
| **History** | Full execution history | CloudWatch Logs |
| **Pricing** | Per state transition | Per request + duration |
| **Use case** | Long-running, audit trail | High-volume, short tasks |

> 💡 **Kapan pakai Express?** Gunakan Express Workflows untuk high-volume event processing seperti IoT data ingestion, streaming data transformation, atau mobile backend requests yang butuh response cepat.

## State Machine Definition

### Basic Order Processing Workflow

Berikut contoh state machine definition untuk order processing:

```json
{
  "Comment": "Order Processing Workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:validate",
      "Next": "CheckInventory"
    },
    "CheckInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:inventory",
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:region:account:function:payment",
      "Retry": [{"ErrorEquals": ["PaymentError"], "MaxAttempts": 3}],
      "Next": "OrderComplete"
    },
    "OrderComplete": {
      "Type": "Succeed"
    }
  }
}
```

### Error Handling: Retry dan Catch

Step Functions menyediakan built-in error handling yang powerful:

- **Retry** — Otomatis retry task yang gagal dengan configurable backoff
- **Catch** — Redirect ke state lain ketika error terjadi

```json
{
  "ProcessPayment": {
    "Type": "Task",
    "Resource": "arn:aws:lambda:region:account:function:payment",
    "Retry": [
      {
        "ErrorEquals": ["PaymentError"],
        "IntervalSeconds": 2,
        "MaxAttempts": 3,
        "BackoffRate": 2.0
      }
    ],
    "Catch": [
      {
        "ErrorEquals": ["States.ALL"],
        "Next": "HandlePaymentFailure"
      }
    ],
    "Next": "OrderComplete"
  }
}
```

### Order Processing Flow dengan Compensation

```mermaid
flowchart TD
    A[ValidateOrder] --> B[CheckInventory]
    B --> C{In Stock?}
    C -->|Yes| D[ReserveInventory]
    C -->|No| E[NotifyOutOfStock]
    D --> F[ProcessPayment]
    F -->|Success| G[CreateShipment]
    F -->|Fail| H[ReleaseInventory]
    G --> I[SendConfirmation]
    I --> J[✅ OrderSuccess]
    H --> K[❌ NotifyPaymentFailure]
    E --> L[❌ OutOfStock]
```

## Service Integrations

Step Functions bisa langsung memanggil AWS services tanpa Lambda sebagai perantara:

| Service | Integration Type | Contoh Use Case |
|---------|-----------------|-----------------|
| DynamoDB | PutItem, GetItem, UpdateItem | Store workflow state |
| SQS | SendMessage | Queue downstream tasks |
| SNS | Publish | Send notifications |
| ECS/Fargate | RunTask | Run container tasks |
| Glue | StartJobRun | ETL processing |
| SageMaker | CreateEndpoint | ML model deployment |

> 💰 **Cost tip:** Service integrations langsung ke AWS services mengurangi biaya karena tidak perlu Lambda function sebagai proxy. Satu state transition lebih murah daripada Lambda invocation.

## Best Practices

- **Use Standard workflows** untuk long-running processes yang butuh audit trail dan exactly-once execution
- **Implement Retry + Catch** pada setiap Task state — jangan biarkan workflow fail tanpa compensation logic
- **Design idempotent tasks** — setiap Lambda function harus safe untuk di-retry tanpa side effects
- **Gunakan service integrations** langsung ke AWS services (DynamoDB, SQS, SNS) untuk mengurangi cost dan complexity
- **Monitor dengan CloudWatch Metrics + X-Ray** — track execution duration, failure rate, dan throttling
- **Keep state machine simple** — jika workflow terlalu kompleks, pecah menjadi nested state machines menggunakan Step Functions sebagai Task

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI memasuki fase Scale (Q1 2022) dengan 500K daily active users. Setelah sukses dengan Lambda, TSI menghadapi masalah pada order processing workflow yang menggunakan monolithic Lambda function 800+ lines — sering timeout saat payment gateway slow, tidak ada visibility untuk order status, dan partial failures tanpa compensation logic.

### Apa yang Dilakukan

- Migrasi order processing dari monolithic Lambda ke Step Functions state machine
- Implement compensation logic (release inventory jika payment gagal)
- Tambahkan Choice state untuk inventory check sebelum payment
- Setup error handling dengan Retry dan Catch pada setiap critical step
- Integrasi CloudWatch dan X-Ray untuk visual debugging

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Order completion rate | 92% | 99.7% | +7.7% |
| Stuck orders/day | 50 | 2 | -96% |
| Manual intervention | 3 hrs/day | 15 min/day | -92% |
| Debug time per issue | 45 min | 5 min | -89% |

### Lessons Learned

- Start dengan happy path terlebih dahulu, tambahkan error handling secara iteratif
- Idempotency adalah kunci — design semua Lambda functions agar safe untuk retry
- Service integrations langsung ke DynamoDB/SQS lebih efficient daripada Lambda proxy
- CloudWatch + X-Ray essential untuk debugging — visual execution history menunjukkan exactly di mana workflow gagal
- Selalu plan rollback/compensation untuk setiap step yang mengubah state

## Selanjutnya

Artikel berikutnya: [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/) — mendesain multi-account architecture untuk isolasi workload dan security boundaries.

Topik terkait:
- [AWS Step Functions Workflow Studio](https://docs.aws.amazon.com/step-functions/latest/dg/workflow-studio.html)
- [Step Functions Patterns](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-patterns.html)
- [Serverless Workflow Orchestration](https://aws.amazon.com/step-functions/use-cases/)

## Referensi

1. [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/welcome.html)
2. [Amazon States Language Specification](https://states-language.net/spec.html)
3. [Step Functions Service Integrations](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-service-integrations.html)
4. [Step Functions Best Practices](https://docs.aws.amazon.com/step-functions/latest/dg/sfn-best-practices.html)
5. [Step Functions Error Handling](https://docs.aws.amazon.com/step-functions/latest/dg/concepts-error-handling.html)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/)

➡️ **Selanjutnya:** [Belajar AWS #9: Cross-Account Architecture](/posts/belajar-aws-9-cross-account-architecture/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
