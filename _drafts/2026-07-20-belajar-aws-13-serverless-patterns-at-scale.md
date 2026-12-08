---
layout: post
title: "Belajar AWS #13: Serverless Patterns at Scale"
date: 2026-07-20T09:00:00+0700
description: "Pelajari serverless patterns untuk production scale: saga orchestration, fan-out/fan-in, circuit breaker, dan cold start optimization di AWS."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - serverless
image:
  path: https://picsum.photos/id/14/1920/1280.webp
  alt: Belajar AWS - Serverless Patterns at Scale dengan Lambda Step Functions dan EventBridge
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #13 dari 14 dalam seri Belajar AWS | Level: Advanced

Serverless architecture telah berevolusi dari simple function execution menjadi platform untuk membangun complex, event-driven systems yang menangani jutaan request per hari. Namun, menjalankan serverless at scale membutuhkan pemahaman mendalam tentang patterns seperti saga orchestration, fan-out/fan-in, circuit breaker, dan cold start optimization — bukan sekadar deploy Lambda function.

Artikel ini membahas bagaimana merancang serverless architecture yang production-ready menggunakan tiga pilar utama AWS serverless: **AWS Lambda** untuk compute, **AWS Step Functions** untuk workflow orchestration, dan **Amazon EventBridge** untuk event routing.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #12: Landing Zone Automation](/posts/belajar-aws-12-landing-zone-automation/).

## Prerequisites

