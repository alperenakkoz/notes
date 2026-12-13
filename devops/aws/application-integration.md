# Application Integration (SQS, SNS, Step Functions, MQ)

Decoupling microservices and asynchronous processing are core patterns on the AWS Solutions Architect – Associate exam.

---

## Amazon SQS (Simple Queue Service)

A fully managed, serverless **message queuing** service that decouples producers and consumers (pull-based model).

* **Message Size**: Up to **256 KB** per message (larger payloads up to 2 GB use the **Amazon SQS Extended Client Library** backed by Amazon S3).
* **Retention Period**: Configurable from **1 minute to 14 days** (default **4 days**).
* **Visibility Timeout**: Period during which a retrieved message is hidden from other consumers while being processed (default **30 seconds**; max **12 hours**). Extend via `ChangeMessageVisibility` if processing takes longer.
* **Polling**:
  * **Short Polling** *(default, `WaitTimeSeconds = 0`)*: Returns immediately even if no messages are found (queries a subset of servers; higher empty-receive cost).
  * **Long Polling** *(`WaitTimeSeconds` 1–20s)*: Waits for messages to arrive before returning, reducing empty responses and cost.
* **Delay Queues**: Postpones delivery of new messages for **0 seconds to 15 minutes**.
* **Dead-Letter Queue (DLQ)**: Captures messages that fail processing after `maxReceiveCount` attempts for debugging and replay (FIFO queues require a FIFO DLQ; Standard queues require a Standard DLQ).

### Standard vs. FIFO Queues

| Feature | SQS Standard | SQS FIFO |
| --- | --- | --- |
| **Throughput** | Nearly unlimited TPS | Up to 300 msg/s without batching (3,000 msg/s with batching; higher with high-throughput FIFO mode) |
| **Ordering** | Best-effort ordering | Strictly **First-In-First-Out** (per `MessageGroupId`) |
| **Delivery Guarantee** | **At-least-once** (occasional duplicates possible) | **Exactly-once** processing (5-min dedup via `MessageDeduplicationId` or `ContentBasedDeduplication`) |
| **Queue Naming** | Any valid name | Must end with `.fifo` |

---

## Amazon SNS (Simple Notification Service)

A fully managed **publish-subscribe (pub/sub)** messaging service (push-based model).

* **Subscribers**: Pushes messages simultaneously to **Amazon SQS**, **AWS Lambda**, **HTTP/HTTPS webhooks**, **Amazon Data Firehose**, **email**, **SMS**, and mobile push endpoints.
* **Fan-Out Pattern**: Publish a single message to an **SNS topic** subscribed to **multiple SQS queues**—ensuring parallel, independent processing with durability and retry isolation.
* **Message Filtering**: JSON **filter policies** on subscriptions ensure each subscriber only receives relevant messages without needing custom consumer filtering.
* **FIFO Topics**: Supports strict ordering and deduplication when paired with **SQS FIFO** subscribers.

---

## AWS Step Functions

A serverless **workflow orchestration** service that coordinates distributed components (Lambda, ECS, Batch, DynamoDB, SQS, SNS, Glue, SageMaker, human approvals) as **state machines** defined in Amazon States Language (JSON).

* **Key Features**: Built-in error handling (`Retry`, `Catch`), parallel branching, conditional choice states, `Wait` states, and **Callback patterns** (`waitForTaskToken`) for long-running external/human approvals.

| Feature | Standard Workflows | Express Workflows |
| --- | --- | --- |
| **Max Duration** | Up to **1 year** | Up to **5 minutes** |
| **Execution Guarantee** | **Exactly-once** | **At-least-once** (Async) / **At-most-once** (Sync) |
| **Pricing** | Per state transition | Per execution count and duration |
| **Best For** | Order fulfillment, ETL pipelines, human approvals, auditable long processes | High-volume event processing, IoT ingestion, microservice API orchestration |

---

## Amazon MQ

A managed message broker service for **Apache ActiveMQ** and **RabbitMQ**.

* **When to Choose Amazon MQ**: Migrating existing on-premises applications (**rehost / replatform**) that rely on industry-standard protocols (**JMS**, **AMQP**, **MQTT**, **OpenWire**, **STOMP**) without rewriting application code for SQS/SNS.
* Runs on provisioned instances inside a VPC (supports Multi-AZ active/standby or clustered deployments), rather than serverless like SQS/SNS.
