---
layout: post
title: "Observe CloudFront usage and audit S3 content changes with CloudTrail"
date: 2026-11-29T09:00:00+0700
description: "Learn how to measure static-site usage with native CloudFront reporting, capture detailed viewer requests in S3, and attribute object changes to an AWS…"
categories:
  - aws
tags:
  - aws
  - cloudfront
  - s3
  - cloudtrail
  - cloudfront-reports
  - english
image:
  path: /assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/cover.png
toc: true
comments: true
lang: en
lab:
  level: "Intermediate"
  durasi: "60–90 minutes"
  lang: "en"
  pair: "mx08w8jr-f4f81f"
---
<section class="lab-card" data-lang="en" aria-label="Lab summary">
<ul class="lab-stats"><li><span>Level</span><b>Intermediate</b></li><li><span>Duration</span><b>60–90 minutes</b></li><li><span>Region</span><b>us-east-1</b></li></ul>
<ul class="lab-services"><li><span class="lab-svc-ic" style="background-image:url('/assets/img/aws/cloudfront.svg')" aria-hidden="true"></span>CloudFront</li><li><span class="lab-svc-ic" style="background-image:url('/assets/img/aws/s3.svg')" aria-hidden="true"></span>Amazon S3</li><li><span class="lab-svc-ic" style="background-image:url('/assets/img/aws/cloudtrail.svg')" aria-hidden="true"></span>CloudTrail</li></ul>
<div class="lab-actions"><a class="lab-btn" href="#step-1">Jump to the steps ↓</a></div>
</section>

> **Summary**
>
> Learn how to measure static-site usage with native CloudFront reporting, capture detailed viewer requests in S3, and attribute object changes to an AWS identity using CloudTrail data events. You will prove the design by generating viewer traffic, modifying a page, and locating the corresponding audit record.
{: .prompt-info }

Resource IDs, timestamps, IP addresses, and account IDs in the sample outputs are illustrative.

## Learning objectives

By the end of this lab, you will be able to:

- Distinguish CloudFront usage reports, CloudWatch metrics, and standard access logs.
- Publish content from a private S3 bucket through CloudFront using origin access control (OAC).
- Explain why S3 object data events are not captured by a default CloudTrail configuration.
- Configure a multi-Region trail with write-only data events scoped to one content bucket.
- Use a CloudTrail record to identify who changed an object, when the change occurred, and which key was affected.
- Explain why S3 versioning helps recovery but does not provide caller attribution.

## Scenario

A technical training provider publishes approximately 140 course pages and downloadable study guides through a static website. The site receives about 2.5 million viewer requests per month, and six content editors are authorized to update material.

The CloudOps team must meet these requirements:

- Identify frequently requested pages and understand viewer and usage trends without operating analytics servers.
- Keep the S3 origin private so viewers must use CloudFront.
- Investigate unauthorized page changes and attribute each object write to an AWS identity.
- Begin an investigation within 15 minutes of a reported change, while recognizing that log delivery is asynchronous.
- Avoid recording every object read because the resulting data-event volume would exceed the audit budget.
- Retain previous object versions so an approved page can be restored after an unwanted edit.

The design uses CloudFront reports and standard logs for viewer activity, and a CloudTrail trail with narrowly scoped S3 data events for object-write attribution. No EC2 instance or scheduled Lambda function is required.

## How it works

CloudFront provides several complementary views of activity. Console reports summarize areas such as usage, cache statistics, popular objects, top referrers, and viewers. They are useful for trends, but they are not real-time investigation tools. Standard logs provide individual viewer-request records in S3, including the URI stem, HTTP status, response bytes, edge location, referrer, and user agent. CloudWatch metrics provide another aggregated view for monitoring and alarms.

CloudTrail answers a different question: **which identity performed an AWS API action?** A new account has CloudTrail Event history for supported management events, but this does not mean that every S3 object operation is recorded. S3 `PutObject` and `DeleteObject` operations are data events, which must be explicitly selected for a trail. Event history retains management events for 90 days; a trail is required for ongoing delivery to S3 and for the data-event evidence used in this lab.

The trail below records management events and write-only S3 data events for one bucket. Restricting the selector to that bucket and setting `readOnly` to `false` prevents high-volume `GetObject` traffic from being collected. CloudTrail then delivers compressed JSON records to the audit bucket. Those records contain fields such as `eventName`, `eventTime`, `userIdentity`, `sourceIPAddress`, and `requestParameters`.

| Signal | Primary question | Lab evidence |
|---|---|---|
| CloudFront console reports | Which content and usage patterns are prominent? | Popular objects, usage, viewers, and referrer reports |
| CloudFront standard logs | What happened for an individual viewer request? | Gzip-compressed request records in S3 |
| CloudTrail management events | Who changed account or service configuration? | Management-event records in the trail |
| CloudTrail S3 data events | Who wrote or deleted a content object? | `PutObject` record with caller and object key |
| S3 versioning | Can the previous object content be recovered? | Multiple versions of `index.html` |

A successful page update does not guarantee that viewers immediately see the new bytes: CloudFront can continue serving a cached object. Audit evidence is independent of cache behavior, so do not use the rendered page as proof that an API change did or did not occur.

## Architecture

![CloudFront serves private S3 content while viewer requests and object-write audit evidence are delivered to separate log buckets.](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/observe-cloudfront-usage-and-audit-s3-content-changes-with-c-diagram-1.svg){: .light }
![CloudFront serves private S3 content while viewer requests and object-write audit evidence are delivered to separate log buckets.](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/observe-cloudfront-usage-and-audit-s3-content-changes-with-c-diagram-1-dark.svg){: .dark }
*CloudFront serves private S3 content while viewer requests and object-write audit evidence are delivered to separate log buckets.*

Data flow:

1. A viewer requests a page from the CloudFront distribution domain.
2. CloudFront retrieves an uncached object from S3 using OAC-signed requests.
3. The content bucket policy allows only the intended distribution through its `SourceArn`.
4. CloudFront asynchronously delivers standard access logs to the access log bucket.
5. When an editor writes an object, CloudTrail evaluates the advanced event selectors.
6. A matching write event is included in a CloudTrail log file and delivered to the audit bucket.
7. The CloudOps engineer uses CloudFront reports for usage analysis and the CloudTrail record for attribution.

## Prerequisites

You need:

- An AWS account that can create S3 buckets, CloudFront distributions, and a CloudTrail trail.
- AWS CLI v2, Python 3, `curl`, and `gzip`. AWS CloudShell provides a suitable Linux environment.
- Outbound HTTPS access from the shell.
- A region selection of **US East (N. Virginia), `us-east-1`**. CloudFront is global, but this lab consistently creates its regional resources and reads CloudFront metrics there.