- [Belajar AWS #7: Lambda & Serverless](/posts/belajar-aws-7-lambda-serverless/) — Lambda execution model, concurrency, dan deployment patterns
- [Belajar AWS #8: Step Functions](/posts/belajar-aws-8-step-functions/) — State machine concepts dan ASL (Amazon States Language)
- Familiar dengan event-driven architecture dan pub/sub patterns
- Pengalaman dengan Terraform/HCL untuk provisioning AWS resources
- Python untuk Lambda function development

## Lambda Patterns at Scale

### Function Composition

Function composition adalah pattern di mana multiple Lambda functions bekerja bersama untuk menyelesaikan business process. Ada tiga pendekatan utama:

1. **Direct Invocation (Chaining)** — Lambda A memanggil Lambda B secara synchronous. Simple tetapi menciptakan tight coupling dan cascading failures.
2. **Event-Driven Composition** — Lambda functions berkomunikasi melalui event bus (EventBridge) atau queue (SQS). Loose coupling tetapi eventual consistency.
3. **Orchestration (Step Functions)** — Central orchestrator mengkoordinasikan Lambda functions. Best for complex workflows dengan error handling dan retry logic.

```mermaid
flowchart TD
    subgraph Anti-Pattern["❌ Direct Chaining"]
        A1[Lambda A] -->|sync| A2[Lambda B] -->|sync| A3[Lambda C]
    end
    subgraph Choreography["✓ Event-Driven"]
        B1[Lambda A] --> B2[EventBridge/SQS]
        B2 --> B3[Lambda B]
        B2 --> B4[Lambda C]
    end
    subgraph Orchestration["✓ Step Functions"]
        C1[Step Functions] --> C2[Task A]
        C1 --> C3[Task B]
        C1 --> C4[Task C]
    end
```

> ⚠️ **Hindari direct chaining at scale** — menciptakan tight coupling, cascading timeout, dan double billing. Gunakan Step Functions atau EventBridge.

### Lambda Destinations

Lambda Destinations memungkinkan routing hasil invocation (success atau failure) ke service lain tanpa custom code. Destinations mendukung empat target: SQS, SNS, Lambda, dan EventBridge.

Keuntungan utama:
- **Automatic routing** — Success dan failure dikirim ke target berbeda
- **Rich context** — Payload mencakup request, response, dan metadata
- **No code changes** — Konfigurasi di level infrastructure

### Provisioned Concurrency & Cold Start

Cold start adalah tantangan utama Lambda at scale. Berikut strategi mitigasi:

| Strategy | Cold Start Impact | Cost Impact | Best For |
|----------|------------------|-------------|----------|
| Provisioned Concurrency | Eliminates cold start | Higher (always-on) | Latency-sensitive APIs |
| SnapStart (Java) | Reduces ~90% | Minimal | Java/JVM workloads |
| Lambda Layers | Reduces ~10-30% | None | Shared dependencies |
| Smaller Package Size | Reduces ~20-50% | None | All workloads |
| ARM64 (Graviton2) | Reduces ~10-15% | 20% cheaper | Compute-intensive |

### Cold Start Latency by Runtime

| Runtime | Avg Cold Start | With Optimization |
|---------|---------------|-------------------|
| Python 3.12 | 200-500ms | 100-200ms (layers, slim) |
| Node.js 20 | 150-400ms | 80-150ms (ESM, tree-shake) |
| Go 1.x | 50-100ms | 30-80ms (static binary) |
| Java 21 | 3-8 sec | 200-500ms (SnapStart) |
| .NET 8 | 500ms-2sec | 200-400ms (Native AOT) |
| Rust (custom) | 10-30ms | 10-20ms (minimal runtime) |

### Lambda Power Tuning

AWS Lambda Power Tuning adalah open-source tool yang membantu menemukan konfigurasi memory optimal. Tool ini menjalankan function dengan berbagai memory settings dan menghasilkan cost-performance visualization.

| Memory (MB) | Duration (ms) | Cost ($) | Recommendation |
|-------------|---------------|----------|----------------|
| 128 | 3200 | 0.0000067 | Too slow |
| 512 | 800 | 0.0000067 | Acceptable |
| 1024 | 400 | 0.0000067 | Good |
| 1769 ★ | 230 | 0.0000065 | **Optimal** |
| 3008 | 220 | 0.0000108 | Diminishing returns |

> 💡 **Tip:** Gunakan [Lambda Power Tuning](https://docs.aws.amazon.com/lambda/latest/operatorguide/profile-functions.html) untuk setiap function — optimal memory bervariasi berdasarkan workload characteristics.

## Step Functions Patterns

### Standard vs Express Workflows

| Feature | Standard Workflow | Express Workflow |
|---------|------------------|-----------------|
| Max Duration | 1 year | 5 minutes |
| Execution Rate | 2,000/sec | 100,000/sec |
| Pricing | Per state transition | Per execution + duration |
| Semantics | Exactly-once | At-least-once (async) |
| History | Full execution history | CloudWatch Logs only |
| Best For | Long-running, saga patterns | High-volume, short ETL |

### Saga Orchestration Pattern

Saga pattern mengelola distributed transactions dengan mengkoordinasikan serangkaian local transactions. Jika satu step gagal, compensating transactions dijalankan untuk rollback perubahan sebelumnya.

```mermaid
sequenceDiagram
    participant SF as Step Functions
    participant Inv as Inventory Service
    participant Pay as Payment Service
    participant Ship as Shipping Service
    participant Notify as Notification

    SF->>Inv: Reserve Inventory
    Inv-->>SF: Reserved ✓
    SF->>Pay: Process Payment
    Pay-->>SF: Payment Failed ✗
    
    Note over SF: Saga Compensation Triggered
    SF->>Inv: Release Inventory (Compensate)
    Inv-->>SF: Released ✓
    SF->>Notify: Send Failure Notification
    Notify-->>SF: Notified ✓
```

Step Functions menyediakan built-in error handling yang ideal untuk saga pattern:
- **Retry** — Automatic retry dengan exponential backoff dan jitter
- **Catch** — Route errors ke compensation states
- **Timeout** — Prevent stuck executions dengan HeartbeatSeconds dan TimeoutSeconds

### Map State untuk Parallel Processing

Map state memungkinkan parallel execution terhadap collection of items:

- **Inline Mode** — Hingga 40 concurrent iterations, cocok untuk small datasets
- **Distributed Mode** — Hingga 10,000 concurrent iterations, cocok untuk large-scale batch processing

### Callback Pattern

Callback pattern (`.waitForTaskToken`) memungkinkan Step Functions menunggu external signal sebelum melanjutkan. Ideal untuk:
- Human approval workflows (e.g., order approval > $10,000)
- External system integration (e.g., waiting for third-party payment confirmation)
- Manual review steps dalam automated pipelines

## EventBridge Patterns

### Event Bus Design

EventBridge mendukung multiple event buses untuk isolasi dan organisasi:

- **Default Event Bus** — Menerima events dari AWS services
- **Custom Event Bus** — Untuk application events dengan fine-grained access control
- **Partner Event Bus** — Menerima events dari SaaS partners (Datadog, Zendesk)

> 💡 **Best practice:** Gunakan satu custom event bus per domain (e.g., `orders-bus`, `payments-bus`, `inventory-bus`) untuk isolasi dan independent scaling.

### Content-Based Filtering Rules

EventBridge rules mendukung sophisticated pattern matching:

- **Exact match** — `"source": ["com.tsi.orders"]`
- **Prefix match** — `"detail-type": [{"prefix": "Order"}]`
- **Numeric matching** — `"detail": {"amount": [{"numeric": [">", 1000]}]}`
- **Exists pattern** — `"detail": {"priority": [{"exists": true}]}`
- **Anything-but** — `"detail": {"status": [{"anything-but": "test"}]}`

### Archive & Replay

EventBridge Archive menyimpan events untuk replay di kemudian hari:
- **Disaster recovery** — Replay events setelah service recovery
- **Testing** — Replay production events di staging environment
- **Debugging** — Replay specific events untuk reproduce issues
- **Backfill** — Replay events ke new consumers yang di-deploy setelah events terjadi

## Fan-Out/Fan-In Pattern

Fan-out/fan-in adalah pattern di mana satu event memicu multiple parallel processes (fan-out), dan hasilnya diaggregasi kembali (fan-in).

```mermaid
flowchart TD
    A[SNS Topic<br/>Fan-Out] --> B[SQS Queue 1]
    A --> C[SQS Queue 2]
    A --> D[SQS Queue 3]
    B --> E[Lambda Worker 1]
    C --> F[Lambda Worker 2]
    D --> G[Lambda Worker 3]
    E --> H[Aggregator Lambda<br/>Fan-In]
    F --> H
    G --> H
    H --> I[DynamoDB Results]
```

Alternatif: **Step Functions Distributed Map** — hingga 10,000 parallel iterations dengan built-in result aggregation, ideal untuk large-scale batch processing tanpa perlu manage SQS queues secara manual.

### Dead-Letter Queue (DLQ) Handling

Setiap SQS queue dalam fan-out pattern harus memiliki DLQ:
- Set `maxReceiveCount` ke 3-5 sebelum message dikirim ke DLQ
- Monitor DLQ depth dengan CloudWatch alarm
- Implement DLQ redrive untuk reprocess failed messages
- Gunakan SQS DLQ redrive API untuk move messages kembali ke source queue

## Circuit Breaker dalam Serverless

Circuit breaker pattern mencegah cascading failures dengan menghentikan request ke service yang sedang down.

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: Failure threshold reached (5 errors)
    OPEN --> HALF_OPEN: Timeout expired (30 sec)
    HALF_OPEN --> CLOSED: Success threshold reached
    HALF_OPEN --> OPEN: Failure detected
```

### Implementasi dengan DynamoDB

Lambda function menyimpan circuit state (CLOSED, OPEN, HALF_OPEN) di DynamoDB. Sebelum memanggil downstream service, function mengecek state.

| service_name | state | fail_count | last_failure |
|-------------|-------|------------|--------------|
| payment-api | CLOSED | 0 | - |
| inventory | OPEN | 5 | 2022-01-15 |
| shipping | HALF_OPEN | 3 | 2022-01-15 |

### Pendekatan Lain

- **Step Functions Error Handling** — Retry with backoff + Catch with fallback sebagai circuit breaker
- **EventBridge Rule Toggle** — Enable/disable rules secara programmatic berdasarkan downstream health

## Architecture: Serverless Order Processing

Arsitektur lengkap serverless order processing pipeline yang menggabungkan Lambda, Step Functions, dan EventBridge:

```mermaid
flowchart TD
    A[API Gateway<br/>REST] --> B[Order Lambda<br/>Validate]
    B --> C[EventBridge<br/>orders-bus]
    C --> D[Rule: OrderCreated]
    C --> E[Rule: HighValue]
    C --> F[Rule: Archive]
    D --> G[Step Functions<br/>Saga Workflow]
    E --> H[Fraud Check Lambda]
    F --> I[EventBridge Archive]
    G --> G1[Reserve Inventory]
    G1 --> G2[Process Payment]
    G2 --> G3[Arrange Shipping]
    G3 --> G4[Send Notification]
    
    subgraph Supporting["Supporting Services"]
        S1[DynamoDB<br/>State]
        S2[SQS<br/>DLQ]
        S3[CloudWatch<br/>Logs]
        S4[X-Ray<br/>Tracing]
    end
```

### EventBridge Routing Detail

```mermaid
sequenceDiagram
    participant App as Application
    participant EB as EventBridge
    participant R1 as Rule: OrderCreated
    participant R2 as Rule: HighValue
    participant R3 as Rule: Analytics
    participant SF as Step Functions
    participant FL as Fraud Lambda
    participant KF as Kinesis Firehose

    App->>EB: PutEvents (OrderCreated)
    EB->>R1: Pattern Match: source=com.tsi.orders
    EB->>R2: Pattern Match: amount > 10000
    EB->>R3: Pattern Match: all OrderCreated
    R1->>SF: Start Saga Workflow
    R2->>FL: Invoke Fraud Check
    R3->>KF: Stream to S3 (Analytics)
    
    Note over EB: Content-based routing<br/>enables multiple consumers<br/>without code changes
```

## Hands-on: Step Functions Saga

State machine definition untuk order processing saga dengan compensation logic:

```json
{
  "Comment": "TSI Order Processing Saga",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-validate-order",
      "Next": "ReserveInventory",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2.0,
          "JitterStrategy": "FULL"
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["ValidationError"],
          "Next": "SendFailureNotification",
          "ResultPath": "$.error"
        }
      ]
    },
    "ReserveInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-reserve-inventory",
      "Next": "ProcessPayment",
      "Catch": [
        {
          "ErrorEquals": ["InsufficientInventoryError"],
          "Next": "SendFailureNotification",
          "ResultPath": "$.error"
        }
      ]
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-process-payment",
      "Next": "ArrangeShipping",
      "TimeoutSeconds": 30,
      "HeartbeatSeconds": 10,
      "Catch": [
        {
          "ErrorEquals": ["PaymentFailedError"],
          "Next": "CompensateReleaseInventory",
          "ResultPath": "$.error"
        }
      ]
    },
    "ArrangeShipping": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-arrange-shipping",
      "Next": "SendConfirmation",
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "CompensateCancelPayment",
          "ResultPath": "$.error"
        }
      ]
    },
    "SendConfirmation": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-send-notification",
      "End": true
    },
    "CompensateCancelPayment": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-cancel-payment",
      "Next": "CompensateReleaseInventory"
    },
    "CompensateReleaseInventory": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-release-inventory",
      "Next": "SendFailureNotification"
    },
    "SendFailureNotification": {
      "Type": "Task",
      "Resource": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-send-notification",
      "End": true
    }
  }
}
```

## Hands-on: EventBridge Rules

EventBridge rules untuk routing order events ke berbagai consumers:

```json
{
  "OrderCreatedRule": {
    "EventBusName": "tsi-orders-bus",
    "EventPattern": {
      "source": ["com.tsi.orders"],
      "detail-type": ["OrderCreated"],
      "detail": {
        "status": ["PENDING"]
      }
    },
    "Targets": [
      {
        "Arn": "arn:aws:states:ap-southeast-1:123456789012:stateMachine:tsi-order-saga",
        "Id": "OrderSagaTarget"
      }
    ]
  },
  "HighValueOrderRule": {
    "EventBusName": "tsi-orders-bus",
    "EventPattern": {
      "source": ["com.tsi.orders"],
      "detail-type": ["OrderCreated"],
      "detail": {
        "totalAmount": [{"numeric": [">", 10000000]}]
      }
    },
    "Targets": [
      {
        "Arn": "arn:aws:lambda:ap-southeast-1:123456789012:function:tsi-fraud-detection",
        "Id": "FraudDetectionTarget"
      }
    ]
  }
}
```

## Hands-on: Circuit Breaker Lambda

Payment processing Lambda dengan DynamoDB-backed circuit breaker:

```python
import json
import os
import time
import boto3
from datetime import datetime

