# Amazon EventBridge

**Amazon EventBridge** is a serverless event bus service that connects AWS services, custom applications, and third-party SaaS providers using a decoupled **publish-subscribe** model. It supports event filtering, routing, transformation, archiving, and replay.

---

## Core EventBridge Capabilities

| Capability | Pattern | Key Characteristics | Best For |
| --- | --- | --- | --- |
| **Event Buses & Rules** | Many-to-many pub/sub | Content-based pattern matching; up to 300 rules/bus, 5 targets/rule; archiving & replay | Event-driven routing across AWS services, custom apps, and SaaS partners |
| **EventBridge Scheduler** | Serverless cron / one-time scheduler | **Millions** of schedules, **time zone & DST** awareness, flexible time windows, 270+ AWS targets | Large-scale recurring or one-time scheduled invocations |
| **EventBridge Pipes** | Point-to-point integration | Connects 1 producer directly to 1 target with optional filtering, batching, and enrichment | Connecting queues/streams (SQS, Kinesis, DynamoDB Streams, MSK, MQ) to targets without glue code |

---

## Anatomy of an Event

Every EventBridge event shares a standard top-level JSON envelope, while the `detail` object varies by service:

| Field | Description |
| --- | --- |
| `version` | Defaults to `"0"` |
| `id` | Unique event identifier |
| `detail-type` | Describes the event type and structure of `detail` |
| `source` | Service or application that emitted the event (e.g., `aws.ec2`) |
| `account` | 12-digit AWS account ID |
| `time` | Event timestamp (UTC) |
| `region` | AWS Region where the event originated |
| `resources` | Array of ARNs involved in the event |
| `detail` | Service-specific JSON payload |

```json
{
  "version": "0",
  "id": "6a7e8feb-b391-4ef7-e9f1-bf3703467718",
  "detail-type": "EC2 Instance State-change Notification",
  "source": "aws.ec2",
  "account": "121212121212",
  "time": "2020-05-22T14:22:48Z",
  "region": "us-east-1",
  "resources": [
    "arn:aws:ec2:us-east-1:123456789012:instance/i-1234567890abcdef0"
  ],
  "detail": {
    "instance-id": "i-1234567890abcdef0",
    "state": "terminated"
  }
}
```

---

## Event Patterns & Content-Based Filtering

Event patterns filter which events match a rule and get routed to targets. Example matching terminated EC2 instances:

```json
{
  "source": ["aws.ec2"],
  "detail-type": ["EC2 Instance State-change Notification"],
  "detail": {
    "state": ["terminated"]
  }
}
```

### Content-Based Matching Operators

| Operator | Example |
| --- | --- |
| **Prefix** | `{ "region": [{ "prefix": "ca-" }] }` |
| **Exists** | `{ "c-count": [{ "exists": false }] }` |
| **Anything-but** | `{ "state": [{ "anything-but": ["stopped", "overloaded"] }] }` |
| **Empty / Null** | `{ "eventVersion": [""] }` or `{ "responseElements": [null] }` |
| **Numeric** | `{ "x-limit": [{ "numeric": [">", 0, "<=", 5] }] }` |
| **CIDR (IPv4/IPv6)** | `{ "source-ip": [{ "cidr": "10.0.0.0/24" }] }` |

Combined example:

```json
{
  "time": [{ "prefix": "2017-10-02" }],
  "detail": {
    "state": [{ "anything-but": "initializing" }],
    "c-count": [{ "numeric": ["<", 10] }],
    "x-limit": [{ "anything-but": [100, 200, 300] }]
  }
}
```

---

## Rules & Input Transformation

Each rule can route matching events to **up to 5 targets** (e.g., AWS Lambda, SQS, SNS, Amazon Data Firehose, ECS Tasks, Step Functions, API Destinations).

**Configure Input** controls the payload delivered to each target:

| Input Option | Behavior |
| --- | --- |
| **Matched Event** | Passes the full event JSON unchanged |
| **Part of the Matched Event** | Passes a JSONPath subset (e.g., `$.detail`) |
| **Constant (JSON Text)** | Sends static JSON (e.g., `{"Success": true}`) |
| **Input Transformer** | Maps event fields to custom variables and renders a formatted JSON or string template *(reserved variable names: `aws.events.rule-arn`, `aws.events.rule-name`, `aws.events.event`)* |

---

## Scheduled Rules vs. EventBridge Scheduler

| Feature | EventBridge Scheduled Rules | EventBridge Scheduler |
| --- | --- | --- |
| **Schedule Types** | Recurring **Cron** (6 fields: `Minutes`, `Hours`, `Day-of-month`, `Month`, `Day-of-week`, `Year`) or **Rate** (`minute(s)`, `hour(s)`, `day(s)`) | **One-time** or recurring schedules |
| **Scale** | Up to **300 rules** per event bus | **Millions** of schedules |
| **Time Zones & DST** | **UTC only** (1-minute minimum precision) | Full **time zone** & daylight-saving awareness + flexible time windows |
| **Targets** | Standard EventBridge targets | Direct invocation of **270+ AWS services** |

---

## EventBridge Pipes

Point-to-point integration connecting event producers directly to targets without writing custom glue code:

```text
[ Source ] --> [ Filtering (optional) ] --> [ Enrichment (optional) ] --> [ Target ]
```

* **Supported Sources**: **Amazon SQS**, **Kinesis Data Streams**, **DynamoDB Streams**, **Amazon MSK**, **Amazon MQ**.
* **Processing**: Optional **filtering**, **batching**, and **enrichment** (via AWS Lambda, Step Functions, API Gateway, or API Destinations).

---

## CloudTrail Integration, SaaS Partners & Schema Registry

* **AWS CloudTrail Events**: For AWS API calls not natively emitted as EventBridge events, enabling **AWS CloudTrail** allows EventBridge to match them via `"detail-type": ["AWS API Call via CloudTrail"]` *(events larger than **256 KB** are not delivered)*.
* **Partner Event Sources**: Receive events directly from integrated SaaS providers (e.g., Datadog, Zendesk, Auth0, Shopify) into a dedicated partner event bus ([SaaS Integrations Docs](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas.html)).
* **Schema Registry**: Discovers, stores, and versions OpenAPI/JSON schemas for events on your event bus, and generates **code bindings** (Java, Python, TypeScript, Go) downloadable via the AWS Console or AWS Toolkit for VS Code.

---

## Key Limits & Quotas

| Resource / Operation | Quota |
| --- | --- |
| **Event Buses** | Up to **100** per account per Region |
| **Rules** | Up to **300 rules** per event bus |
| **Targets** | Up to **5 targets** per rule |
| **Connections / API Destinations** | Up to **3,000** each per account |
| **PutEvents Throughput** | **2,500–10,000 requests/second** depending on Region (soft quota) |
