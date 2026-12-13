# AWS CloudTrail

**AWS CloudTrail** is a governance, compliance, and operational auditing service that continuously logs and monitors **API calls** and account activity across your AWS infrastructure.

## Key Features

* **API Activity Recording**: Captures **who** made the call (IAM user, role, or root), **when**, **source IP**, **request parameters**, and **response elements**.
* **Event Types**:
  * **Management Events**: Control-plane operations (e.g., creating an EC2 instance or IAM role).
  * **Data Events**: High-volume data-plane operations (e.g., S3 object-level `GetObject`/`PutObject`, Lambda `Invoke`, DynamoDB item APIs).
  * **Insights Events**: Detects unusual API call rate or error-rate anomalies.
* **Event History**: Searchable, immutable record of the last **90 days** of management events (enabled by default at no charge).
* **Trails & S3 Storage**: Deliver log files continuously to **Amazon S3** for long-term retention, **Log File Integrity Validation** (SHA-256 hash + RSA-signed digest files), and compliance auditing. Can be scoped to a single Region, **Multi-Region** (recommended), or an entire **AWS Organization**.
* **CloudTrail Lake**: Managed, immutable data lake that stores, aggregates, and queries CloudTrail events (as well as AWS Config and third-party audit events) using **SQL** without exporting to S3/Athena (supports up to **1 MB** event sizes).
* **Integrations**: Stream events to **Amazon CloudWatch Logs** for metric filters/alarms, **Amazon EventBridge** / **AWS Lambda** for automated remediation, and **Amazon SNS** for alerts.

---

## Service Limits & Quotas

* **Trails**: Up to **5 trails per Region** per account.
* **Basic Event Selectors**: Up to **5 event selectors per trail** and **250 data resources** across all selectors.
* **Advanced Event Selectors**: Up to **500 conditions** per trail for fine-grained filtering.
* **Event Size**: Maximum **256 KB** per event for standard trails/CloudWatch Logs/EventBridge (up to **1 MB** in CloudTrail Lake).
* **Log File Size**: Delivered to S3 as **gzip-compressed JSON (`.json.gz`)** files, split at a maximum of **50 MB** compressed per file.
* **API Throttling**:
  * `LookupEvents`: **2 TPS**
  * `Get`, `List`, `Describe` APIs: **10 TPS**
  * Other mutating API calls: **1 TPS**
