# Amazon CloudWatch

**Amazon CloudWatch** is a unified monitoring and observability service for AWS resources and applications.

## Core Capabilities

* **Logs**: Centralized collection and storage for AWS service logs, EC2 logs, Lambda logs, and custom application logs.
* **Metrics**: Time-ordered data points representing system or application performance (e.g., CPU utilization).
* **Alarms**: Monitor metrics against thresholds and trigger notifications or automated actions.
* **Dashboards**: Customizable visualizations of metrics and logs.
* **Container Insights**: Collects and aggregates metrics and logs from ECS, EKS, and Kubernetes workloads.
* **Synthetics (Canaries)**: Runs configurable scripts to monitor web endpoints and APIs.
* **Contributor Insights**: Identifies top contributors impacting system or application performance in real time.
* **ServiceLens / Application Signals**: Correlates metrics, logs, and X-Ray traces for end-to-end application health.

<figure><img src="../../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

---

## CloudWatch Logs

Centralized log management service to ingest, store, filter, and query logs.

* **Storage & Export**: Export logs to **Amazon S3** for archival/Athena analysis, or stream in near real time to **Amazon OpenSearch Service**, Lambda, or Kinesis via subscription filters.
* **Log Classes**:
  * **Standard**: Full capabilities including **Live Tail** (real-time streaming log viewer), metric filters, alarms, subscription filters, and sensitive data protection.
  * **Infrequent Access (IA)**: ~50% lower ingestion cost for forensic/ad-hoc querying via **CloudWatch Logs Insights**; does **not** support Live Tail, metric filters, alarms, or data protection.
* **CloudTrail Integration**: Stream CloudTrail events to a CloudWatch Log Group for real-time metric filters and alarms.
* **Encryption**: Encrypted at rest by default; optionally encrypt with a customer managed **AWS KMS** key.
* **Retention**: Kept **indefinitely** by default; configurable from **1 day to 10 years**.

### Log Groups, Streams & Events

* **Log Group**: A logical collection of log streams sharing retention and access settings (commonly named with slash paths, e.g., `/company/prod/app`).
* **Log Stream**: A sequence of log events from a single source (e.g., a Lambda execution environment like `2020/07/06/[$LATEST]ebca3857...` or an EC2 instance ID like `i-0761fcbbdc19ffc8`).
* **Log Event**: A single timestamped log record.

### CloudWatch Logs Insights

Interactive log analytics engine for ad-hoc queries without exporting to S3/Athena.

```sql
filter action="REJECT"
| stats count(*) as numRejections by srcAddr
| sort numRejections desc
| limit 20
```

* Queries up to **50 log groups** per request; queries time out after **15 minutes**; results are cached for **7 days**.
* Automatically generates system fields prefixed with `@`: `@message`, `@timestamp`, `@ingestionTime`, `@logStream`, `@log`.
* Auto-discovers structured fields for **JSON logs**, **VPC Flow Logs**, **Route 53**, **Lambda** (`@requestId`, `@duration`, `@billedDuration`, `@maxMemoryUsed`, `@xrayTraceId`), and **CloudTrail**. Use the `parse` command for custom formats.

---

## CloudWatch Metrics

Predefined metrics are organized by AWS service namespace (see [Amazon EC2 CloudWatch Metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)).

### Custom & High-Resolution Metrics

Publish custom metrics using the AWS CLI or SDK:

```bash
aws cloudwatch put-metric-data \
  --metric-name Enterprise-D \
  --namespace Starfleet \
  --unit Bytes \
  --value 231213412 \
  --dimensions HullIntegrity=100,Shield=70,Thrusters=maximum
```

* **Standard Resolution**: 1-minute granularity.
* **High Resolution**: Down to **1-second** granularity (1s, 5s, 10s, 30s, or multiples of 60s).

### EC2 Basic vs. Detailed Monitoring & CloudWatch Agent

| Monitoring Type | EC2 Interval | Other AWS Services |
| --- | --- | --- |
| **Basic Monitoring** (default, free) | 5 minutes | Typically 1 minute (some 3 or 5 minutes) |
| **Detailed Monitoring** (paid) | 1 minute | N/A |

* **Default EC2 Host-Level Metrics (no agent required)**: CPU utilization, network I/O, disk I/O (instance store/EBS), and status checks (system & instance).
* **Unified CloudWatch Agent Metrics (agent required)**: **Memory utilization**, **disk space utilization**, swap/page file usage, and **OS/application log collection**.
* Install and configure the unified agent via **AWS Systems Manager (SSM) Run Command** and attach the **`CloudWatchAgentServerPolicy`** IAM managed policy to the EC2 instance role.

---

## CloudWatch Alarms

Monitors a metric or metric math expression against a threshold and transitions between three states:

* **`OK`**: Within the defined threshold.
* **`ALARM`**: Breached the defined threshold.
* **`INSUFFICIENT_DATA`**: Not enough data points available yet.

**Alarm Actions**: Send an **Amazon SNS** notification, trigger **EC2 Auto Scaling**, perform **EC2 instance actions** (stop/terminate/reboot/recover), or create an **SSM OpsItem**.

### Anatomy of an Alarm

* **Threshold & Condition**: Static threshold (or anomaly detection band) with comparison operators (`>`, `>=`, `<`, `<=`).
* **Period**: Length of time for each aggregated data point (maximum evaluation period: 1 day).
* **Evaluation Periods**: Number of recent periods to inspect.
* **Datapoints to Alarm**: Number of breaching periods required to trigger `ALARM` (e.g., *2 out of 3*).

---

## Key Limits & Free Tier Highlights

* **Alarm Actions**: Up to **5 actions** per alarm.
* **Alarms**: 10 free alarms/month; default quota of **5,000 alarms per Region** per account.
* **Dashboards**: Up to **500 metrics per widget** and **2,500 metrics per dashboard**.
* **Metric Retention**: Stored for up to **15 months** (1s data for 3 hours, 1m for 15 days, 5m for 63 days, 1h for 15 months).
* **Free Tier**: 10 custom metrics, 10 alarms, 1 million API requests, and 1,000 SNS email notifications per month.
