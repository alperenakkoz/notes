# OpenTelemetry (OTel)

**OpenTelemetry (OTel)** is an open-source collection of APIs, SDKs, and tools that **standardizes** how telemetry data—**metrics, logs, and traces**—is instrumented, collected, and exported.

```text
OTel Library -> OTel Collector (Agent) -> OTel Collector (Gateway/Service) -> Backend
```

## Core Concepts

* **Instrumentation**: Embedding OTel libraries into an application to capture metrics, logs, and traces. Supports C++, .NET, Go, Java, JavaScript, PHP, Python, Ruby, Rust, Swift, Elixir, and auto-instrumentation for frameworks like ASP.NET Core, Spring, Express, and Quarkus.
* **OTLP (OpenTelemetry Protocol)**: The standard wire protocol (over gRPC or HTTP) used to transmit telemetry data from point to point.
* **OTel Collector**: A vendor-agnostic agent or standalone gateway that receives, processes, and exports telemetry data (supporting formats like OTLP, Prometheus, Jaeger, and Fluent Bit) to one or more open-source or commercial backends—eliminating the need to run multiple vendor-specific agents.

---

## AWS Distro for OpenTelemetry (ADOT)

**ADOT** is a secure, production-ready, AWS-supported distribution of the OpenTelemetry project.

Source: [AWS Distro for OpenTelemetry](https://aws-otel.github.io/)

<figure><img src="../../../../.gitbook/assets/Addon-2-1024x710.png" alt=""><figcaption></figcaption></figure>

### Supported Backends

* Amazon Managed Service for Prometheus (AMP)
* Amazon CloudWatch
* AWS X-Ray
* Amazon OpenSearch Service
* Amazon MSK (Managed Streaming for Apache Kafka)
* Any OTLP-compliant third-party backend

### Supported Compute Environments

Amazon EC2, Amazon ECS (EC2 & Fargate), Amazon EKS, AWS App Runner, AWS Lambda, and on-premises servers.
