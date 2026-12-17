# AWS CloudTrail

**AWS CloudTrail** is a governance, compliance, and operational auditing service that continuously logs and monitors **API calls** and account activity across your AWS infrastructure.

---

## What CloudTrail Captures

Every recorded API event includes:
* **Who** made the call (IAM user, IAM role, or root user)
* **When** the call occurred (timestamp)
* **Source IP** address
* **Request parameters** and **response elements**

---

## Event Types

| Event Type | Plane | Examples | Default State |
| --- | --- | --- | --- |
| **Management Events** | Control-plane operations | Creating an EC2 instance, creating/modifying an IAM role | Enabled by default |
| **Data Events** | High-volume data-plane operations | S3 object-level `GetObject`/`PutObject`, Lambda `Invoke`, DynamoDB item APIs | Disabled by default (additional cost) |
| **Insights Events** | Anomaly detection | Detects unusual API call-rate or error-rate spikes | Opt-in (additional cost) |

---

## Storage, Querying & Retention Options

| Option | Retention & Storage | Scope & Key Features | Max Event Size |
| --- | --- | --- | --- |
| **Event History** | Last **90 days** of management events (enabled by default, free) | Searchable, immutable console/API record | 256 KB |
| **Trails (to Amazon S3)** | Indefinite (controlled by S3 Lifecycle) | Single Region, **Multi-Region** *(recommended)*, or **AWS Organization** trail. Supports **Log File Integrity Validation** (SHA-256 hash + RSA-signed digest files). Delivered as **`.json.gz`** files (split at **50 MB** compressed). | 256 KB |
| **CloudTrail Lake** | Managed immutable data lake | Stores, aggregates, and queries CloudTrail, **AWS Config**, and third-party audit events directly using **SQL** without exporting to S3/Athena | **1 MB** |

---

## Integrations

* **Amazon CloudWatch Logs**: Stream CloudTrail events to a Log Group for real-time metric filters and alarms.
* **Amazon EventBridge / AWS Lambda**: Trigger automated remediation or security workflows on specific API calls.
* **Amazon SNS**: Send notifications when new log files are delivered to S3.

---

## Service Limits & Quotas

| Resource / API | Quota |
| --- | --- |
| **Trails** | Up to **5 trails per Region** per account |
| **Basic Event Selectors** | Up to **5 event selectors per trail** and **250 data resources** across all selectors |
| **Advanced Event Selectors** | Up to **500 conditions** per trail for fine-grained filtering |
| **Event Size** | **256 KB** (standard trails, CloudWatch Logs, EventBridge); up to **1 MB** in CloudTrail Lake |
| **S3 Log File Size** | Delivered as gzip-compressed JSON (`.json.gz`), split at max **50 MB** compressed per file |
| **API Throttling — `LookupEvents`** | **2 TPS** |
| **API Throttling — `Get`, `List`, `Describe`** | **10 TPS** |
| **API Throttling — Other mutating APIs** | **1 TPS** |