dynamodb = boto3.resource("dynamodb")
circuit_table = dynamodb.Table(os.environ["CIRCUIT_BREAKER_TABLE"])
orders_table = dynamodb.Table(os.environ["ORDERS_TABLE"])

FAILURE_THRESHOLD = 5
RECOVERY_TIMEOUT = 30  # seconds


def check_circuit(service_name: str) -> str:
    """Check if circuit allows request to proceed."""
    try:
        response = circuit_table.get_item(Key={"service_name": service_name})
        circuit = response.get("Item", {"state": "CLOSED", "failure_count": 0})
    except Exception:
        return "CLOSED"

    state = circuit.get("state", "CLOSED")
    if state == "OPEN":
        last_failure = circuit.get("last_failure_time", 0)
        if time.time() - last_failure > RECOVERY_TIMEOUT:
            circuit_table.put_item(Item={
                "service_name": service_name,
                "state": "HALF_OPEN",
                "failure_count": circuit.get("failure_count", 0),
                "last_failure_time": int(time.time())
            })
            return "HALF_OPEN"
        return "OPEN"
    return state


def record_failure(service_name: str) -> None:
    """Record failed call, potentially opening circuit."""
    try:
        response = circuit_table.get_item(Key={"service_name": service_name})
        circuit = response.get("Item", {"failure_count": 0})
    except Exception:
        circuit = {"failure_count": 0}

    new_count = circuit.get("failure_count", 0) + 1
    new_state = "OPEN" if new_count >= FAILURE_THRESHOLD else "CLOSED"

    circuit_table.put_item(Item={
        "service_name": service_name,
        "state": new_state,
        "failure_count": new_count,
        "last_failure_time": int(time.time()),
        "ttl": int(time.time()) + 3600
    })


