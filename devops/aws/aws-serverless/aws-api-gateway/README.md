# Amazon API Gateway

**Amazon API Gateway** is a fully managed service for creating, publishing, maintaining, monitoring, and securing **REST**, **HTTP**, and **WebSocket** APIs at any scale. It acts as the "front door" for applications to access backend services running on AWS Lambda, Amazon EC2, or any HTTP endpoint.

```text
Clients ──▶ API Gateway (Auth · Throttling · Routing · Caching) ──▶ Backends (Lambda · AWS Services · HTTP · VPC Link)
```

---

## API Types at a Glance

| API Type | Communication Model | Best Used For | Pricing Basis |
| --- | --- | --- | --- |
| **REST API** | Request-response (stateless) | Full API management (WAF, caching, API keys/usage plans, private endpoints, X-Ray, VTL transforms) | API requests, data transfer out, optional cache memory size |
| **HTTP API** | Request-response (stateless) | Low-latency, cost-effective proxy APIs with native JWT/OIDC auth | API requests and data transfer out |
| **WebSocket API** | Full-duplex, stateful bidirectional | Real-time apps (chat, multiplayer games, live dashboards) | Messages sent/received and connection minutes |

---

## Endpoint Types

| Endpoint Type | Supported APIs | Routing & Access | Best Used For |
| --- | --- | --- | --- |
| **Edge-Optimized** *(default for REST)* | REST only | Routes global clients through an AWS-managed **CloudFront** distribution | Geographically distributed clients needing reduced latency |
| **Regional** | REST, HTTP, WebSocket | Deployed in a single AWS Region | Clients in the same Region, or when attaching your **own** custom CloudFront distribution |
| **Private** | REST only | Accessible **only from inside a VPC** via an **Interface VPC Endpoint** and an API Gateway **Resource Policy** | Internal-only APIs with zero public internet exposure |

---

## Integration Types

| Integration Type | How It Works | Typical Use Case |
| --- | --- | --- |
| **Lambda Proxy (`AWS_PROXY`)** | Passes the raw HTTP request directly to Lambda and returns Lambda's formatted response | Minimal configuration; Lambda handles request parsing and response formatting |
| **Lambda / AWS Service (`AWS`)** | Uses VTL mapping templates (REST) or direct integrations to invoke AWS services | Calling **SQS**, **SNS**, **DynamoDB**, or **Step Functions** directly without a Lambda function in between |
| **HTTP / VPC Link** | Proxies requests to public HTTP backends or private VPC backends (ALB/NLB) | Exposing existing microservices or EC2/ECS/EKS workloads behind API Gateway |
| **Mock** | Returns static responses directly from API Gateway without hitting a backend | Prototyping, testing, or returning static CORS/health responses |

---

## Key Features

* **Fully Managed & Scalable**: Automatically scales to handle hundreds of thousands of concurrent API calls with no infrastructure to manage.
* **Staging & Versioning**: Supports multiple stages (e.g., `dev`, `staging`, `prod`) and canary deployments for safe releases.
* **Traffic Management**: Built-in **throttling** (steady-state and burst rate limits) and **usage plans/quotas** (max requests per day/week/month) to protect backend services.
* **Authorization & Access Control**: Supports **IAM permissions**, **Amazon Cognito user pools**, **JWT authorizers** (HTTP APIs), and **Lambda authorizers** (custom auth logic).
* **CORS Support**: Configurable Cross-Origin Resource Sharing for browser-based frontends.
* **Monitoring & Logging**: Integrates with **Amazon CloudWatch** (metrics, access logs, execution logs) and **AWS X-Ray** (REST APIs).
* **Response Caching** *(optional, REST APIs)*: Caches endpoint responses by cache key and TTL to reduce backend load and latency.

---

## Key Quotas & Limits

| Quota / Limit | Default Value | Behavior & Architectural Guidance |
| --- | --- | --- |
| **Default Throttling** | **10,000 req/s** steady-state and **5,000** concurrent burst (per account/Region) | Exceeding the limit returns **HTTP `429 Too Many Requests`**. |
| **Max Integration Timeout** | **29 seconds** | Hard limit for HTTP/WebSocket APIs; REST APIs can request an increase. For long-running jobs, switch to an **asynchronous pattern** (e.g., API Gateway → SQS or Step Functions). |
| **Max Payload Size** | **10 MB** | Requests or responses exceeding 10 MB are rejected. |

---

## Pricing

* **REST & HTTP APIs**: Priced by number of API requests, data transfer out, and optional cache memory size (REST APIs).
* **WebSocket APIs**: Priced by number of messages sent/received and connection minutes.

Source: [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
