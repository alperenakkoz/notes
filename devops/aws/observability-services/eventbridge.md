# Amazon EventBridge

**Amazon EventBridge** is a serverless event bus service that connects AWS services, custom applications, and third-party SaaS providers using a decoupled **publish-subscribe** model. It supports event filtering, routing, transformation, archiving, and replay.

## Anatomy of an Event

Every EventBridge event shares a standard top-level JSON envelope, while the `detail` object varies by service:

* **`version`**: Defaults to `"0"`.
* **`id`**: Unique event identifier.
* **`detail-type`**: Describes the event type and structure of `detail`.
* **`source`**: Service or application that emitted the event (e.g., `aws.ec2`).
* **`account`**: 12-digit AWS account ID.
* **`time`**: Event timestamp (UTC).
* **`region`**: AWS Region where the event originated.
* **`resources`**: Array of ARNs involved in the event.
* **`detail`**: Service-specific JSON payload.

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

## Scheduled Expressions & EventBridge Scheduler

* **EventBridge Rules (Cron/Rate)**: Serverless schedules running in **UTC** with **1-minute** minimum precision (up to 300 rules per event bus):
  * **Cron Expressions**: 6 fields (`Minutes`, `Hours`, `Day-of-month`, `Month`, `Day-of-week`, `Year`).
  * **Rate Expressions**: Simple fixed intervals (`minute(s)`, `hour(s)`, or `day(s)`).
* **EventBridge Scheduler**: Purpose-built serverless scheduler supporting **millions** of one-time or recurring schedules, **time zone** and daylight-saving awareness, flexible time windows, and direct invocation of 270+ AWS services.

---

## EventBridge Pipes

Point-to-point integration connecting event producers (**SQS**, **Kinesis Data Streams**, **DynamoDB Streams**, **Amazon MSK**, **Amazon MQ**) directly to targets with optional **filtering**, **batching**, and **enrichment** (Lambda, Step Functions, API Gateway, API Destinations) without writing glue code.

---

## CloudTrail Events

For AWS API calls not natively emitted as EventBridge events, enabling **AWS CloudTrail** lets EventBridge match them using `"detail-type": ["AWS API Call via CloudTrail"]` (events larger than 256 KB are not delivered).

---

## Event Patterns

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

### Common Content-Based Matching Operators

* **Prefix**: `{ "region": [{ "prefix": "ca-" }] }`
* **Exists**: `{ "c-count": [{ "exists": false }] }`
* **Anything-but**: `{ "state": [{ "anything-but": ["stopped", "overloaded"] }] }`
* **Empty / Null**: `{ "eventVersion": [""] }` or `{ "responseElements": [null] }`
* **Numeric**: `{ "x-limit": [{ "numeric": [">", 0, "<=", 5] }] }`
* **CIDR (IPv4/IPv6)**: `{ "source-ip": [{ "cidr": "10.0.0.0/24" }] }`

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

## EventBridge Rules & Input Transformation

Each rule can route matching events to **up to 5 targets** (e.g., AWS Lambda, SQS, SNS, Kinesis Data Firehose, ECS Tasks, Step Functions, API Destinations).

**Configure Input** controls the payload sent to a target:
* **Matched Event**: Passes the full event JSON.
* **Part of the Matched Event**: Passes a JSONPath subset (e.g., `$.detail`).
* **Constant (JSON Text)**: Sends static JSON (e.g., `{"Success": true}`).
* **Input Transformer**: Maps event fields to custom variables and renders a formatted JSON or string template (reserved variable names: `aws.events.rule-arn`, `aws.events.rule-name`, `aws.events.event`).

---

## Partner Event Sources & Schema Registry

* **Partner Event Sources**: Receive events directly from integrated SaaS providers (e.g., Datadog, Zendesk, Auth0, Shopify) into a partner event bus. ([SaaS Integrations Docs](https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas.html))
* **Schema Registry**: Discovers, stores, and versions OpenAPI/JSON schemas for events on your event bus, and generates **code bindings** (Java, Python, TypeScript, Go) downloadable via the AWS Console or AWS Toolkit for VS Code.

---

## Key Limits & Quotas

* **Event Buses**: Up to **100** per account per Region.
* **Rules**: Up to **300 rules** per event bus.
* **Targets**: Up to **5 targets** per rule.
* **Connections / API Destinations**: Up to **3,000** each per account.
* **PutEvents Throughput**: 2,500–10,000 requests/second depending on Region (soft quota).