The following policy covers the CLI operations used by the lab. It is scoped to the `cf-audit-lab-` resource prefix where S3 and CloudTrail support resource-level permissions. Some CloudFront create, list, and distribution operations require `*`; scope them further with organizations, permission boundaries, or separate deployment roles in a production environment. If you change `PREFIX`, also change the S3 resource prefixes and CloudTrail trail ARN pattern.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "IdentifyCallerAndListBuckets",
      "Effect": "Allow",
      "Action": [
        "sts:GetCallerIdentity",
        "s3:ListAllMyBuckets"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ManageLabBuckets",
      "Effect": "Allow",
      "Action": [
        "s3:CreateBucket",
        "s3:DeleteBucket",
        "s3:GetBucketLocation",
        "s3:ListBucket",
        "s3:ListBucketVersions",
        "s3:GetBucketAcl",
        "s3:PutBucketAcl",
        "s3:GetBucketPolicy",
        "s3:PutBucketPolicy",
        "s3:GetPublicAccessBlock",
        "s3:PutPublicAccessBlock",
        "s3:GetBucketVersioning",
        "s3:PutBucketVersioning",
        "s3:GetEncryptionConfiguration",
        "s3:PutEncryptionConfiguration",
        "s3:GetBucketTagging",
        "s3:PutBucketTagging",
        "s3:GetBucketOwnershipControls",
        "s3:PutBucketOwnershipControls"
      ],
      "Resource": "arn:aws:s3:::cf-audit-lab-*"
    },
    {
      "Sid": "ManageLabObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:DeleteObjectVersion"
      ],
      "Resource": "arn:aws:s3:::cf-audit-lab-*/*"
    },
    {
      "Sid": "ManageLabCloudFrontResources",
      "Effect": "Allow",
      "Action": [
        "cloudfront:CreateDistribution",
        "cloudfront:GetDistribution",
        "cloudfront:GetDistributionConfig",
        "cloudfront:UpdateDistribution",
        "cloudfront:DeleteDistribution",
        "cloudfront:ListDistributions",
        "cloudfront:CreateOriginAccessControl",
        "cloudfront:GetOriginAccessControl",
        "cloudfront:DeleteOriginAccessControl",
        "cloudfront:ListOriginAccessControls",
        "cloudfront:TagResource",
        "cloudfront:ListTagsForResource"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ReadCloudTrailConfiguration",
      "Effect": "Allow",
      "Action": [
        "cloudtrail:DescribeTrails",
        "cloudtrail:ListTrails"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ManageLabTrail",
      "Effect": "Allow",
      "Action": [
        "cloudtrail:CreateTrail",
        "cloudtrail:GetTrail",
        "cloudtrail:GetTrailStatus",
        "cloudtrail:PutEventSelectors",
        "cloudtrail:GetEventSelectors",
        "cloudtrail:StartLogging",
        "cloudtrail:StopLogging",
        "cloudtrail:DeleteTrail",
        "cloudtrail:AddTags"
      ],
      "Resource": "arn:aws:cloudtrail:us-east-1:*:trail/cf-audit-lab-*"
    },
    {
      "Sid": "CheckTaggedLabResources",
      "Effect": "Allow",
      "Action": "tag:GetResources",
      "Resource": "*"
    }
  ]
}
```

### Check prerequisites

**Console:** CloudShell → open a terminal with the Region set to **US East (N. Virginia)**.

**CLI:** confirm the tools, caller identity, and CloudFront API access.

```bash
aws --version
python3 --version
aws sts get-caller-identity
aws cloudfront list-distributions \
  --query 'DistributionList.Quantity' \
  --output text
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>8 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">aws-cli/2.27.0&#32;Python/3.13.2&#32;Linux/6.1.0&#32;exe/x86_64.amzn.2023</span><span class="ln">Python&#32;3.13.2</span><span class="ln">{</span><span class="ln">&#32;&#32;&#32;&#32;&quot;UserId&quot;:&#32;&quot;AIDAEXAMPLELABOPERATOR&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;Account&quot;:&#32;&quot;111122223333&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;Arn&quot;:&#32;&quot;arn:aws:iam::111122223333:user/lab-operator&quot;</span><span class="ln">}</span><span class="ln">0</span></div></div>
</div></details>

No VPC, NAT gateway, or EC2 quota is involved. If an organization service control policy or permission boundary denies CloudFront, CloudTrail, or S3 log delivery, resolve that before continuing.

## Cost estimate

This lab does not have a fixed hourly price. The total depends on account Free Tier eligibility, the number of requests, data transfer, log volume, and how long the buckets remain. Check the current pricing pages or use the AWS Pricing Calculator before running it in a shared account.

| Component | What can be billed | How this lab limits cost |
|---|---|---|
| CloudFront | Viewer requests and data transfer to the internet | Six small HTML requests and no large media files |
| CloudFront reports and standard logging | Report access has no separate analytics infrastructure; log storage and related S3 requests still apply | Only a few small log files are generated |
| S3 content bucket | Storage and object requests | Two small HTML objects and two versions of one page |
| S3 log buckets | Storage, object uploads, and downloads | Buckets are deleted during cleanup |
| CloudTrail management events | The first copy of ongoing management events delivered by a trail has no additional CloudTrail delivery charge; S3 storage still applies | One short-lived trail |
| CloudTrail data events | Charged according to the number and type of recorded events | Write-only selector scoped to one bucket; object reads are excluded |
| Optional CloudWatch or Athena analysis | Metrics, log ingestion, storage, or queries depending on the features added | Not required for the core lab |

For a short run with the small files in this lab, usage charges are normally limited, but **do not assume the run is free**. Existing account usage and Free Tier status can change the bill. Set an AWS Budgets alert if the account does not already have one, and complete the cleanup steps.

## Steps

<ol class="lab-steps" aria-label="Step map"><li><a href="#step-1">Set consistent names and create a working directory</a></li><li><a href="#step-2">Create the private, versioned content bucket</a></li><li><a href="#step-3">Prepare the CloudFront standard log bucket</a></li><li><a href="#step-4">Create a CloudTrail trail scoped to content writes</a></li><li><a href="#step-5">Create the OAC-protected CloudFront distribution</a></li><li><a href="#step-6">Generate viewer traffic and inspect usage evidence</a></li><li><a href="#step-7">Modify a page and find the object-write audit record</a></li></ol>


### 1. Set consistent names and create a working directory
{: #step-1 }

Define every resource name before creating anything so the same values can be reused during verification and cleanup.

**Console:** CloudShell → confirm that the terminal remains in **US East (N. Virginia)**.

**CLI:** set the lab variables. Keep `REGION` as `us-east-1`; change `PREFIX` only if you also update the prerequisite IAM policy.

```bash
export REGION="us-east-1"
export PREFIX="cf-audit-lab"
export LAB_ID="${PREFIX}-$(date +%s)"
export ACCOUNT_ID="$(aws sts get-caller-identity --query Account --output text)"
export CONTENT_BUCKET="${LAB_ID}-content-${ACCOUNT_ID}"
export LOG_BUCKET="${LAB_ID}-access-logs-${ACCOUNT_ID}"
export AUDIT_BUCKET="${LAB_ID}-cloudtrail-${ACCOUNT_ID}"
export TRAIL_NAME="${LAB_ID}-trail"
export OAC_NAME="${LAB_ID}-oac"
export WORK_DIR="${HOME}/${LAB_ID}"

mkdir -p "${WORK_DIR}"

printf 'REGION=%s\nACCOUNT_ID=%s\nLAB_ID=%s\nCONTENT_BUCKET=%s\nWORK_DIR=%s\n' \
  "${REGION}" "${ACCOUNT_ID}" "${LAB_ID}" "${CONTENT_BUCKET}" "${WORK_DIR}"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">REGION=us-east-1</span><span class="ln">ACCOUNT_ID=111122223333</span><span class="ln">LAB_ID=cf-audit-lab-1741564800</span><span class="ln">CONTENT_BUCKET=cf-audit-lab-1741564800-content-111122223333</span><span class="ln">WORK_DIR=/home/cloudshell-user/cf-audit-lab-1741564800</span></div></div>
</div></details>

**Why:** The timestamp and account ID make the globally unique S3 bucket names unlikely to collide. Saving all names in shell variables also prevents verification or cleanup commands from accidentally targeting another workload.

### 2. Create the private, versioned content bucket
{: #step-2 }

Create the origin bucket, block public access, enable versioning and encryption, and upload two small pages.

**Console:** S3 → Buckets → Create bucket

1. Use the value of `CONTENT_BUCKET` as the **Bucket name** and select **US East (N. Virginia)**.
2. Keep **Block all public access** enabled.
3. Enable **Bucket Versioning** and select **Server-side encryption with Amazon S3 managed keys (SSE-S3)**.
4. Add the tag `LabId` with the value of `LAB_ID`.
5. Create the bucket and upload `index.html` plus `guides/start.html` after creating them locally.

![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-2.png)

**CLI:** create and configure the bucket, then upload the content.

```bash
aws s3api create-bucket \
  --bucket "${CONTENT_BUCKET}" \
  --region "${REGION}"

aws s3api put-public-access-block \
  --bucket "${CONTENT_BUCKET}" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-versioning \
  --bucket "${CONTENT_BUCKET}" \
  --versioning-configuration Status=Enabled

aws s3api put-bucket-encryption \
  --bucket "${CONTENT_BUCKET}" \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        },
        "BucketKeyEnabled": true
      }
    ]
  }'

aws s3api put-bucket-tagging \
  --bucket "${CONTENT_BUCKET}" \
  --tagging "TagSet=[{Key=LabId,Value=${LAB_ID}}]"

