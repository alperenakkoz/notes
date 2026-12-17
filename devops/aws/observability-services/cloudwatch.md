# Amazon CloudWatch

**Amazon CloudWatch** is a unified monitoring and observability service for AWS resources and applications.

<figure><img src="../../../.gitbook/assets/image (7).png" alt=""><figcaption></figcaption></figure>

---

## Core Capabilities

| Capability | Purpose |
| --- | --- |
| **Logs** | Centralized collection and storage for AWS service logs, EC2 logs, Lambda logs, and custom application logs |
| **Metrics** | Time-ordered data points representing system or application performance (e.g., CPU utilization) |
| **Alarms** | Monitor metrics against thresholds and trigger notifications or automated actions |
| **Dashboards** | Customizable visualizations of metrics and logs |
| **Container Insights** | Collects and aggregates metrics and logs from ECS, EKS, and Kubernetes workloads |
| **Synthetics (Canaries)** | Runs configurable scripts to monitor web endpoints and APIs |
| **Contributor Insights** | Identifies top contributors impacting system or application performance in real time |
| **ServiceLens / Application Signals** | Correlates metrics, logs, and AWS X-Ray traces for end-to-end application health |

---

## CloudWatch Logs

Centralized log management service to ingest, store, filter, and query logs.

### Log Hierarchy

```text
Log Group (shared retention & access settings, e.g., /company/prod/app)
  +-- Log Stream (sequence of events from one source, e.g., EC2 ID i-0761fcbbdc19ffc8 or Lambda instance)
        +-- Log Event (single timestamped log record)
```

* **Log Group**: Logical collection of log streams sharing retention and access settings (commonly named with slash paths, e.g., `/company/prod/app`).
* **Log Stream**: Sequence of log events from a single source (e.g., a Lambda execution environment like `2020/07/06/[$LATEST]ebca3857...` or an EC2 instance ID like `i-0761fcbbdc19ffc8`).
* **Log Event**: A single timestamped log record.

### Log Classes: Standard vs. Infrequent Access (IA)

| Feature | Standard | Infrequent Access (IA) |
| --- | --- | --- |
| **Ingestion Cost** | Standard pricing | **~50% lower** ingestion cost |
| **CloudWatch Logs Insights** | Supported | Supported (ad-hoc / forensic queries) |
| **Live Tail, Metric Filters, Alarms & Subscription Filters** | Supported | **Not supported** |
| **Sensitive Data Protection** | Supported | **Not supported** |

### Storage, Retention, Encryption & Integrations

* **Retention**: Kept **indefinitely** by default; configurable from **1 day to 10 years**.
* **Encryption**: Encrypted at rest by default; optionally encrypt with a customer managed **AWS KMS** key.
* **Export & Streaming**: Export logs to **Amazon S3** for archival/Athena analysis, or stream in near real time to **Amazon OpenSearch Service**, **AWS Lambda**, or **Amazon Kinesis** via **subscription filters**.
* **CloudTrail Integration**: Stream CloudTrail events to a CloudWatch Log Group for real-time metric filters and alarms.

### CloudWatch Logs Insights

Interactive log analytics engine for ad-hoc queries directly on CloudWatch Logs without exporting to S3/Athena.

```sql
filter action="REJECT"
| stats count(*) as numRejections by srcAddr
| sort numRejections desc
| limit 20
```

* **Query Limits**: Queries up to **50 log groups** per request; queries time out after **15 minutes**; results are cached for **7 days**.
* **System Fields (`@`)**: Automatically generates `@message`, `@timestamp`, `@ingestionTime`, `@logStream`, `@log`.
* **Auto-Discovered Fields**: Automatically parses structured fields for **JSON logs**, **VPC Flow Logs**, **Route 53**, **Lambda** (`@requestId`, `@duration`, `@billedDuration`, `@maxMemoryUsed`, `@xrayTraceId`), and **CloudTrail**. Use the `parse` command for custom formats.

---

## CloudWatch Metrics

Predefined metrics are organized by AWS service namespace (see [Amazon EC2 CloudWatch Metrics](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/viewing_metrics_with_cloudwatch.html)).

### Standard vs. High-Resolution Custom Metrics

| Metric Resolution | Granularity | Retention of Raw Points |
| --- | --- | --- |
| **Standard Resolution** | 1-minute granularity | 15 days (1-minute data) |
| **High Resolution** | Down to **1-second** granularity (1s, 5s, 10s, 30s, or multiples of 60s) | 3 hours (1-second data) |

Publish custom metrics using the AWS CLI or SDK:

```bash
aws cloudwatch put-metric-data \
  --metric-name Enterprise-D \
  --namespace Starfleet \
  --unit Bytes \
  --value 231213412 \
  --dimensions HullIntegrity=100,Shield=70,Thrusters=maximum
```

### EC2 Basic vs. Detailed Monitoring

| Monitoring Type | EC2 Interval | Other AWS Services |
| --- | --- | --- |
| **Basic Monitoring** *(default, free)* | 5 minutes | Typically 1 minute (some 3 or 5 minutes) |
| **Detailed Monitoring** *(paid)* | 1 minute | N/A |

### Default EC2 Metrics vs. Unified CloudWatch Agent

| Aspect | Default Host-Level Metrics (No Agent) | Unified CloudWatch Agent Metrics (Agent Required) |
| --- | --- | --- |
| **Metrics Collected** | CPU utilization, network I/O, disk I/O (instance store/EBS), status checks (system & instance) | **Memory utilization**, **disk space utilization**, swap/page file usage, **OS & application logs** |
| **Setup Requirements** | Enabled automatically | Install via **AWS Systems Manager (SSM) Run Command** and attach the **`CloudWatchAgentServerPolicy`** IAM managed policy to the EC2 instance role |

### Metric Retention Schedule

| Data Granularity | Retention Period |
| --- | --- |
| < 60 seconds (High-Resolution) | **3 hours** |
| 1-minute data points | **15 days** |
| 5-minute data points | **63 days** |
| 1-hour data points | **15 months** |

---

## CloudWatch Alarms

Monitors a metric or metric math expression against a threshold and transitions between three states:

| Alarm State | Meaning |
| --- | --- |
| **`OK`** | Metric is within the defined threshold |
| **`ALARM`** | Metric has breached the defined threshold |
| **`INSUFFICIENT_DATA`** | Not enough data points available yet to evaluate the state |

### Anatomy of an Alarm

* **Threshold & Condition**: Static threshold (or anomaly detection band) with comparison operators (`>`, `>=`, `<`, `<=`).
* **Period**: Length of time for each aggregated data point (maximum evaluation period: **1 day**).
* **Evaluation Periods**: Number of recent periods to inspect.
* **Datapoints to Alarm**: Number of breaching periods required to trigger `ALARM` (e.g., *2 out of 3*).

### Alarm Actions

Each alarm supports up to **5 actions**:
* Send an **Amazon SNS** notification
* Trigger **EC2 Auto Scaling** policies
* Perform **EC2 instance actions** (stop, terminate, reboot, recover)
* Create an **SSM OpsItem**

---

## Key Limits & Free Tier Highlights

| Resource / Feature | Limit / Quota |
| --- | --- |
| **Alarm Actions** | Up to **5 actions** per alarm |
| **Alarms per Region** | Default quota of **5,000 alarms per Region** per account |
| **Dashboard Metrics** | Up to **500 metrics per widget** and **2,500 metrics per dashboard** |
| **Metric Retention** | Up to **15 months** (aggregated by granularity) |
| **Free Tier** | **10 custom metrics**, **10 alarms**, **1 million API requests**, and **1,000 SNS email notifications** per month |
