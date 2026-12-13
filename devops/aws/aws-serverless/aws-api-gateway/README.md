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

## Pricing

* **REST & HTTP APIs**: Priced by number of API requests, data transfer out, and optional cache memory size (REST APIs).
* **WebSocket APIs**: Priced by number of messages sent/received and connection minutes.

Source: [Amazon API Gateway Pricing](https://aws.amazon.com/api-gateway/pricing/)
