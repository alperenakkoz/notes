# AWS Serverless (AWS Lambda)

**AWS Lambda** is a serverless Function-as-a-Service (FaaS) platform that lets you run code without provisioning or managing servers. It scales automatically based on incoming requests, and you pay only for the compute time and requests you consume.

**Basic Setup Flow:**
1. Choose a runtime (or container image).
2. Upload your code.
3. Configure triggers.
4. Assign an IAM execution role granting permissions to downstream AWS services.

---

## Invocation Models & Triggers

Lambda supports three distinct invocation models—understanding how each handles responses, retries, and errors is essential for architecture and exam design:

| Invocation Model | How It Works | Example Event Sources | Error & Result Handling |
| --- | --- | --- | --- |
| **Synchronous** | Caller invokes Lambda and **waits** for the function to process the event and return a response | Amazon API Gateway, Application Load Balancer (ALB), Amazon CloudFront (Lambda@Edge), direct AWS SDK/CLI calls | Caller handles retries and errors directly |
| **Asynchronous** | Lambda **queues** the event and immediately returns a response to the caller | Amazon S3, Amazon SNS, Amazon EventBridge (including SaaS partners like Datadog and PagerDuty) | Supports **Lambda Destinations** on success or failure |
| **Event Source Mapping (Polling)** | Lambda **polls** streams or queues in batches and invokes your function synchronously | Amazon SQS, Amazon Kinesis Data Streams, Amazon DynamoDB Streams, Amazon MSK | Batch-level retries and failure handling managed by the mapping |

### Asynchronous Destinations

For **asynchronous invocations**, you can route execution records on **success** or **failure** to a **Destination**:
* Amazon SNS Topic
* Amazon SQS Queue
* Another AWS Lambda Function
* Amazon EventBridge Event Bus

### Lambda Function URLs

**Function URLs** provide a dedicated HTTP(S) endpoint directly for a Lambda function without requiring Amazon API Gateway or an ALB:

```text
https://<url-id>.lambda-url.<region>.on.aws/
# Example:
https://abcdef1234.lambda-url.us-east-1.on.aws/
```

| Feature | Lambda Function URLs | Amazon API Gateway |
| --- | --- | --- |
| **Cost & Complexity** | Lightweight and free (no API Gateway cost) | Paid per request; full API management suite |
| **Authentication** | Only `AWS_IAM` (SigV4-authenticated IAM users/roles) or `NONE` (public access) | IAM, Cognito, JWT/OIDC, Lambda authorizers |
| **Advanced API Features** | No native Cognito/Lambda authorizers, usage plans, caching, WAF, or custom routing | Full support for routing, throttling, caching, WAF, usage plans |

---

## Runtimes, Architectures & Packaging

### Managed vs. OS-Only / Custom Runtimes

A **Lambda Runtime** is a fully managed, security-hardened execution environment defined by a **named version** (e.g., Python 3.13, Node.js 22), an **identifier** (e.g., `python3.13`, `nodejs22.x`), and an **OS** (e.g., Amazon Linux 2023). Deprecated runtimes are blocked from new function creation and eventually from updates.