def handler(event, context):
    """Lambda handler for payment processing."""
    service_name = f"payment-{event.get('paymentMethod', 'default')}"

    circuit_state = check_circuit(service_name)
    if circuit_state == "OPEN":
        raise Exception(f"Circuit OPEN for {service_name}")

    try:
        result = {
            "transactionId": f"txn-{event['orderId']}-{int(time.time())}",
            "status": "SUCCESS",
            "amount": event["totalAmount"],
            "processedAt": datetime.utcnow().isoformat()
        }
        orders_table.update_item(
            Key={"orderId": event["orderId"]},
            UpdateExpression="SET paymentStatus = :s, transactionId = :t",
            ExpressionAttributeValues={
                ":s": "PAID",
                ":t": result["transactionId"]
            }
        )
        return {"statusCode": 200, "orderId": event["orderId"], "payment": result}
    except Exception as e:
        record_failure(service_name)
        raise
```

## Hands-on: Terraform Infrastructure

Terraform configuration untuk serverless order processing:

```hcl
# terraform/serverless-order-processing/main.tf

locals {
  project     = "tsi-orders"
  environment = "production"
}

# EventBridge Custom Event Bus
resource "aws_cloudwatch_event_bus" "orders" {
  name = "${local.project}-bus"
}

resource "aws_cloudwatch_event_archive" "orders" {
  name             = "${local.project}-archive"
  event_source_arn = aws_cloudwatch_event_bus.orders.arn
  retention_days   = 30
}

