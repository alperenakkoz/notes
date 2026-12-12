# REST API vs HTTP

| **Category**       | **Feature**                       | **REST API** | **HTTP API**   |
| ------------------ | --------------------------------- | ------------ | -------------- |
| **Endpoint Type**  | Edge optimized                    | ✅            | ❌              |
|                    | Regional                          | ✅            | ✅              |
|                    | Private                           | ✅            | ❌              |
| **Security**       | Mutual TLS auth.                  | ✅            | ✅              |
|                    | Certificates for backend auth     | ✅            | ❌              |
|                    | AWS WAF                           | ✅            | ❌              |
| **Authorization**  | IAM                               | ✅            | ✅              |
|                    | Resource policies                 | ✅            | ❌              |
|                    | Amazon Cognito                    | ✅            | ✅ _(with JWT)_ |
|                    | Custom auth. with Lambda function | ✅            | ✅              |
|                    | JWT                               | ❌            | ✅              |
| **API Management** | Custom domains                    | ✅            | ✅              |
|                    | API keys                          | ✅            | ❌              |
|                    | Per-client rate limiting          | ✅            | ❌              |
|                    | Per-client usage throttling       | ✅            | ❌              |

| **Category**     | **Feature**                                 | **REST API** | **HTTP API** |
| ---------------- | ------------------------------------------- | ------------ | ------------ |
| **Development**  | CORS configuration                          | ✅            | ✅            |
|                  | Test invocations                            | ✅            | ❌            |
|                  | Caching                                     | ✅            | ❌            |
|                  | User-controlled deployments                 | ✅            | ✅            |
|                  | Automatic deployments                       | ❌            | ✅            |
|                  | Custom gateway responses                    | ✅            | ❌            |
|                  | Canary release deployments                  | ✅            | ❌            |
|                  | Request validation                          | ✅            | ❌            |
|                  | Request parameter transformation            | ✅            | ✅            |
|                  | Request body transformation                 | ✅            | ❌            |
| **Monitoring**   | CloudWatch metrics                          | ✅            | ✅            |
|                  | Access logs to CloudWatch Logs              | ✅            | ✅            |
|                  | Execution logs                              | ✅            | ❌            |
|                  | AWS X-Ray tracing                           | ✅            | ❌            |
| **Integrations** | Public HTTP endpoints                       | ✅            | ✅            |
|                  | AWS services (via AWS service integration)  | ✅            | ✅            |
|                  | AWS Lambda functions                        | ✅            | ✅            |
|                  | Private int. with Network Load Balancer     | ✅            | ✅            |
|                  | Private int. with Application Load Balancer | ❌            | ✅            |
|                  | Mock integrations                           | ✅            | ❌            |
