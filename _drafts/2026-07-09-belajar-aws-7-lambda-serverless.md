---
layout: post
title: "Belajar AWS #7: Lambda & Serverless"
date: 2026-07-09T09:00:00+0700
description: "Pelajari AWS Lambda untuk serverless computing, event-driven architecture dengan S3, SNS/SQS, EventBridge, dan best practices production."
categories:
  - cloud
  - aws
tags:
  - aws-series
  - aws-advanced
  - lambda
image:
  path: https://picsum.photos/id/8/1920/1280.webp
  alt: Belajar AWS - Lambda dan Serverless Architecture untuk event-driven processing
  lqip: ''
pin: false
toc: true
comments: true
math: false
mermaid: true
---

> 📚 Artikel #7 dari 14 dalam seri Belajar AWS | Level: Advanced

AWS Lambda memungkinkan kita menjalankan code tanpa manage servers — bayar hanya saat code berjalan. Artikel ini membahas event-driven architecture dengan Lambda, integrasi dengan S3, SNS/SQS, dan EventBridge untuk scheduled jobs. Kita juga akan melihat bagaimana TSI berhasil mengurangi biaya compute 85% dengan migrasi ke serverless.

> Jika Anda belum membaca artikel sebelumnya, mulai dari [Belajar AWS #6: EKS Production Setup](/posts/belajar-aws-6-eks-production-setup/).

## Prerequisites

- AWS Account dengan IAM permissions ([Belajar AWS #1: IAM Best Practices](/posts/belajar-aws-1-iam-best-practices/))
- Pemahaman dasar [Belajar AWS #4: S3 Storage](/posts/belajar-aws-4-s3-storage/)
- Python atau Node.js knowledge
- Terraform basics

## Konsep Lambda

### Lambda Execution Model

Lambda mengikuti model sederhana: event masuk → function dijalankan → response dikembalikan. AWS mengelola semua infrastructure di belakang layar.

```mermaid
flowchart LR
    subgraph Sources["Event Sources"]
        A1[API Gateway]
        A2[S3 Events]
        A3[SQS Queue]
        A4[SNS Topic]
        A5[EventBridge]
    end
    subgraph Lambda["Lambda Function"]
        B1[Handler] --> B2[Business Logic] --> B3[Response]
    end
    A1 --> B1
    A2 --> B1
    A3 --> B1
    A4 --> B1
    A5 --> B1
```

### Key Concepts

| Concept | Deskripsi |
|---------|-----------|
| **Cold Start** | Initial container startup time (100ms - 10s) |
| **Warm Start** | Reuse existing container (~1ms) |
| **Concurrency** | Jumlah simultaneous executions |
| **Provisioned Concurrency** | Pre-warmed containers untuk low latency |
| **Layers** | Shared code/dependencies across functions |
| **Dead Letter Queue** | Destination untuk failed invocations |

## Event-Driven Architecture

Event-driven architecture memisahkan producer dari consumer melalui event source. Lambda berfungsi sebagai consumer yang otomatis di-trigger oleh events.

```mermaid
flowchart LR
    P[Producer] -->|Emit| ES[Event Source]
    ES -->|Trigger| LF[Lambda Function]
    LF -->|Output| TS[Target Service]
```

**Pattern umum di production:**

| Pattern | Flow | Use Case |
|---------|------|----------|
| Image Processing | S3 Upload → S3 Event → Lambda → S3 | Thumbnail generation |
| Notifications | Order Service → SNS → Lambda → SES | Transactional email |
| Scheduled Jobs | EventBridge → Lambda → Database | Cleanup, reports |
| API Backend | Client → API Gateway → Lambda → DynamoDB | REST/HTTP API |

## Lambda Function Examples

### Python Lambda (Image Processing)

```python
import json
import boto3
from PIL import Image
import io

s3 = boto3.client('s3')

def handler(event, context):
    """Process uploaded images - create thumbnails"""
    
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']
    
    if 'thumbnails/' in key:
        return {'statusCode': 200, 'body': 'Skipped thumbnail'}
    
    try:
        # Download original image
        response = s3.get_object(Bucket=bucket, Key=key)
        image_content = response['Body'].read()
        
        # Create thumbnail
        image = Image.open(io.BytesIO(image_content))
        image.thumbnail((200, 200))
        
        # Save thumbnail
        buffer = io.BytesIO()
        image.save(buffer, 'JPEG', quality=85)
        buffer.seek(0)
        
        thumb_key = key.replace('original/', 'thumbnails/')
        s3.put_object(
            Bucket=bucket,
            Key=thumb_key,
            Body=buffer,
            ContentType='image/jpeg'
        )
        
        return {
            'statusCode': 200,
            'body': json.dumps({'thumbnail': thumb_key})
        }
    except Exception as e:
        print(f"Error processing {key}: {str(e)}")
        raise e
```

### Node.js Lambda (Notification)

```javascript
const AWS = require('aws-sdk');
const ses = new AWS.SES();

exports.handler = async (event) => {
    const message = JSON.parse(event.Records[0].Sns.Message);
    
    const params = {
        Destination: {
            ToAddresses: [message.email]
        },
        Message: {
            Body: {
                Html: {
                    Data: `<h1>${message.subject}</h1><p>${message.body}</p>`
                }
            },
            Subject: { Data: message.subject }
        },
        Source: process.env.SENDER_EMAIL
    };
    
    try {
        await ses.sendEmail(params).promise();
        return { statusCode: 200, body: 'Email sent' };
    } catch (error) {
        console.error('Error sending email:', error);
        throw error;
    }
};
```

## Terraform Deployment

### Lambda Function dengan S3 Trigger

```hcl
resource "aws_lambda_function" "image_processor" {
  filename         = "lambda.zip"
  function_name    = "image-processor"
  role            = aws_iam_role.lambda.arn
  handler         = "main.handler"
  runtime         = "python3.11"
  timeout         = 60
  memory_size     = 512

  environment {
    variables = {
      BUCKET_NAME = aws_s3_bucket.images.id
    }
  }

  layers = [aws_lambda_layer_version.pillow.arn]
}

resource "aws_s3_bucket_notification" "image_upload" {
  bucket = aws_s3_bucket.images.id

  lambda_function {
    lambda_function_arn = aws_lambda_function.image_processor.arn
    events              = ["s3:ObjectCreated:*"]
    filter_prefix       = "original/"
    filter_suffix       = ".jpg"
  }
}

resource "aws_lambda_permission" "s3_invoke" {
  statement_id  = "AllowS3Invoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.image_processor.function_name
  principal     = "s3.amazonaws.com"
  source_arn    = aws_s3_bucket.images.arn
}
```

### Scheduled Job dengan EventBridge

```hcl
resource "aws_cloudwatch_event_rule" "daily_cleanup" {
  name                = "daily-db-cleanup"
  description         = "Trigger DB cleanup Lambda daily at midnight UTC"
  schedule_expression = "cron(0 0 * * ? *)"
}

resource "aws_cloudwatch_event_target" "cleanup_lambda" {
  rule      = aws_cloudwatch_event_rule.daily_cleanup.name
  target_id = "db-cleanup-lambda"
  arn       = aws_lambda_function.db_cleanup.arn
}

resource "aws_lambda_permission" "eventbridge_invoke" {
  statement_id  = "AllowEventBridgeInvoke"
  action        = "lambda:InvokeFunction"
  function_name = aws_lambda_function.db_cleanup.function_name
  principal     = "events.amazonaws.com"
  source_arn    = aws_cloudwatch_event_rule.daily_cleanup.arn
}
```

## API Gateway Integration

API Gateway memungkinkan Lambda menjadi backend HTTP API tanpa manage web server:

```hcl
resource "aws_apigatewayv2_api" "main" {
  name          = "api"
  protocol_type = "HTTP"
}

resource "aws_apigatewayv2_integration" "lambda" {
  api_id           = aws_apigatewayv2_api.main.id
  integration_type = "AWS_PROXY"
  integration_uri  = aws_lambda_function.api.invoke_arn
}

resource "aws_apigatewayv2_route" "main" {
  api_id    = aws_apigatewayv2_api.main.id
  route_key = "ANY /{proxy+}"
  target    = "integrations/${aws_apigatewayv2_integration.lambda.id}"
}
```

## Best Practices

- **Single responsibility** — satu function, satu tugas. Jangan buat monolithic Lambda
- **Environment variables** — gunakan untuk configuration, jangan hardcode
- **Error handling** — implement proper retry logic dan Dead Letter Queue (DLQ)
- **Lambda Layers** — share dependencies across functions untuk reduce package size
- **Monitoring** — CloudWatch Logs + X-Ray tracing untuk observability
- **Provisioned Concurrency** — gunakan untuk latency-sensitive workloads (menghindari cold start)
- **Timeout configuration** — set timeout sesuai expected execution time, jangan default 3 detik

> 💡 **Tip:** Gunakan `batch_size` pada SQS trigger untuk process multiple messages per invocation — lebih efisien daripada satu message per invocation.

## 🏢 Studi Kasus: TechStartup Indonesia

**Konteks:** TSI memasuki fase Scale (Q1 2022) dengan 500K DAU dan 10,000+ product images di-upload sellers setiap hari. Sistem EC2-based yang ada tidak bisa handle flash sale traffic dan membuang biaya untuk idle compute 24/7.

### Apa yang Dilakukan

- Migrasi image processing dari EC2 workers (2x m5.large) ke Lambda dengan S3 event trigger
- Decouple notification system dari Order Service menggunakan SNS → SQS → Lambda pipeline
- Replace cron jobs di EC2 dengan EventBridge scheduled rules + Lambda functions
- Implement Dead Letter Queue (DLQ) untuk setiap Lambda function
- Setup CloudWatch alarms untuk error monitoring

### Metrics

| Metric | Sebelum | Sesudah | Perubahan |
|--------|---------|---------|-----------|
| Image Processing Time | 15-30 sec | 2-5 sec | -85% |
| Notification Latency | 2-5 sec | < 500ms | -90% |
| API Response Time | 2-5 sec | < 200ms | -95% |
| Monthly Compute Cost | $310 | $45 | -85% |
| Failed Notifications | 5% | 0.1% | -98% |
| Scaling Time | 5-10 min (manual) | Instant (auto) | Eliminated |

### Lessons Learned

- **Cold start mitigation** — Provisioned Concurrency wajib untuk critical path functions yang butuh consistent latency
- **DLQ adalah mandatory** — tanpa DLQ, failed messages hilang tanpa trace. Policy TSI: "No Lambda without DLQ"
- **Batch processing** — `batch_size=10` pada SQS trigger jauh lebih efisien daripada `batch_size=1`, dengan partial batch failure handling
- **Lambda Layers** — shared dependencies (Pillow, psycopg2) di-package sebagai layers, mengurangi deployment size dan mempercepat cold start
- **Structured logging** — gunakan AWS Lambda Powertools untuk consistent log format yang mudah di-query di CloudWatch Insights

## Selanjutnya

Artikel berikutnya: [Belajar AWS #8: Step Functions](/posts/belajar-aws-8-step-functions/) — orchestrate complex workflows seperti order processing dengan state machines.

Topik terkait:
- [AWS Lambda Developer Guide](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
- [Serverless Application Model (SAM)](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html)
- [Lambda Powertools for Python](https://docs.powertools.aws.dev/lambda/python/latest/)

## Referensi

1. [AWS Lambda Documentation](https://docs.aws.amazon.com/lambda/latest/dg/welcome.html)
2. [Lambda Best Practices](https://docs.aws.amazon.com/lambda/latest/dg/best-practices.html)
3. [Lambda Event Source Mappings](https://docs.aws.amazon.com/lambda/latest/dg/invocation-eventsourcemapping.html)
4. [Amazon EventBridge Scheduler](https://docs.aws.amazon.com/scheduler/latest/UserGuide/what-is-scheduler.html)
5. [API Gateway HTTP APIs](https://docs.aws.amazon.com/apigateway/latest/developerguide/http-api.html)
6. [Lambda Provisioned Concurrency](https://docs.aws.amazon.com/lambda/latest/dg/provisioned-concurrency.html)
7. [AWS Lambda Powertools](https://docs.powertools.aws.dev/lambda/python/latest/)

---

## Navigasi Series

⬅️ **Sebelumnya:** [Belajar AWS #6: EKS Production Setup](/posts/belajar-aws-6-eks-production-setup/)

➡️ **Selanjutnya:** [Belajar AWS #8: Step Functions](/posts/belajar-aws-8-step-functions/)

📚 [Kembali ke Series Index](/posts/belajar-aws-series-index/)