mkdir -p "${WORK_DIR}/guides"

cat > "${WORK_DIR}/index.html" <<'EOF'
<!doctype html>
<html lang="en">
  <head><title>Course catalog</title></head>
  <body>
    <h1>Technical courses</h1>
    <p>Approved catalog revision 1.</p>
    <a href="/guides/start.html">Getting started guide</a>
  </body>
</html>
EOF

cat > "${WORK_DIR}/guides/start.html" <<'EOF'
<!doctype html>
<html lang="en">
  <head><title>Getting started</title></head>
  <body><h1>Getting started</h1><p>Choose a learning track.</p></body>
</html>
EOF

aws s3api put-object \
  --bucket "${CONTENT_BUCKET}" \
  --key "index.html" \
  --body "${WORK_DIR}/index.html" \
  --content-type "text/html"

aws s3api put-object \
  --bucket "${CONTENT_BUCKET}" \
  --key "guides/start.html" \
  --body "${WORK_DIR}/guides/start.html" \
  --content-type "text/html"

aws s3api get-bucket-versioning \
  --bucket "${CONTENT_BUCKET}" \
  --query 'Status' \
  --output text

aws s3api list-objects-v2 \
  --bucket "${CONTENT_BUCKET}" \
  --query 'Contents[].Key' \
  --output json
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">Enabled</span><span class="ln">[</span><span class="ln">&#32;&#32;&#32;&#32;&quot;guides/start.html&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;index.html&quot;</span><span class="ln">]</span></div></div>
</div></details>

The `put-object` responses also contain an ETag and a version ID. Version IDs are needed to recover a specific revision later.

**Why:** Public Access Block keeps the origin private, while versioning preserves previous content for recovery. Neither feature records which identity called `PutObject`; that evidence will come from CloudTrail.

### 3. Prepare the CloudFront standard log bucket
{: #step-3 }

Create a separate destination for viewer request logs and grant the S3 log-delivery group the permissions required by the distribution logging configuration used in this lab.

**Console:** S3 → Buckets → Create bucket

1. Create `LOG_BUCKET` in `us-east-1`, enable Public Access Block and default SSE-S3 encryption, and add the `LabId` tag.
2. Under **Object Ownership**, select **ACLs enabled** and **Bucket owner preferred**.
3. In the bucket ACL, grant the **S3 log delivery group** **Write** and **Read ACP** permissions. Do not grant public access.

**CLI:** create the bucket, set its security controls, and configure log delivery.

```bash
aws s3api create-bucket \
  --bucket "${LOG_BUCKET}" \
  --region "${REGION}"

aws s3api put-public-access-block \
  --bucket "${LOG_BUCKET}" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-encryption \
  --bucket "${LOG_BUCKET}" \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'

aws s3api put-bucket-tagging \
  --bucket "${LOG_BUCKET}" \
  --tagging "TagSet=[{Key=LabId,Value=${LAB_ID}}]"

aws s3api put-bucket-ownership-controls \
  --bucket "${LOG_BUCKET}" \
  --ownership-controls '{
    "Rules": [
      {
        "ObjectOwnership": "BucketOwnerPreferred"
      }
    ]
  }'

export OWNER_ID="$(
  aws s3api list-buckets --query 'Owner.ID' --output text
)"

cat > "${WORK_DIR}/log-bucket-acl.json" <<EOF
{
  "Owner": {
    "ID": "${OWNER_ID}"
  },
  "Grants": [
    {
      "Grantee": {
        "Type": "Group",
        "URI": "http://acs.amazonaws.com/groups/s3/LogDelivery"
      },
      "Permission": "WRITE"
    },
    {
      "Grantee": {
        "Type": "Group",
        "URI": "http://acs.amazonaws.com/groups/s3/LogDelivery"
      },
      "Permission": "READ_ACP"
    }
  ]
}
EOF

aws s3api put-bucket-acl \
  --bucket "${LOG_BUCKET}" \
  --access-control-policy "file://${WORK_DIR}/log-bucket-acl.json"

aws s3api get-bucket-ownership-controls \
  --bucket "${LOG_BUCKET}" \
  --query 'OwnershipControls.Rules[0].ObjectOwnership' \
  --output text

aws s3api get-bucket-acl \
  --bucket "${LOG_BUCKET}" \
  --query 'Grants[?Grantee.Type==`Group`].[Permission]' \
  --output json
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">BucketOwnerPreferred</span><span class="ln">[</span><span class="ln">&#32;&#32;&#32;&#32;&quot;WRITE&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;READ_ACP&quot;</span><span class="ln">]</span></div></div>
</div></details>

**Why:** The legacy S3 logging configuration used by the distribution needs the log-delivery ACL entries. Leaving the bucket at `BucketOwnerEnforced` disables ACL-based delivery and can result in a distribution that serves content but never produces log files.

### 4. Create a CloudTrail trail scoped to content writes
{: #step-4 }

Create the audit bucket and its resource policy, then create a multi-Region trail that captures management events and only write data events for the content bucket.

**Console:** CloudTrail → Trails → Create trail

1. Set **Trail name** to `TRAIL_NAME` and create or select `AUDIT_BUCKET` for log storage.
2. Enable **Log file validation**, keep the trail multi-Region, and include global service events.
3. Enable management events.
4. Add an S3 data event selector using advanced event selectors. Include object ARNs beginning with the content bucket ARN followed by `/`, and exclude read-only events.
5. If the console creates the bucket for you, inspect its policy and confirm that access is limited to the CloudTrail service principal and this trail.
![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-4.png)

**CLI:** create and secure the audit bucket.

```bash
aws s3api create-bucket \
  --bucket "${AUDIT_BUCKET}" \
  --region "${REGION}"

aws s3api put-public-access-block \
  --bucket "${AUDIT_BUCKET}" \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

aws s3api put-bucket-encryption \
  --bucket "${AUDIT_BUCKET}" \
  --server-side-encryption-configuration '{
    "Rules": [
      {
        "ApplyServerSideEncryptionByDefault": {
          "SSEAlgorithm": "AES256"
        }
      }
    ]
  }'

aws s3api put-bucket-tagging \
  --bucket "${AUDIT_BUCKET}" \
  --tagging "TagSet=[{Key=LabId,Value=${LAB_ID}}]"

export TRAIL_ARN="arn:aws:cloudtrail:${REGION}:${ACCOUNT_ID}:trail/${TRAIL_NAME}"

