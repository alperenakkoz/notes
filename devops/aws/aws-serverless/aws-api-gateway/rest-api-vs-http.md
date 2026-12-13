# REST API vs. HTTP API

* **HTTP APIs** are designed for low-latency, cost-effective (up to ~70% cheaper) proxy APIs with built-in JWT/OIDC authorization.
* **REST APIs** offer the full API management feature set, including caching, AWS WAF, API keys/usage plans, request/response transformation, private endpoints, and AWS X-Ray tracing.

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