# DynamoDB Tables
resource "aws_dynamodb_table" "orders" {
  name         = "${local.project}-orders"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "orderId"

  attribute {
    name = "orderId"
    type = "S"
  }

  point_in_time_recovery { enabled = true }
}

resource "aws_dynamodb_table" "circuit_breaker" {
  name         = "${local.project}-circuit-breaker"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "service_name"

  attribute {
    name = "service_name"
    type = "S"
  }

  ttl {
    attribute_name = "ttl"
    enabled        = true
  }
}

# Lambda with Provisioned Concurrency
resource "aws_lambda_function" "process_payment" {
  function_name = "${local.project}-process-payment"
  runtime       = "python3.12"
  handler       = "payment.handler"
  timeout       = 30
  memory_size   = 512
  role          = aws_iam_role.lambda_execution.arn

  environment {
    variables = {
      CIRCUIT_BREAKER_TABLE = aws_dynamodb_table.circuit_breaker.name
      ORDERS_TABLE          = aws_dynamodb_table.orders.name
    }
  }

  tracing_config { mode = "Active" }
}

resource "aws_lambda_provisioned_concurrency_config" "payment" {
  function_name                  = aws_lambda_function.process_payment.function_name
  provisioned_concurrent_executions = 10
  qualifier                      = aws_lambda_alias.payment_live.name
}

# Step Functions State Machine
resource "aws_sfn_state_machine" "order_saga" {
  name     = "${local.project}-saga"
  role_arn = aws_iam_role.sfn_execution.arn
  definition = templatefile("${path.module}/state-machine.json", {
    process_payment_arn = aws_lambda_function.process_payment.arn
  })

  logging_configuration {
    log_destination        = "${aws_cloudwatch_log_group.sfn.arn}:*"
    include_execution_data = true
    level                  = "ALL"
  }

  tracing_configuration { enabled = true }
}

