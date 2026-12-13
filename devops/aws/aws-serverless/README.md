# AWS Serverless (AWS Lambda)

**AWS Lambda** is a serverless Function-as-a-Service (FaaS) platform that lets you run code without provisioning or managing servers. It scales automatically based on incoming requests, and you pay only for the compute time and requests you consume.

## Supported Runtimes

* **Managed Runtimes**: Node.js, Python, Java, .NET (C#), Ruby.
* **OS-Only / Custom Runtimes**: Go, Rust, C++, PHP, PowerShell, Swift, or any language via a custom runtime or container image.

Basic setup flow:
1. Choose a runtime (or container image).
2. Upload your code.
3. Configure triggers.
4. Assign an IAM execution role granting permissions to downstream AWS services.

---

## Triggers

Lambda functions can be invoked directly via the AWS SDK/CLI or triggered by AWS and partner services, including:

* Amazon API Gateway & Application Load Balancer (ALB)
* Amazon S3, Amazon SQS, Amazon SNS, Amazon DynamoDB Streams
* Amazon CloudFront (Lambda@Edge), Amazon EventBridge (including SaaS partners like Datadog and PagerDuty)

---

## Invocations & Destinations

* **Synchronous Invocations**: The caller waits for the function to process the event and return a response (e.g., API Gateway, ALB).
* **Asynchronous Invocations**: Lambda queues the event and immediately returns a response to the caller (e.g., S3, SNS).

For asynchronous invocations, you can route execution records on **success** or **failure** to a **Destination**:
* Amazon SNS Topic
* Amazon SQS Queue
* Another AWS Lambda Function
* Amazon EventBridge Event Bus

---

## Resource Limits (Memory, Timeout & Storage)

* **Timeout**: Default `3s` | Min `1s` | Max `15 min` (`900s`)
* **Memory** (1 MB increments; CPU scales proportionally with memory): Default `128 MB` | Min `128 MB` | Max `10,240 MB` (10 GB)
* **Ephemeral Storage (`/tmp`)**: Default `512 MB` | Min `512 MB` | Max `10,240 MB` (10 GB)

---

## Function Versions & Aliases

* **Versions**: Immutable snapshots of your function code and configuration, each with its own unique ARN.
  * **Qualified ARN** (includes version or alias suffix): `arn:aws:lambda:aws-region:acct-id:function:helloworld:$LATEST`
  * **Unqualified ARN** (no suffix; implicitly points to `$LATEST`): `arn:aws:lambda:aws-region:acct-id:function:helloworld`
* **Aliases**: Named pointers (e.g., `prod`, `dev`) to specific function versions. Aliases allow stable endpoints for callers and support weighted traffic shifting (canary/blue-green deployments) between two versions.

---

## Layers

A **Lambda Layer** is a ZIP archive containing shared libraries, custom runtimes, or dependencies so you do not have to bundle them into every function package.

* Up to **5 layers** per function.
* Total unzipped size of the function plus all attached layers cannot exceed **250 MB**.

---

## Instruction Set Architecture

* **`arm64`** (AWS Graviton2) or **`x86_64`**.
* Prefer **`arm64`** when compatible for better price-performance.

---

## Runtimes

A **Lambda Runtime** is a fully managed, security-hardened execution environment for a specific programming language, defined by a **named version** (e.g., Python 3.13, Node.js 22), an **identifier** (e.g., `python3.13`, `nodejs22.x`), and an **OS** (e.g., Amazon Linux 2023). Deprecated runtimes are blocked from new function creation and eventually from updates.

```bash
aws lambda create-function \
  --function-name MyPythonFunction \
  --handler lambda_function.lambda_handler \
  --runtime python3.13 \
  --role arn:aws:iam::123456789012:role/execution_role \
  --zip-file fileb://function.zip
```

### OS-Only Runtimes

Use OS-only runtimes when you do not need a preinstalled language runtime:
1. **Ahead-of-Time (AOT) Compiled Languages**: Go, Rust, C++, .NET Native AOT, Java GraalVM Native (compiled to a Linux binary matching the target architecture, including a runtime interface client).
2. **Third-Party Runtimes**: e.g., Bref for PHP, Swift AWS Lambda Runtime.
3. **Custom Runtimes**: Any language or version not natively managed by Lambda.

Available OS-only runtime identifiers:
* **Amazon Linux 2023**: `provided.al2023`
* **Amazon Linux 2**: `provided.al2`

---

## Deployment Packages

Lambda supports two deployment package formats:

* **ZIP Archive**: Code and dependencies zipped together. Upload directly (up to **50 MB** zipped) or via **Amazon S3** (up to **250 MB** unzipped).
* **Container Image**: Build a container image (up to **10 GB**), push it to **Amazon ECR**, and reference the image URI in Lambda.

For building and deploying serverless applications as code, see [AWS SAM (Serverless Application Model)](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). Use the **AWS Serverless Application Repository** to discover, deploy, and share pre-built reusable serverless applications (packaged as SAM templates) across teams or publicly.

---

## Lambda Function URLs

**Function URLs** provide a dedicated HTTP(S) endpoint directly for a Lambda function without requiring Amazon API Gateway or an ALB.

```text
https://<url-id>.lambda-url.<region>.on.aws/
```

* **Authentication**: Supports only `AWS_IAM` (SigV4-authenticated IAM users/roles) or `NONE` (public access). Does **not** natively support Cognito or Lambda authorizers.
* **Trade-offs**: Lightweight and free (no API Gateway cost), but lacks advanced API management features like usage plans, caching, WAF integration, or custom routing.

Example URL:

```text
https://abcdef1234.lambda-url.us-east-1.on.aws/
```

---

## Concurrency, Cold Starts & VPC Integration (SAA-C03)

* **Concurrency**:
  * **Unreserved Concurrency**: Shared account-level pool (default **1,000** concurrent executions per Region, adjustable).
  * **Reserved Concurrency**: Guarantees a dedicated concurrency slice for a function and caps its maximum concurrent executions (prevents one function from exhausting account concurrency or overwhelming a downstream DB; setting `0` throttles all invocations).
  * **Provisioned Concurrency**: Keeps a specified number of execution environments pre-initialized and warm to eliminate **cold starts** (billed continuously while active).
* **Lambda SnapStart**: Reduces cold-start latency (sub-second startup) by taking an encrypted Firecracker microVM snapshot after initialization and resuming from it. Supported on **Java 11+**, **Python 3.12+**, and **.NET 8+**.
* **Event Source Mapping**: Polls event-streaming or queue services (**Amazon SQS**, **Amazon Kinesis Data Streams**, **Amazon DynamoDB Streams**, **Amazon MSK**) in batches and invokes Lambda synchronously.
* **Lambda in a VPC**: Uses **Hyperplane ENIs** shared across execution environments in the same subnet/security group. A VPC-attached Lambda has **no public IP** and no internet access by default—route outbound traffic through a **NAT Gateway** or use **VPC Endpoints** (Gateway/Interface) for private AWS API access.
* **Response Streaming**: Progressively streams response payloads (up to **20 MB**) via Function URLs or SDK, improving Time to First Byte (TTFB) compared to the standard 6 MB synchronous payload limit.