| Runtime Type | Supported Languages / Use Cases | Runtime Identifiers |
| --- | --- | --- |
| **Managed Runtimes** | Node.js, Python, Java, .NET (C#), Ruby | e.g., `python3.13`, `nodejs22.x` |
| **OS-Only / Custom Runtimes** | **1. AOT Compiled Languages**: Go, Rust, C++, .NET Native AOT, Java GraalVM Native (compiled to a Linux binary matching target arch with a runtime interface client)<br>**2. Third-Party Runtimes**: e.g., Bref for PHP, Swift AWS Lambda Runtime<br>**3. Custom Runtimes**: Any language or version not natively managed by Lambda | **Amazon Linux 2023**: `provided.al2023`<br>**Amazon Linux 2**: `provided.al2` |

Example function creation via AWS CLI:

```bash
aws lambda create-function \
  --function-name MyPythonFunction \
  --handler lambda_function.lambda_handler \
  --runtime python3.13 \
  --role arn:aws:iam::123456789012:role/execution_role \
  --zip-file fileb://function.zip
```

### Instruction Set Architecture: `arm64` vs. `x86_64`

| Architecture | Processor | Recommendation |
| --- | --- | --- |
| **`arm64`** | AWS Graviton2 | **Preferred** when compatible for better price-performance |
| **`x86_64`** | Standard x86-64 | Use when dependencies require x86-64 binaries |

### Deployment Packages: ZIP Archive vs. Container Image

| Format | Size Limits | Distribution Method |
| --- | --- | --- |
| **ZIP Archive** | Up to **50 MB** (direct upload, zipped) or **250 MB** (unzipped, via Amazon S3) | Upload directly or from **Amazon S3** |
| **Container Image** | Up to **10 GB** | Push image to **Amazon ECR** and reference the image URI in Lambda |

> **Tip:** For building and deploying serverless applications as code, see [AWS SAM (Serverless Application Model)](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html). Use the **AWS Serverless Application Repository** to discover, deploy, and share pre-built reusable serverless applications (packaged as SAM templates) across teams or publicly.

### Lambda Layers

A **Lambda Layer** is a ZIP archive containing shared libraries, custom runtimes, or dependencies so you do not have to bundle them into every function package.

* Up to **5 layers** per function.
* Total unzipped size of the function plus all attached layers cannot exceed **250 MB**.

---

## Function Versions & Aliases

| Concept | Mutability | Purpose |
| --- | --- | --- |
| **Versions** | **Immutable** snapshots of code and configuration (each has a unique ARN) | Preserve release history and enable safe rollbacks |
| **Aliases** | **Mutable** named pointers (e.g., `prod`, `dev`) targeting specific versions | Provide stable endpoints for callers and support **weighted traffic shifting** (canary/blue-green deployments) between two versions |

* **Qualified ARN** (includes version or alias suffix): `arn:aws:lambda:aws-region:acct-id:function:helloworld:$LATEST`
* **Unqualified ARN** (no suffix; implicitly points to `$LATEST`): `arn:aws:lambda:aws-region:acct-id:function:helloworld`

---

## Resource Limits & Quotas

| Resource | Default | Minimum | Maximum | Notes |
| --- | --- | --- | --- | --- |
| **Timeout** | `3s` | `1s` | `15 min` (`900s`) | Function terminates if execution exceeds timeout |
| **Memory** | `128 MB` | `128 MB` | `10,240 MB` (10 GB) | Configured in 1 MB increments; **CPU scales proportionally** with memory |
| **Ephemeral Storage (`/tmp`)** | `512 MB` | `512 MB` | `10,240 MB` (10 GB) | Temporary scratch space per execution environment |
| **Sync Response Payload** | — | — | `6 MB` (`20 MB` with Response Streaming) | Use Response Streaming for larger or progressive responses |

---

## Concurrency & Cold Start Optimization

### Concurrency Models: Unreserved vs. Reserved vs. Provisioned

| Concurrency Type | Scope & Behavior | Key Use Case & Billing |
| --- | --- | --- |
| **Unreserved Concurrency** | Shared account-level pool (default **1,000** concurrent executions per Region, adjustable) | Default scaling pool shared across functions |
| **Reserved Concurrency** | Guarantees a dedicated slice for a function **and** caps its maximum concurrent executions | Prevents one function from exhausting account concurrency or overwhelming a downstream DB; setting `0` throttles all invocations. No extra charge. |
| **Provisioned Concurrency** | Keeps a specified number of execution environments pre-initialized and warm | Eliminates **cold starts** for latency-sensitive workloads; **billed continuously** while active. |

### Cold Start Mitigation: Provisioned Concurrency vs. Lambda SnapStart

| Feature | Provisioned Concurrency | Lambda SnapStart |
| --- | --- | --- |
| **Mechanism** | Keeps execution environments continuously initialized and warm | Takes an encrypted **Firecracker microVM snapshot** after initialization and resumes from it for sub-second startup |
| **Runtime Support** | All Lambda runtimes | **Java 11+**, **Python 3.12+**, and **.NET 8+** |

---

## Networking & Response Streaming

### Lambda in a VPC

* Uses **Hyperplane ENIs** shared across execution environments in the same subnet and security group.
* A VPC-attached Lambda has **no public IP** and **no internet access by default**—route outbound internet traffic through a **NAT Gateway**, or use **VPC Endpoints** (Gateway/Interface) for private AWS API access.

### Response Streaming

* Progressively streams response payloads (up to **20 MB**) via **Function URLs** or the **AWS SDK**.
* Improves **Time to First Byte (TTFB)** and overcomes the standard **6 MB** synchronous payload limit.
