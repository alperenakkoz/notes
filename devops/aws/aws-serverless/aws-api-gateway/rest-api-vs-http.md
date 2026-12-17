# REST API vs. HTTP API

## Summary: When to Choose Which

| Dimension | REST API | HTTP API |
| --- | --- | --- |
| **Primary Goal** | Full-featured API management and governance | Low-latency, cost-effective proxy APIs |
| **Cost** | Standard API Gateway pricing | **Up to ~70% cheaper** than REST APIs |
| **Standout Capabilities** | Response caching, **AWS WAF**, API keys & usage plans, request/response body transformation, **Private** & **Edge-optimized** endpoints, **AWS X-Ray** tracing | Lower latency, built-in **native JWT / OIDC** authorization, **automatic deployments** |

> **Tip:** Default to **HTTP API** for simple, high-throughput, cost-sensitive proxy APIs. Choose **REST API** when you need AWS WAF, response caching, API keys/usage plans, Private endpoints, request validation/body transformation, or AWS X-Ray tracing.

---

## Endpoints, Security & API Management

| Category | Feature | REST API | HTTP API |
| --- | --- | --- | --- |
| **Endpoint Type** | Edge-optimized | ✅ | ❌ |
| | Regional | ✅ | ✅ |
| | Private | ✅ | ❌ |
| **Security** | Mutual TLS authentication | ✅ | ✅ |
| | Client certificates for backend auth | ✅ | ❌ |
| | AWS WAF | ✅ | ❌ |
| **Authorization** | IAM | ✅ | ✅ |
| | Resource policies | ✅ | ❌ |
| | Amazon Cognito | ✅ | ✅ *(with JWT)* |
| | Lambda authorizers | ✅ | ✅ |
| | Native JWT / OIDC | ❌ | ✅ |
| **API Management** | Custom domains | ✅ | ✅ |
| | API keys & usage plans | ✅ | ❌ |
| | Per-client rate limiting & throttling | ✅ | ❌ |

---

## Development, Monitoring & Integrations

| Category | Feature | REST API | HTTP API |
| --- | --- | --- | --- |
| **Development** | CORS configuration | ✅ | ✅ |
| | Test invocations | ✅ | ❌ |
| | Response caching | ✅ | ❌ |
| | User-controlled deployments | ✅ | ✅ |
| | Automatic deployments | ❌ | ✅ |
| | Custom gateway responses | ✅ | ❌ |
| | Canary release deployments | ✅ | ❌ |
| | Request validation | ✅ | ❌ |
| | Request parameter transformation | ✅ | ✅ |
| | Request body transformation | ✅ | ❌ |
| **Monitoring** | CloudWatch metrics | ✅ | ✅ |
| | Access logs to CloudWatch Logs | ✅ | ✅ |
| | Execution logs | ✅ | ❌ |
| | AWS X-Ray tracing | ✅ | ❌ |
| **Integrations** | Public HTTP endpoints | ✅ | ✅ |
| | AWS service integrations | ✅ | ✅ |
| | AWS Lambda functions | ✅ | ✅ |
| | Private integration with NLB | ✅ | ✅ |
| | Private integration with ALB | ✅ *(VPC Link V2)* | ✅ *(VPC Link V2)* |
| | Mock integrations | ✅ | ❌ |