cat > "${WORK_DIR}/cloudtrail-bucket-policy.json" <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowCloudTrailAclCheck",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:GetBucketAcl",
      "Resource": "arn:aws:s3:::${AUDIT_BUCKET}",
      "Condition": {
        "StringEquals": {
          "aws:SourceArn": "${TRAIL_ARN}"
        }
      }
    },
    {
      "Sid": "AllowCloudTrailLogDelivery",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudtrail.amazonaws.com"
      },
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::${AUDIT_BUCKET}/AWSLogs/${ACCOUNT_ID}/*",
      "Condition": {
        "StringEquals": {
          "s3:x-amz-acl": "bucket-owner-full-control",
          "aws:SourceArn": "${TRAIL_ARN}"
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "${AUDIT_BUCKET}" \
  --policy "file://${WORK_DIR}/cloudtrail-bucket-policy.json"
```

**CLI:** create the trail, replace its event selectors, and start logging.

```bash
aws cloudtrail create-trail \
  --name "${TRAIL_NAME}" \
  --s3-bucket-name "${AUDIT_BUCKET}" \
  --is-multi-region-trail \
  --include-global-service-events \
  --enable-log-file-validation \
  --region "${REGION}"

aws cloudtrail add-tags \
  --resource-id "${TRAIL_ARN}" \
  --tags-list "Key=LabId,Value=${LAB_ID}" \
  --region "${REGION}"

cat > "${WORK_DIR}/event-selectors.json" <<EOF
[
  {
    "Name": "Management events",
    "FieldSelectors": [
      {
        "Field": "eventCategory",
        "Equals": [
          "Management"
        ]
      }
    ]
  },
  {
    "Name": "Content bucket object writes",
    "FieldSelectors": [
      {
        "Field": "eventCategory",
        "Equals": [
          "Data"
        ]
      },
      {
        "Field": "resources.type",
        "Equals": [
          "AWS::S3::Object"
        ]
      },
      {
        "Field": "resources.ARN",
        "StartsWith": [
          "arn:aws:s3:::${CONTENT_BUCKET}/"
        ]
      },
      {
        "Field": "readOnly",
        "Equals": [
          "false"
        ]
      }
    ]
  }
]
EOF

aws cloudtrail put-event-selectors \
  --trail-name "${TRAIL_NAME}" \
  --advanced-event-selectors "file://${WORK_DIR}/event-selectors.json" \
  --region "${REGION}"

aws cloudtrail start-logging \
  --name "${TRAIL_NAME}" \
  --region "${REGION}"

aws cloudtrail get-trail \
  --name "${TRAIL_NAME}" \
  --query 'Trail.{
    MultiRegion:IsMultiRegionTrail,
    GlobalServiceEvents:IncludeGlobalServiceEvents,
    LogFileValidation:LogFileValidationEnabled
  }' \
  --region "${REGION}"

aws cloudtrail get-trail-status \
  --name "${TRAIL_NAME}" \
  --query 'IsLogging' \
  --output text \
  --region "${REGION}"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>json</span><em>json</em></div><div class="lab-term__body"><span class="ln">{</span><span class="ln">&#32;&#32;&#32;&#32;&quot;MultiRegion&quot;:&#32;true,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;GlobalServiceEvents&quot;:&#32;true,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;LogFileValidation&quot;:&#32;true</span><span class="ln">}</span></div></div>
</div></details>

The final command returns `True`.

**Why:** Data events can dominate CloudTrail cost in a busy bucket, so the selector includes only writes to objects under this content bucket. `SourceArn` conditions prevent another trail from using the audit bucket policy as a confused-deputy path, and log file validation helps detect later modification of delivered trail files.

### 5. Create the OAC-protected CloudFront distribution
{: #step-5 }

Create an origin access control, configure standard logging, and restrict the content bucket policy to the new distribution.

**Console:** CloudFront → Distributions → Create distribution

1. Select the content bucket as the origin and create an OAC with **Sign requests** enabled.
2. Set **Default root object** to `index.html` and redirect HTTP to HTTPS.
3. Enable standard logging to `LOG_BUCKET` with the prefix `cloudfront/`; leave cookie logging disabled.
4. Create the distribution, then update the S3 bucket policy so that only this distribution's ARN can call `s3:GetObject`.
5. Wait until **Last modified** no longer indicates deployment and the status is **Deployed**.

**CLI:** create the OAC.

```bash
aws cloudfront create-origin-access-control \
  --origin-access-control-config \
    "Name=${OAC_NAME},Description=Signed access to the lab content bucket,SigningProtocol=sigv4,SigningBehavior=always,OriginAccessControlOriginType=s3" \
  > "${WORK_DIR}/oac.json"

export OAC_ID="$(
  python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["OriginAccessControl"]["Id"])' \
    "${WORK_DIR}/oac.json"
)"

printf 'OAC_ID=%s\n' "${OAC_ID}"
```

Expected output: `OAC_ID=E2QWRUHAPOMQZL`

**CLI:** create the distribution and apply the origin bucket policy.

```bash
cat > "${WORK_DIR}/distribution-config.json" <<EOF
{
  "CallerReference": "${LAB_ID}",
  "Comment": "Private training content with usage and audit logging",
  "DefaultRootObject": "index.html",
  "Enabled": true,
  "HttpVersion": "http2and3",
  "IsIPV6Enabled": true,
  "PriceClass": "PriceClass_100",
  "Origins": {
    "Quantity": 1,
    "Items": [
      {
        "Id": "content-origin",
        "DomainName": "${CONTENT_BUCKET}.s3.${REGION}.amazonaws.com",
        "S3OriginConfig": {
          "OriginAccessIdentity": ""
        },
        "OriginAccessControlId": "${OAC_ID}"
      }
    ]
  },
  "DefaultCacheBehavior": {
    "TargetOriginId": "content-origin",
    "ViewerProtocolPolicy": "redirect-to-https",
    "AllowedMethods": {
      "Quantity": 2,
      "Items": [
        "GET",
        "HEAD"
      ],
      "CachedMethods": {
        "Quantity": 2,
        "Items": [
          "GET",
          "HEAD"
        ]
      }
    },
    "CachePolicyId": "658327ea-f89d-4fab-a63d-7e88639e58f6",
    "Compress": true
  },
  "Logging": {
    "Enabled": true,
    "IncludeCookies": false,
    "Bucket": "${LOG_BUCKET}.s3.amazonaws.com",
    "Prefix": "cloudfront/"
  },
  "ViewerCertificate": {
    "CloudFrontDefaultCertificate": true,
    "MinimumProtocolVersion": "TLSv1.2_2021"
  }
}
EOF

aws cloudfront create-distribution \
  --distribution-config "file://${WORK_DIR}/distribution-config.json" \
  > "${WORK_DIR}/distribution.json"

export DISTRIBUTION_ID="$(
  python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["Distribution"]["Id"])' \
    "${WORK_DIR}/distribution.json"
)"

export DISTRIBUTION_DOMAIN="$(
  python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["Distribution"]["DomainName"])' \
    "${WORK_DIR}/distribution.json"
)"

export DISTRIBUTION_ARN="arn:aws:cloudfront::${ACCOUNT_ID}:distribution/${DISTRIBUTION_ID}"
export SITE_URL="https://${DISTRIBUTION_DOMAIN}"

aws cloudfront tag-resource \
  --resource "${DISTRIBUTION_ARN}" \
  --tags "{\"Items\":[{\"Key\":\"LabId\",\"Value\":\"${LAB_ID}\"}]}"

cat > "${WORK_DIR}/content-bucket-policy.json" <<EOF
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowOnlyThisCloudFrontDistribution",
      "Effect": "Allow",
      "Principal": {
        "Service": "cloudfront.amazonaws.com"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::${CONTENT_BUCKET}/*",
      "Condition": {
        "StringEquals": {
          "AWS:SourceArn": "${DISTRIBUTION_ARN}"
        }
      }
    }
  ]
}
EOF

aws s3api put-bucket-policy \
  --bucket "${CONTENT_BUCKET}" \
  --policy "file://${WORK_DIR}/content-bucket-policy.json"

aws cloudfront wait distribution-deployed --id "${DISTRIBUTION_ID}"

aws cloudfront get-distribution \
  --id "${DISTRIBUTION_ID}" \
  --query '[
    Distribution.Id,
    Distribution.Status,
    Distribution.DomainName,
    Distribution.DistributionConfig.Logging.Enabled
  ]' \
  --output json
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>6 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>json</span><em>json</em></div><div class="lab-term__body"><span class="ln">[</span><span class="ln">&#32;&#32;&#32;&#32;&quot;E1LABEXAMPLE&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;Deployed&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;d111111abcdef8.cloudfront.net&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;true</span><span class="ln">]</span></div></div>
</div></details>

**Why:** OAC signs origin requests, while the `AWS:SourceArn` condition prevents a different CloudFront distribution from reusing the bucket policy. Standard logs are sent to a separate bucket so viewer records do not share the content bucket's write permissions or lifecycle.

### 6. Generate viewer traffic and inspect usage evidence
{: #step-6 }

Request both pages through CloudFront, then locate the native reports. Standard log delivery and console report aggregation can lag the requests.

**Console:** CloudFront → Reports & analytics.

Inspect **Popular objects**, **Top referrers**, **Usage**, and **Viewers**. Do not wait for these reports to show the lab's six requests before continuing; their data can be delayed. You can also open S3 → Buckets → `LOG_BUCKET` to check for objects under `cloudfront/`.

![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-6.png)

**CLI:** generate six viewer requests.

```bash
for path in / /guides/start.html / /guides/start.html / /guides/start.html; do
  curl -sS \
    -o /dev/null \
    -w '%{http_code} %{size_download} %{url_effective}\n' \
    "${SITE_URL}${path}"
done
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>6 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">200&#32;284&#32;https://d111111abcdef8.cloudfront.net/</span><span class="ln">200&#32;168&#32;https://d111111abcdef8.cloudfront.net/guides/start.html</span><span class="ln">200&#32;284&#32;https://d111111abcdef8.cloudfront.net/</span><span class="ln">200&#32;168&#32;https://d111111abcdef8.cloudfront.net/guides/start.html</span><span class="ln">200&#32;284&#32;https://d111111abcdef8.cloudfront.net/</span><span class="ln">200&#32;168&#32;https://d111111abcdef8.cloudfront.net/guides/start.html</span></div></div>
</div></details>

The exact response sizes can differ if you edit the HTML. Check for a standard log object; `None` means that delivery has not occurred yet.

```bash
aws s3api list-objects-v2 \
  --bucket "${LOG_BUCKET}" \
  --prefix "cloudfront/" \
  --query 'sort_by(Contents, &LastModified)[-1].Key' \
  --output text
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output after delivery</span><small>1 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">cloudfront/E1LABEXAMPLE.2025-03-10-12.abcdef123456.gz</span></div></div>
</div></details>

**Why:** The HTTP responses prove delivery, while the log object provides request-level evidence. CloudFront reports are the lower-effort tool for longer-term usage analysis, but their aggregation delay makes them unsuitable as the sole immediate verification mechanism.

### 7. Modify a page and find the object-write audit record
{: #step-7 }

Simulate an editor replacing the catalog page, then search the delivered CloudTrail files for the matching S3 data event.

**Console:** S3 → Buckets → `CONTENT_BUCKET` → Upload.

Upload a revised local `index.html` using the same key. Later, open `AUDIT_BUCKET` and browse the `AWSLogs` prefix to inspect the CloudTrail folder structure. Do not rely on Event history alone to find this S3 data event.

![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-7.png)

**CLI:** record the caller and upload a new revision.

```bash
export EDITOR_ARN="$(
  aws sts get-caller-identity --query Arn --output text
)"

export CHANGE_STARTED_AT="$(
  date -u +'%Y-%m-%dT%H:%M:%SZ'
)"

cat > "${WORK_DIR}/index.html" <<'EOF'
<!doctype html>
<html lang="en">
  <head><title>Course catalog</title></head>
  <body>
    <h1>Technical courses</h1>
    <p>Unreviewed catalog revision for the audit exercise.</p>
  </body>
</html>
EOF

aws s3api put-object \
  --bucket "${CONTENT_BUCKET}" \
  --key "index.html" \
  --body "${WORK_DIR}/index.html" \
  --content-type "text/html" \
  --query '{
    VersionId:VersionId,
    ETag:ETag
  }' \
  --output json
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>4 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>json</span><em>json</em></div><div class="lab-term__body"><span class="ln">{</span><span class="ln">&#32;&#32;&#32;&#32;&quot;VersionId&quot;:&#32;&quot;3sL4k9mN2pQ7rT8vX1yZ5aB6cD0eF&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;ETag&quot;:&#32;&quot;\&quot;9f86d081884c7d659a2feaa0c55ad015\&quot;&quot;</span><span class="ln">}</span></div></div>
</div></details>

**CLI:** after several minutes, download the small set of lab trail files. If no matching record is found, wait and run the download and search again.

```bash
rm -rf "${WORK_DIR}/trail"
mkdir -p "${WORK_DIR}/trail"

aws s3 cp \
  "s3://${AUDIT_BUCKET}/AWSLogs/${ACCOUNT_ID}/CloudTrail/${REGION}/" \
  "${WORK_DIR}/trail/" \
  --recursive

python3 - "${WORK_DIR}/trail" "${CONTENT_BUCKET}" "index.html" <<'PY'
import gzip
import json
import pathlib
import sys

root = pathlib.Path(sys.argv[1])
bucket = sys.argv[2]
key = sys.argv[3]
matches = []

for path in sorted(root.rglob("*.json.gz")):
    with gzip.open(path, "rt", encoding="utf-8") as stream:
        payload = json.load(stream)

    for record in payload.get("Records", []):
        parameters = record.get("requestParameters") or {}

        if (
            record.get("eventSource") == "s3.amazonaws.com"
            and record.get("eventName") == "PutObject"
            and parameters.get("bucketName") == bucket
            and parameters.get("key") == key
        ):
            identity = record.get("userIdentity") or {}
            matches.append({
                "eventTime": record.get("eventTime"),
                "eventName": record.get("eventName"),
                "eventCategory": record.get("eventCategory"),
                "callerArn": identity.get("arn"),
                "sourceIPAddress": record.get("sourceIPAddress"),
                "bucketName": parameters.get("bucketName"),
                "key": parameters.get("key"),
                "logFile": str(path)
            })

print(json.dumps(matches, indent=2))
PY
```

Expected output:

![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-7.png)

For an assumed role, `callerArn` will instead resemble an STS assumed-role ARN and include the role session name.

**Why:** This record connects the API operation, object key, timestamp, source IP address, and AWS identity. Versioning can restore the prior page, but it cannot supply that attribution.

## Verification

| Test | Scenario | Expected result |
|---|---|---|
| CloudFront content delivery | A viewer requests both pages through the distribution | <span class="lab-pill is-ok">✓ Succeeded</span> |
| Standard request logging | Viewer requests produce detailed records in the log bucket | <span class="lab-pill is-ok">✓ Succeeded</span> |
| Trail health and event scope | The trail is active, multi-Region, validated, and scoped to content writes | <span class="lab-pill is-ok">✓ Succeeded</span> |
| Object-write attribution | The revised `index.html` has a matching `PutObject` record with a caller identity | <span class="lab-pill is-ok">✓ Succeeded</span> |
| Direct origin read | An anonymous client bypasses CloudFront and requests the S3 object | <span class="lab-pill is-deny">✕ Denied</span> |
| Unauthenticated origin write | An anonymous client attempts to create an object in the content bucket | <span class="lab-pill is-deny">✕ Denied</span> |

### Test 1: CloudFront content delivery

This proves that the distribution serves both objects through its own HTTPS domain.

**Console:** CloudFront → Distributions → `DISTRIBUTION_ID`. Confirm that the status is **Deployed**, then open the distribution domain name in a browser.

**CLI:**

```bash
curl -sS \
  -o /dev/null \
  -w 'catalog=%{http_code}\n' \
  "${SITE_URL}/"

curl -sS \
  -o /dev/null \
  -w 'guide=%{http_code}\n' \
  "${SITE_URL}/guides/start.html"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">catalog=200</span><span class="ln">guide=200</span></div></div>
</div></details>

**Pass if:** both requests return HTTP `200` and use the CloudFront domain, not an S3 URL.

### Test 2: Standard request logging

This proves that individual viewer requests were recorded independently of the aggregate console reports.

**Console:** S3 → Buckets → `LOG_BUCKET` → `cloudfront/`. Look for gzip-compressed objects whose names contain the distribution ID.

**CLI:** retrieve the newest log file and print selected tab-delimited fields.

```bash
export LOG_KEY="$(
  aws s3api list-objects-v2 \
    --bucket "${LOG_BUCKET}" \
    --prefix "cloudfront/" \
    --query 'sort_by(Contents, &LastModified)[-1].Key' \
    --output text
)"

printf 'LOG_KEY=%s\n' "${LOG_KEY}"

aws s3api get-object \
  --bucket "${LOG_BUCKET}" \
  --key "${LOG_KEY}" \
  "${WORK_DIR}/cloudfront.log.gz"

gzip -dc "${WORK_DIR}/cloudfront.log.gz" |
  awk -F '\t' '$0 !~ /^#/ {print $1, $2, $4, $8, $9}' |
  tail -n 6
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>7 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">LOG_KEY=cloudfront/E1LABEXAMPLE.2025-03-10-12.abcdef123456.gz</span><span class="ln">2025-03-10&#32;12:04:01&#32;284&#32;/&#32;200</span><span class="ln">2025-03-10&#32;12:04:02&#32;168&#32;/guides/start.html&#32;200</span><span class="ln">2025-03-10&#32;12:04:03&#32;284&#32;/&#32;200</span><span class="ln">2025-03-10&#32;12:04:04&#32;168&#32;/guides/start.html&#32;200</span><span class="ln">2025-03-10&#32;12:04:05&#32;284&#32;/&#32;200</span><span class="ln">2025-03-10&#32;12:04:06&#32;168&#32;/guides/start.html&#32;200</span></div></div>
</div></details>

The selected fields are date, time, response bytes, URI stem, and HTTP status.

**Pass if:** `LOG_KEY` is not `None` and at least one decompressed record contains `/` or `/guides/start.html` with status `200`. If the key is `None`, wait and retry rather than creating additional logging infrastructure.

### Test 3: Trail health and event scope

This proves that the trail is running and that its advanced selectors include the intended data-event category without enabling object reads.

**Console:** CloudTrail → Trails → `TRAIL_NAME`. Inspect **General details**, **Management events**, and **Data events**.

**CLI:**

```bash
aws cloudtrail get-trail \
  --name "${TRAIL_NAME}" \
  --query 'Trail.[
    IsMultiRegionTrail,
    IncludeGlobalServiceEvents,
    LogFileValidationEnabled
  ]' \
  --output json \
  --region "${REGION}"

aws cloudtrail get-trail-status \
  --name "${TRAIL_NAME}" \
  --query 'IsLogging' \
  --output text \
  --region "${REGION}"

aws cloudtrail get-event-selectors \
  --trail-name "${TRAIL_NAME}" \
  --query 'AdvancedEventSelectors[].Name' \
  --output json \
  --region "${REGION}"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>10 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">[</span><span class="ln">&#32;&#32;&#32;&#32;true,</span><span class="ln">&#32;&#32;&#32;&#32;true,</span><span class="ln">&#32;&#32;&#32;&#32;true</span><span class="ln">]</span><span class="ln">True</span><span class="ln">[</span><span class="ln">&#32;&#32;&#32;&#32;&quot;Management&#32;events&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;Content&#32;bucket&#32;object&#32;writes&quot;</span><span class="ln">]</span></div></div>
</div></details>

**Pass if:** all three trail configuration values are `true`, `IsLogging` is `True`, and the selector list contains `Management events` and `Content bucket object writes`. Inspect the full selector JSON as well if you changed the provided bucket ARN or read/write scope.

### Test 4: Object-write attribution

This proves that the page revision produced an S3 data event containing the object key and the AWS identity that performed the write.

**Console:** S3 → Buckets → `AUDIT_BUCKET` → `AWSLogs`. Browse the CloudTrail files under the account ID, Region, and current date. The console does not provide the field-level search below, so use the CLI for attribution.

**CLI:** download the currently delivered trail files and extract only the matching `PutObject` records.

```bash
rm -rf "${WORK_DIR}/verify-trail"
mkdir -p "${WORK_DIR}/verify-trail"

aws s3 cp \
  "s3://${AUDIT_BUCKET}/AWSLogs/${ACCOUNT_ID}/CloudTrail/${REGION}/" \
  "${WORK_DIR}/verify-trail/" \
  --recursive

python3 - "${WORK_DIR}/verify-trail" "${CONTENT_BUCKET}" "index.html" <<'PY'
import gzip
import json
import pathlib
import sys

root = pathlib.Path(sys.argv[1])
bucket = sys.argv[2]
key = sys.argv[3]
matches = []

for path in sorted(root.rglob("*.json.gz")):
    with gzip.open(path, "rt", encoding="utf-8") as stream:
        payload = json.load(stream)

    for record in payload.get("Records", []):
        parameters = record.get("requestParameters") or {}

        if (
            record.get("eventSource") == "s3.amazonaws.com"
            and record.get("eventName") == "PutObject"
            and parameters.get("bucketName") == bucket
            and parameters.get("key") == key
        ):
            identity = record.get("userIdentity") or {}
            matches.append({
                "eventTime": record.get("eventTime"),
                "eventName": record.get("eventName"),
                "eventCategory": record.get("eventCategory"),
                "callerArn": identity.get("arn"),
                "sourceIPAddress": record.get("sourceIPAddress"),
                "bucketName": parameters.get("bucketName"),
                "key": parameters.get("key")
            })

print(json.dumps(matches, indent=2))
PY
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>11 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>json</span><em>json</em></div><div class="lab-term__body"><span class="ln">[</span><span class="ln">&#32;&#32;{</span><span class="ln">&#32;&#32;&#32;&#32;&quot;eventTime&quot;:&#32;&quot;2026-11-28T12:18:42Z&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;eventName&quot;:&#32;&quot;PutObject&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;eventCategory&quot;:&#32;&quot;Data&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;callerArn&quot;:&#32;&quot;arn:aws:iam::111122223333:user/lab-operator&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;sourceIPAddress&quot;:&#32;&quot;203.0.X.X&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;bucketName&quot;:&#32;&quot;cf-audit-lab-1741564800-content-111122223333&quot;,</span><span class="ln">&#32;&#32;&#32;&#32;&quot;key&quot;:&#32;&quot;index.html&quot;</span><span class="ln">&#32;&#32;}</span><span class="ln">]</span></div></div>
</div></details>

**Pass if:** at least one record has `eventCategory` set to `Data`, `eventName` set to `PutObject`, the expected bucket and key, and a non-null `callerArn`. If the result is `[]`, confirm that trail logging is enabled, wait for delivery, and rerun the commands.

### Test 5: Direct origin read

This proves that an anonymous viewer cannot bypass CloudFront and read the object directly from S3.

**Console:** S3 → Buckets → `CONTENT_BUCKET` → **Permissions**. Confirm that **Block all public access** is **On** and that the bucket policy grants `s3:GetObject` only to the CloudFront service principal for this distribution.

**CLI:** request the object without AWS credentials or a CloudFront signature.

```bash
curl -sS \
  -o "${WORK_DIR}/direct-origin-response.xml" \
  -w 'HTTP status: %{http_code}\n' \
  "https://${CONTENT_BUCKET}.s3.${REGION}.amazonaws.com/index.html"

grep -o '<Code>[^<]*</Code>' \
  "${WORK_DIR}/direct-origin-response.xml"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>2 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">HTTP&#32;status:&#32;403</span><span class="ln"><span class="bad">&lt;Code&gt;AccessDenied&lt;/Code&gt;</span></span></div></div>
</div></details>

![](/assets/img/posts/observe-cloudfront-usage-and-audit-s3-content-changes-with-cloudtrail/s3-test-5.png)

**Pass if:** the direct S3 request returns HTTP `403` with `AccessDenied`, while the same object remains available through CloudFront.

### Test 6: Unauthenticated origin write

**Warning:** This negative security test attempts an anonymous `PUT` request. It must not create an object. If it unexpectedly succeeds, remove the uploaded object and its versions, restore the bucket's public-access settings, and investigate the bucket policy before using the bucket again.

This proves that public access controls and the bucket policy do not permit an anonymous caller to modify site content.

**Console:** S3 → Buckets → `CONTENT_BUCKET` → **Objects**. Confirm that no object named `anonymous-probe.txt` appears after the request.

**CLI:** attempt the write without credentials, then perform a read-only object listing.

```bash
curl -sS \
  --request PUT \
  --data 'This request must not be stored.' \
  -o "${WORK_DIR}/anonymous-write-response.xml" \
  -w 'HTTP status: %{http_code}\n' \
  "https://${CONTENT_BUCKET}.s3.${REGION}.amazonaws.com/anonymous-probe.txt"

grep -o '<Code>[^<]*</Code>' \
  "${WORK_DIR}/anonymous-write-response.xml"

aws s3api list-objects-v2 \
  --bucket "${CONTENT_BUCKET}" \
  --prefix "anonymous-probe.txt" \
  --query 'KeyCount' \
  --output text
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>3 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">HTTP&#32;status:&#32;403</span><span class="ln"><span class="bad">&lt;Code&gt;AccessDenied&lt;/Code&gt;</span></span><span class="ln">0</span></div></div>
</div></details>

**Pass if:** the write returns HTTP `403` with `AccessDenied` and `KeyCount` remains `0`. No recovery is required when both conditions hold.

## Troubleshooting

| Symptom | Most likely cause | How to confirm | Solution |
|---|---|---|---|
| Bucket creation fails with `An error occurred (BucketAlreadyExists) when calling the CreateBucket operation: The requested bucket name is not available.` | The globally unique bucket name is already owned by another account | `aws s3api get-bucket-location --bucket "$CONTENT_BUCKET"` | Before creating resources, choose a new `LAB_ID` and regenerate all dependent bucket names; do not reuse only part of the old configuration |
| CloudFront returns HTTP `403` for pages that exist in S3 | The distribution is not attached to the OAC, or the bucket policy has the wrong distribution ARN | `aws cloudfront get-distribution-config --id "$DISTRIBUTION_ID" --query 'DistributionConfig.Origins'` | Attach the intended OAC and compare the policy's `AWS:SourceArn` with `DISTRIBUTION_ARN` |
| `LOG_KEY=None` after viewer requests | Standard log delivery is still pending, or the destination ACL does not allow the S3 log-delivery group | `aws s3api get-bucket-acl --bucket "$LOG_BUCKET"` | Wait and retry; if delivery still fails, restore `BucketOwnerPreferred` and the log-delivery `WRITE` and `READ_ACP` grants |
| No `PutObject` data event appears in the downloaded trail files | Logging is stopped, the selector has the wrong bucket ARN, or delivery has not caught up | `aws cloudtrail get-event-selectors --trail-name "$TRAIL_NAME"` | Start logging and correct the advanced selector to include S3 object ARNs below the content bucket with `readOnly=false` |
| CloudTrail reports a delivery error such as `AccessDenied` | The audit bucket policy does not allow this trail to check the ACL or write log files | `aws cloudtrail get-trail-status --name "$TRAIL_NAME" --query 'LatestDeliveryError' --output text` | Restore both CloudTrail statements and verify that their `aws:SourceArn` values equal `TRAIL_ARN` |
| Trail creation or policy validation fails with `An error occurred (TrailNotFoundException) when calling the GetTrailStatus operation` | The command is using a different trail name or Region from the one used during creation | `aws cloudtrail list-trails --region "$REGION"` | Use the exact `TRAIL_NAME` and `REGION`; do not create a second trail just to bypass the naming error |
| The HTML returned by CloudFront still shows the old revision | CloudFront served a cached response even though S3 stored the new version | `curl -sSI "$SITE_URL/"` | Inspect `x-cache` and `age`; use versioned object URLs for immediate releases or create an invalidation when the publishing design requires it |
| Distribution update or deletion reports `The If-Match version is missing or not valid for the distribution.` | The ETag changed after an update or deployment | `aws cloudfront get-distribution-config --id "$DISTRIBUTION_ID" --query 'ETag' --output text` | Retrieve a fresh ETag immediately before `update-distribution` or `delete-distribution` |

## Production considerations

### Security

- Use separate deployment, content-editor, and audit-reader roles. Editors need object-write permissions on approved prefixes, not permission to change the trail, log bucket policy, or CloudFront distribution.
- Keep the audit bucket in a separate security or logging account where possible. Restrict `cloudtrail:StopLogging`, `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors`, and consider an organization service control policy to protect those actions.
- CloudTrail log file validation helps detect file modification, but it is not a retention lock. For regulated retention, create an appropriately configured S3 Object Lock bucket and test retention, encryption, and restore procedures before relying on it.
- SSE-S3 is sufficient for this lab. If production requires a customer-managed KMS key, update both the key policy and the relevant CloudTrail or log-delivery permissions; adding KMS without the correct key policy can break delivery.
- Treat object keys, source IP addresses, referrers, and user agents as potentially sensitive telemetry. Restrict log reading, define retention, and avoid placing confidential information in object names or URLs.
- Keep OAC and the distribution-specific bucket condition. A bucket policy that allows every CloudFront distribution is broader than the access required by this design.

### Reliability

- CloudFront is global, and S3 Standard provides multi-AZ storage durability without requiring an application fleet. The operational risks here are delayed or denied log delivery, overly broad event selectors, and accidental deletion of evidence.
- Versioning supports recovery from an unwanted write, but it is not an independent backup. Replicate important content and audit records to a separate failure and security boundary when the recovery objective requires it.
- Event history covers 90 days of supported management events; it does not replace the explicitly configured S3 data-event trail used here. Validate the required retention against compliance requirements.
- Standard logs and CloudTrail files are delivered asynchronously. A 15-minute investigation target should include delivery margin and a tested alternative data source rather than assuming every request appears immediately.
- Review CloudFront distribution, CloudTrail trail, S3, and notification quotas before scaling this pattern across many properties. Quotas and supported integrations can change, so check the current service documentation.

### Observability

- In `us-east-1`, create a CloudWatch alarm on `AWS/CloudFront` `5xxErrorRate` for the distribution. A reasonable initial exercise threshold is greater than `5%` for three consecutive five-minute periods, then tune it using real traffic volume and error budget.
- Alarm on elevated `OriginLatency`, using an initial p90 threshold such as `2,000 ms` for three five-minute periods only if that matches the application's baseline. A static cached site and a dynamic origin need different thresholds.
- Route CloudTrail configuration changes—including `StopLogging`, `DeleteTrail`, `UpdateTrail`, and `PutEventSelectors`—to an operations notification path. A content-audit control that can silently be disabled is not a dependable control.
- Periodically verify `IsLogging`, `LatestDeliveryError`, and the presence of recent objects in both log destinations. Presence checks should tolerate normal asynchronous delivery and avoid treating a momentary delay as an incident.
- Use CloudWatch metrics for operational alarms, CloudFront reports for trend analysis, and standard logs or Athena for request-level investigations. None of those substitutes for CloudTrail caller attribution.

### Cost at real scale

- CloudFront request and data-transfer charges grow with traffic, while standard log storage grows approximately with the number and size of request records. Apply lifecycle expiration or transition policies that match investigation and compliance needs.
- S3 data events can become the dominant CloudTrail charge when enabled for high-volume object reads. Keep selectors limited to required buckets or prefixes and choose read-only, write-only, or both deliberately.
- The first copy of ongoing management events delivered by a trail can avoid an additional CloudTrail delivery charge, but S3 storage and additional event copies still matter. Confirm current pricing rather than extrapolating from this small lab.
- Athena cost depends largely on bytes scanned. Compress and organize derived analytics data, restrict queries to useful time ranges, and avoid repeatedly scanning every raw log for a small reporting question.
- Real-time logs, additional CloudWatch capabilities, KMS, cross-Region replication, and long retention introduce separate cost components. Use the AWS Pricing Calculator with production request volume and retention values.

### Automation

The following Terraform fragment represents the trail's core event-selection logic. It assumes that the audit bucket, its delivery policy, and the variables are defined elsewhere; it is not a complete deployment.

```hcl
resource "aws_cloudtrail" "content_audit" {
  name                          = var.trail_name
  s3_bucket_name                = aws_s3_bucket.audit.id
  is_multi_region_trail         = true
  include_global_service_events = true
  enable_log_file_validation    = true

  advanced_event_selector {
    name = "Management events"

    field_selector {
      field  = "eventCategory"
      equals = ["Management"]
    }
  }

  advanced_event_selector {
    name = "Content bucket object writes"

    field_selector {
      field  = "eventCategory"
      equals = ["Data"]
    }

    field_selector {
      field  = "resources.type"
      equals = ["AWS::S3::Object"]
    }

    field_selector {
      field       = "resources.ARN"
      starts_with = ["${var.content_bucket_arn}/"]
    }

    field_selector {
      field  = "readOnly"
      equals = ["false"]
    }
  }

    LabId = var.lab_id
  }

  depends_on = [aws_s3_bucket_policy.audit]
}
```

In a complete deployment, manage the OAC, distribution logging configuration, bucket policies, public-access blocks, and lifecycle rules in the same reviewed codebase. Use a plan/apply pipeline with protected state and prevent speculative changes to production audit settings.

## Cleanup

Run these commands in the same shell so that all lab variables are still available. First disable and delete the distribution; CloudFront requires a disabled distribution to finish deploying before it can be deleted.

```bash
aws cloudfront get-distribution-config \
  --id "${DISTRIBUTION_ID}" \
  > "${WORK_DIR}/distribution-current.json"

export DIST_ETAG="$(
  python3 -c 'import json,sys; print(json.load(open(sys.argv[1]))["ETag"])' \
    "${WORK_DIR}/distribution-current.json"
)"

python3 - "${WORK_DIR}/distribution-current.json" \
  "${WORK_DIR}/distribution-disabled.json" <<'PY'
import json
import sys

with open(sys.argv[1], encoding="utf-8") as stream:
    payload = json.load(stream)

config = payload["DistributionConfig"]
config["Enabled"] = False

with open(sys.argv[2], "w", encoding="utf-8") as stream:
    json.dump(config, stream)
PY

aws cloudfront update-distribution \
  --id "${DISTRIBUTION_ID}" \
  --if-match "${DIST_ETAG}" \
  --distribution-config "file://${WORK_DIR}/distribution-disabled.json" \
  > "${WORK_DIR}/distribution-disabled-result.json"

aws cloudfront wait distribution-deployed \
  --id "${DISTRIBUTION_ID}"

export DIST_ETAG="$(
  aws cloudfront get-distribution-config \
    --id "${DISTRIBUTION_ID}" \
    --query 'ETag' \
    --output text
)"

aws cloudfront delete-distribution \
  --id "${DISTRIBUTION_ID}" \
  --if-match "${DIST_ETAG}"

export OAC_ETAG="$(
  aws cloudfront get-origin-access-control \
    --id "${OAC_ID}" \
    --query 'ETag' \
    --output text
)"

aws cloudfront delete-origin-access-control \
  --id "${OAC_ID}" \
  --if-match "${OAC_ETAG}"

aws cloudtrail stop-logging \
  --name "${TRAIL_NAME}" \
  --region "${REGION}"

aws cloudtrail delete-trail \
  --name "${TRAIL_NAME}" \
  --region "${REGION}"

printf 'Deleted distribution: %s\nDeleted OAC: %s\nDeleted trail: %s\n' \
  "${DISTRIBUTION_ID}" "${OAC_ID}" "${TRAIL_NAME}"
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>3 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">Deleted&#32;distribution:&#32;E1LABEXAMPLE</span><span class="ln">Deleted&#32;OAC:&#32;E2QWRUHAPOMQZL</span><span class="ln">Deleted&#32;trail:&#32;cf-audit-lab-1741564800-trail</span></div></div>
</div></details>

Now remove the three buckets. The `--force` option removes their objects, including object versions and delete markers, before removing each bucket. These commands are intentionally limited to the exact variables created by this lab.

```bash
aws s3 rb "s3://${CONTENT_BUCKET}" --force
aws s3 rb "s3://${LOG_BUCKET}" --force
aws s3 rb "s3://${AUDIT_BUCKET}" --force
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output ends with</span><small>3 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">remove_bucket:&#32;cf-audit-lab-1741564800-content-111122223333</span><span class="ln">remove_bucket:&#32;cf-audit-lab-1741564800-access-logs-111122223333</span><span class="ln">remove_bucket:&#32;cf-audit-lab-1741564800-cloudtrail-111122223333</span></div></div>
</div></details>

Confirm that no AWS resources from this lab remain. `None` for a CloudFront list query means that no matching item was returned.

```bash
printf 'Distributions: '
aws cloudfront list-distributions \
  --query "DistributionList.Items[?Id=='${DISTRIBUTION_ID}'].Id" \
  --output text

printf 'Origin access controls: '
aws cloudfront list-origin-access-controls \
  --query "OriginAccessControlList.Items[?Id=='${OAC_ID}'].Id" \
  --output text

printf 'Trails: '
aws cloudtrail list-trails \
  --region "${REGION}" \
  --query "Trails[?Name=='${TRAIL_NAME}'].TrailARN" \
  --output json

printf 'Buckets: '
aws s3api list-buckets \
  --query "Buckets[?contains(Name, '${LAB_ID}')].Name" \
  --output json

printf 'Tagged resources: '
aws resourcegroupstaggingapi get-resources \
  --region "${REGION}" \
  --tag-filters "Key=LabId,Values=${LAB_ID}" \
  --query 'ResourceTagMappingList[].ResourceARN' \
  --output json
```

<details class="lab-fold"><summary><span class="lab-fold__title">Expected output</span><small>5 lines</small></summary><div class="lab-fold__body">
<div class="lab-term"><div class="lab-term__bar"><i></i><i></i><i></i><span>output</span><em>text</em></div><div class="lab-term__body"><span class="ln">Distributions:&#32;None</span><span class="ln">Origin&#32;access&#32;controls:&#32;None</span><span class="ln">Trails:&#32;[]</span><span class="ln">Buckets:&#32;[]</span><span class="ln">Tagged&#32;resources:&#32;[]</span></div></div>
</div></details>

Remove the local working files after you have finished reviewing the evidence.

```bash
rm -rf "${WORK_DIR}"
```

## Summary

- CloudFront console reports provide low-operational-overhead usage and content trends, while standard logs preserve individual viewer-request details.
- CloudTrail management events and S3 data events serve different purposes, so object-write attribution requires an explicit S3 data-event selector.
- Scoping CloudTrail to one bucket and write-only events provides useful audit evidence without collecting every high-volume object read.
- OAC plus a distribution-specific bucket policy keeps the origin private, and S3 versioning supports recovery without replacing audit logging.
- Asynchronous log delivery must be included in investigation procedures and verification timing.

For further practice:

1. Add a lifecycle configuration that expires raw viewer logs after a chosen retention period while preserving audit records under a separate policy.
2. Create an Athena table for the CloudFront standard logs and compare the most-requested URI stems with the bytes transferred for each object.
3. Configure an operations alert for CloudTrail configuration changes, then test it without disabling the production audit trail.

## References

- [CloudFront reports, metrics, and logs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/reports-and-monitoring.html)
- [Logging and monitoring in Amazon CloudFront](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/logging-and-monitoring.html)
- [CloudFront standard logs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/standard-logging.html)
- [Restrict access to an Amazon S3 origin with OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)
- [Monitor CloudFront metrics with Amazon CloudWatch](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/monitoring-using-cloudwatch.html)
- [Logging CloudFront API calls with CloudTrail](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/logging_using_cloudtrail.html)
- [Logging data events with CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [CloudTrail log event record contents](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-event-reference-record-contents.html)
- [Working with CloudTrail log files](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-working-with-log-files.html)
- [AWS CLI `put-event-selectors` reference](https://docs.aws.amazon.com/cli/latest/reference/cloudtrail/put-event-selectors.html)
- [Using versioning in S3 buckets](https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html)
- [CloudFront pricing](https://aws.amazon.com/cloudfront/pricing/) — check current pricing
- [CloudTrail pricing](https://aws.amazon.com/cloudtrail/pricing/) — check current pricing
- [Amazon S3 pricing](https://aws.amazon.com/s3/pricing/) — check current pricing

**Suggested tags:** cloudfront, cloudtrail, s3, logging, monitoring, auditing

<!-- lab-next:start -->
<section class="lab-next" aria-label="Next lab"><div class="lab-next__kicker">Next lab</div><div class="lab-next__grid"><a class="lab-next__card" href="/posts/optimize-cool-document-storage-with-amazon-s3-lifecycle/"><span class="lab-next__img" style="background-image:url('/assets/img/posts/optimize-cool-document-storage-with-amazon-s3-lifecycle/cover.png')" aria-hidden="true"></span><span class="lab-next__body"><span class="lab-next__title">Optimize Cool Document Storage with Amazon S3 Lifecycle</span><span class="lab-next__meta">Intermediate · 40–55 minutes</span><span class="lab-next__go">Start the lab →</span></span></a><a class="lab-next__card" href="/posts/lab-detecting-security-groups-with-ssh-open-to-the-internet-using-aws-config-eve/"><span class="lab-next__img" style="background-image:url('/assets/img/posts/lab-detecting-security-groups-with-ssh-open-to-the-internet-using-aws-config-eve/cover.png')" aria-hidden="true"></span><span class="lab-next__body"><span class="lab-next__title">Detecting Security Groups with SSH Open to the Internet Using AWS Config, EventBridge and SNS Notifications</span><span class="lab-next__meta">Intermediate · 60–75 minutes</span><span class="lab-next__go">Start the lab →</span></span></a></div></section>
<!-- lab-next:end -->