# CloudWatch Alarms
resource "aws_cloudwatch_metric_alarm" "sfn_failures" {
  alarm_name          = "${local.project}-saga-failures"
  comparison_operator = "GreaterThanThreshold"
  evaluation_periods  = 2
  metric_name         = "ExecutionsFailed"
  namespace           = "AWS/States"
  period              = 300
  statistic           = "Sum"
  threshold           = 5
  alarm_actions       = [aws_sns_topic.alerts.arn]
}
```

## Best Practices

### Design

- **Gunakan Step Functions untuk complex workflows, bukan Lambda chaining** — Direct Lambda-to-Lambda invocation menciptakan tight coupling, cascading timeouts, dan double billing
- **Pilih Standard vs Express berdasarkan use case** — Standard untuk long-running processes (order processing), Express untuk high-volume short tasks (IoT, ETL)
- **Design events dengan schema yang stabil** — Gunakan Schema Registry, terapkan backward-compatible changes (additive fields only)
- **Implement idempotency di setiap Lambda** — Gunakan idempotency key (orderId + timestamp) dan DynamoDB conditional writes

### Implementation

- **Set timeout dan heartbeat di setiap Task state** — Rule of thumb: `TimeoutSeconds = 3x expected duration`, `HeartbeatSeconds = TimeoutSeconds / 3`
- **Gunakan Lambda Destinations untuk async error routing** — Memisahkan error handling dari business logic
- **Compensation transactions harus idempotent** — Gunakan conditional updates di DynamoDB dan check-before-act pattern

### Operations

- **Monitor DLQ depth dan setup automated redrive** — Setiap message di DLQ adalah potential revenue loss
- **Enable X-Ray tracing end-to-end** — API Gateway → Lambda → Step Functions → DynamoDB untuk distributed tracing
- **Set CloudWatch alarm** untuk execution failures, DLQ depth, throttling, dan duration anomalies

### Security

- **Apply least-privilege IAM per Lambda function** — Setiap function memiliki role sendiri dengan permissions minimal
- **Encrypt event payloads yang mengandung PII** — Gunakan KMS customer-managed key, strip sensitive fields sebelum routing ke analytics

### Production Checklist

| Item | Status |
|------|--------|
| Lambda functions have individual IAM roles | Required |
| All Task states have TimeoutSeconds + HeartbeatSeconds | Required |
| Retry policies with exponential backoff + jitter | Required |
| Compensation transactions are idempotent | Required |
| DLQ configured for every SQS queue | Required |
| CloudWatch alarms for failures + DLQ depth | Required |
| X-Ray tracing enabled | Required |
| EventBridge archive enabled | Recommended |
| Provisioned concurrency for latency-sensitive functions | Recommended |
| Secrets in Secrets Manager (not env vars) | Required |
| CloudWatch log retention set (not infinite) | Required |
| Load testing completed | Required |

## Troubleshooting

### Step Functions Execution Stuck

**Problem:** Execution status "Running" tanpa progress.

**Cause:** Lambda timeout lebih lama dari Step Functions `TimeoutSeconds`, atau infinite loop tanpa `HeartbeatSeconds`.

```bash
# Check execution history
aws stepfunctions get-execution-history \
  --execution-arn "arn:aws:states:ap-southeast-1:123456789012:execution:tsi-order-saga:exec-123" \
  --reverse-order --max-results 10

# Stop stuck execution
aws stepfunctions stop-execution \
  --execution-arn "..." \
  --cause "Manual stop: task state stuck"
```

**Fix:** Tambahkan `HeartbeatSeconds` dan `TimeoutSeconds` ke setiap Task state.

### EventBridge Rules Not Triggering

**Problem:** Events dikirim tetapi rules tidak trigger.

**Cause:** Event pattern mismatch — case sensitivity atau incorrect nesting.

```bash
# Test event pattern matching
aws events test-event-pattern \
  --event-pattern '{"source":["com.tsi.orders"],"detail-type":["OrderCreated"]}' \
  --event '{"source":"com.tsi.orders","detail-type":"OrderCreated","detail":{"orderId":"123"}}'
```

**Fix:** Gunakan `test-event-pattern` API untuk validate pattern sebelum deploy. `source` dan `detail-type` are case-sensitive.

### Lambda Cold Start Causing Timeout

**Problem:** Intermittent timeout errors karena cold start pada payment function.

```bash
# Check cold start frequency
aws logs start-query \
  --log-group-name "/aws/lambda/tsi-orders-process-payment" \
  --query-string 'filter @type = "REPORT" | stats count(@initDuration) as coldStarts, avg(@initDuration) as avgColdStart by bin(1h)'
