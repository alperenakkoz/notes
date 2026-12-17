# Application Integration (SQS, SNS, Step Functions, MQ)

Decoupling microservices and asynchronous processing are core patterns on the AWS Solutions Architect – Associate (SAA-C03) exam.

---

## Service Comparison at a Glance

| Service | Pattern | Delivery Model | API / Protocol | Best For |
| --- | --- | --- | --- | --- |
| **Amazon SQS** | Message queue | **Pull** (consumers poll) | AWS API (HTTP/HTTPS) | Decoupling microservices, buffering traffic spikes, asynchronous work queues |
| **Amazon SNS** | Pub/sub topic | **Push** (fan-out to subscribers) | AWS API (HTTP/HTTPS) | Broadcasting one event to many independent consumers or alerting humans |
| **Amazon EventBridge** | Event bus | **Push** (content-based rules) | AWS API (JSON events) | Event-driven routing across AWS services, custom apps, and SaaS partners (see [Amazon EventBridge](observability-services/eventbridge.md)) |
| **AWS Step Functions** | Workflow orchestration | **State machine** | Amazon States Language (JSON) | Coordinating multi-step distributed workflows with retries, branching, and approvals |
| **Amazon MQ** | Managed message broker | **Push / Pull** (queues & topics) | JMS, AMQP, MQTT, OpenWire, STOMP | Migrating existing on-premises broker workloads (*rehost / replatform*) without rewriting code |

---

## Amazon SQS (Simple Queue Service)

A fully managed, serverless **message queuing** service that decouples producers and consumers using a **pull-based** model.

### Core Mechanics & Limits

| Concept | Details & Quotas |
| --- | --- |
| **Message Size** | Up to **256 KB** per message. For larger payloads (up to **2 GB**), use the **Amazon SQS Extended Client Library**, which stores the payload in Amazon S3 and sends a pointer in SQS. |
| **Retention Period** | Configurable from **1 minute to 14 days** (default: **4 days**). |
| **Visibility Timeout** | Duration a retrieved message is hidden from other consumers while being processed (default: **30 seconds**; max: **12 hours**). Extend with `ChangeMessageVisibility` if processing takes longer to prevent duplicate processing. |
| **Delay Queues** | Postpones initial delivery of new messages for **0 seconds to 15 minutes** (unlike Visibility Timeout, which hides a message *after* a consumer reads it). |
| **Dead-Letter Queue (DLQ)** | Captures messages that fail processing after `maxReceiveCount` attempts for debugging and replay. Queue types must match: **FIFO queues require a FIFO DLQ**; **Standard queues require a Standard DLQ**. |

### Short Polling vs. Long Polling

| Feature | Short Polling *(Default)* | Long Polling |
| --- | --- | --- |
| **Configuration** | `WaitTimeSeconds = 0` | `WaitTimeSeconds` between **1 and 20 seconds** |
| **Behavior** | Returns immediately even if no messages are found (queries a subset of SQS servers) | Waits for messages to arrive before returning |
| **Cost & Efficiency** | Higher empty-receive API call cost | Reduces empty responses, latency, and cost |

> **Tip:** On the exam, enable **Long Polling** (`WaitTimeSeconds` up to 20s) whenever a scenario asks to reduce SQS API costs or eliminate empty receives.

### Standard vs. FIFO Queues

| Feature | SQS Standard | SQS FIFO |
| --- | --- | --- |
| **Throughput** | Nearly unlimited TPS | Up to **300 msg/s** without batching (**3,000 msg/s** with batching; higher with high-throughput FIFO mode) |
| **Ordering** | Best-effort ordering | Strictly **First-In-First-Out** (per `MessageGroupId`) |
| **Delivery Guarantee** | **At-least-once** (occasional duplicates possible) | **Exactly-once** processing (5-minute deduplication window via `MessageDeduplicationId` or `ContentBasedDeduplication`) |
| **Queue Naming** | Any valid name | Must end with `.fifo` |

---

## Amazon SNS (Simple Notification Service)

A fully managed **publish-subscribe (pub/sub)** messaging service using a **push-based** model.

### Supported Subscribers

SNS pushes messages simultaneously to:
* **Application-to-Application (A2A)**: Amazon SQS, AWS Lambda, HTTP/HTTPS webhooks, Amazon Data Firehose.
* **Application-to-Person (A2P)**: Email, SMS, and mobile push endpoints.

### Key Patterns & Features

* **Fan-Out Pattern (SNS + SQS)**: Publish a single message to an **SNS topic** subscribed to **multiple SQS queues**—delivering parallel, independent processing with durability, buffering, and retry isolation.

```text
                  +--> [ SQS Queue A ] --> Service A (e.g., Billing)
Producer --> [ SNS Topic ] +--> [ SQS Queue B ] --> Service B (e.g., Analytics)
                  +--> [ SQS Queue C ] --> Service C (e.g., Notifications)
```

* **Message Filtering**: JSON **filter policies** attached to individual subscriptions ensure each subscriber receives only relevant messages, avoiding custom filtering logic in consumers.
* **SNS FIFO Topics**: Supports strict message ordering and deduplication when paired with **SQS FIFO** subscribers.

> **Note:** **SQS vs. SNS** — Use **SQS** when a message should be processed by a single worker from a pool (pull-based buffering). Use **SNS** when one message must be broadcast to multiple subscribers simultaneously (push-based). Combine **SNS + SQS** for durable fan-out.

---

## AWS Step Functions

A serverless **workflow orchestration** service that coordinates distributed components (Lambda, ECS, Batch, DynamoDB, SQS, SNS, Glue, SageMaker, and human approvals) as **state machines** defined in **Amazon States Language (JSON)**.

### Key Orchestration Features

* **Error Handling**: Built-in `Retry` and `Catch` blocks per state.
* **Flow Control**: Parallel branching, conditional `Choice` states, and `Wait` states.
* **Callback Patterns (`waitForTaskToken`)**: Pauses execution until an external system or human approval returns the task token.

### Standard vs. Express Workflows

| Feature | Standard Workflows | Express Workflows |
| --- | --- | --- |
| **Max Duration** | Up to **1 year** | Up to **5 minutes** |
| **Execution Guarantee** | **Exactly-once** | **At-least-once** (Async) / **At-most-once** (Sync) |
| **Pricing Model** | Per state transition | Per execution count and duration |
| **Best For** | Order fulfillment, ETL pipelines, human approvals, auditable long-running processes | High-volume event processing, IoT ingestion, microservice API orchestration |

---

## Amazon MQ

A managed message broker service for **Apache ActiveMQ** and **RabbitMQ**.

### Key Characteristics

* **Industry-Standard Protocols**: Supports **JMS**, **AMQP**, **MQTT**, **OpenWire**, and **STOMP**.
* **Deployment Model**: Runs on provisioned broker instances inside a **VPC** (supports Multi-AZ active/standby or clustered deployments), rather than serverless like SQS/SNS.
* **When to Choose Amazon MQ**: Migrating existing on-premises applications (**rehost / replatform**) that already depend on standard broker protocols without rewriting application code for SQS or SNS.

### Amazon MQ vs. SQS & SNS

| Dimension | Amazon MQ | Amazon SQS / SNS |
| --- | --- | --- |
| **Architecture** | Managed broker instances inside a VPC | Serverless, cloud-native |
| **Protocols** | JMS, AMQP, MQTT, OpenWire, STOMP | Proprietary AWS HTTP/HTTPS APIs |
| **Best Use Case** | Lift-and-shift migrations from on-premises brokers | New cloud-native / serverless architectures |
