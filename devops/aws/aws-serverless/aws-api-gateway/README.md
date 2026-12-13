# Amazon API Gateway

**Amazon API Gateway** is a fully managed service for creating, publishing, maintaining, monitoring, and securing **REST**, **HTTP**, and **WebSocket** APIs at any scale. It acts as the "front door" for applications to access backend services running on AWS Lambda, Amazon EC2, or any HTTP endpoint.

## Key Features

* **Fully Managed & Scalable**: Automatically scales to handle hundreds of thousands of concurrent API calls with no infrastructure to manage.
* **Staging & Versioning**: Supports multiple stages (e.g., `dev`, `staging`, `prod`) and canary deployments for safe releases.
* **Traffic Management**: Built-in **throttling** (steady-state and burst rate limits) and **usage plans/quotas** (max requests per day/week/month) to protect backend services.
* **Authorization & Access Control**: Supports **IAM permissions**, **Amazon Cognito user pools**, **JWT authorizers** (HTTP APIs), and **Lambda authorizers** (custom auth logic).
* **CORS Support**: Configurable Cross-Origin Resource Sharing for browser-based frontends.
* **Monitoring & Logging**: Integrates with **Amazon CloudWatch** (metrics, access logs, execution logs) and **AWS X-Ray** (REST APIs).
* **Response Caching** *(optional, REST APIs)*: Caches endpoint responses by cache key and TTL to reduce backend load and latency.

---

## Endpoint Types, Integrations & Limits (SAA-C03)

* **Endpoint Types**:
  * **Edge-Optimized** *(default for REST)*: Routes global clients through an AWS-managed **CloudFront** distribution to reduce latency.
  * **Regional**: Deployed in a single Region—best for clients in the same Region or when you attach your **own** custom CloudFront distribution.
  * **Private** *(REST only)*: Accessible **only from inside a VPC** via an **Interface VPC Endpoint** and an API Gateway **Resource Policy** (no public internet exposure).
* **Integration Types**:
  * **Lambda Proxy (`AWS_PROXY`)**: Passes the raw HTTP request directly to Lambda and returns Lambda's formatted response (minimal config).
  * **Lambda / AWS Service Integration (`AWS`)**: Uses VTL mapping templates (REST) or direct integrations to invoke AWS services like **SQS**, **SNS**, **DynamoDB**, or **Step Functions** without a Lambda function in between.
  * **HTTP / VPC Link**: Proxies to public HTTP backends or private VPC backends (ALB/NLB).
  * **Mock**: Returns static responses directly from API Gateway without hitting a backend.
* **Key Quotas & Limits**:
  * **Default Throttling**: **10,000 requests/second** steady-state and **5,000** concurrent burst per account/Region (exceeding returns **HTTP `429 Too Many Requests`**).
  * **Max Integration Timeout**: **29 seconds** (default hard limit for HTTP/WebSocket; REST APIs can request an increase, or switch to an **asynchronous pattern** like API Gateway → SQS/Step Functions for long jobs).
  * **Max Payload Size**: **10 MB**.

---

## Pricing

* **REST & HTTP APIs**: Priced by number of API requests, data transfer out, and optional cache memory size (REST APIs).
* **WebSocket APIs**: Priced by number of messages sent/received and connection minutes.

Source: [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