```

**Fix:** Enable provisioned concurrency. Monitor `ProvisionedConcurrencySpilloverInvocations` — jika > 0, tingkatkan provisioned concurrency.

### DLQ Messages Accumulating

**Problem:** Dead-letter queue terus bertambah tanpa reprocessing.

```bash
# Start DLQ redrive
aws sqs start-message-move-task \
  --source-arn "arn:aws:sqs:ap-southeast-1:123456789012:tsi-orders-payment-dlq" \
  --destination-arn "arn:aws:sqs:ap-southeast-1:123456789012:tsi-orders-payment-queue" \
  --max-number-of-messages-per-second 10
```

**Fix:** Implement scheduled Lambda untuk automatic DLQ redrive setelah health check confirms downstream service recovered.

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI pada Scale Phase (2022 Q1) dengan 3 EKS clusters dan $85K/month cloud spend menghadapi bottleneck pada monolithic order processor — single point of failure yang tidak bisa scale independently saat flash sale events mencapai 10K+ orders/hour.

### Apa yang Dilakukan

- Migrasi order processing dari monolith ke serverless architecture menggunakan Step Functions saga orchestration
- Implementasi EventBridge dengan content-based routing untuk decouple order pipeline dari fraud detection dan analytics
- Deploy circuit breaker pattern dengan DynamoDB untuk protect downstream payment services
- Setup provisioned concurrency pada payment Lambda untuk eliminate cold start pada critical path
- Konfigurasi DLQ + automated redrive untuk handle failed orders tanpa manual intervention

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Processing Latency | 2.5 sec avg | 1.0 sec avg | 60% reduction |
| Availability | 99.5% | 99.95% | 10x fewer outages |
| Max Throughput | 5K orders/hour | 50K+ orders/hour | 10x capacity |
| Deployment Time | 15-20 min | 30 sec per function | 97% faster |
| Cost (order processing) | $3,200/month | $1,800/month | 44% savings |
| MTTR | 25 min | 5 min | 80% reduction |
| Failed Order Recovery | Manual | Automatic DLQ redrive | Automated |

### Lessons Learned

- Step Functions Saga pattern dengan compensation logic memastikan data consistency — jika payment gagal, inventory otomatis di-release
- EventBridge content-based routing memungkinkan penambahan consumer baru tanpa mengubah order pipeline
- Jangan gunakan Express Workflow untuk long-running processes — Standard Workflow memberikan exactly-once semantics
- Jangan abaikan idempotency — network retries bisa menyebabkan duplicate processing
- Gunakan Lambda Powertools untuk structured logging, tracing, dan idempotency — mengurangi boilerplate secara signifikan

## Selanjutnya

Artikel berikutnya: [Belajar AWS #14: Serverless Containers](/posts/belajar-aws-14-serverless-containers/) — menjalankan containers tanpa manage infrastructure menggunakan ECS Fargate dan App Runner.

Topik terkait:
- [Serverless Land - AWS Patterns Collection](https://serverlessland.com/)
- [Powertools for AWS Lambda (Python)](https://docs.powertools.aws.dev/lambda/python/latest/)
- [AWS Well-Architected Serverless Lens](https://docs.aws.amazon.com/wellarchitected/latest/serverless-applications-lens/welcome.html)

## Referensi

1. [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/)
2. [AWS Step Functions Developer Guide](https://docs.aws.amazon.com/step-functions/latest/dg/)
3. [Amazon EventBridge User Guide](https://docs.aws.amazon.com/eventbridge/latest/userguide/)
4. [Lambda Power Tuning](https://docs.aws.amazon.com/lambda/latest/operatorguide/profile-functions.html)
5. [Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart.html)
6. [EventBridge Pipes](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-pipes.html)
7. [Step Functions JSONata Support](https://docs.aws.amazon.com/step-functions/latest/dg/transforming-data.html)
8. [Powertools for AWS Lambda](https://docs.powertools.aws.dev/lambda/python/latest/)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #12: Landing Zone Automation](/posts/belajar-aws-12-landing-zone-automation/)

➡️ **Selanjutnya:** [Belajar AWS #14: Serverless Containers](/posts/belajar-aws-14-serverless-containers/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
