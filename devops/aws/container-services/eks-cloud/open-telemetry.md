# OpenTelemetry (OTel)

**OpenTelemetry (OTel)** is an open-source collection of APIs, SDKs, and tools that **standardizes** how telemetry data—**metrics, logs, and traces**—is instrumented, collected, and exported.

```text
Application (OTel Library)
        │  OTLP (gRPC / HTTP)
        ▼
OTel Collector (Agent)
        │  OTLP
        ▼
OTel Collector (Gateway / Service)
        │  Vendor / Open-Source Exporters
        ▼
Observability Backend (AMP, CloudWatch, X-Ray, OpenSearch, Third-Party)
```

---

## Core Components

| Component | Role | Details |
| --- | --- | --- |
| **Instrumentation (APIs & SDKs)** | Captures metrics, logs, and traces from application code | Supports C++, .NET, Go, Java, JavaScript, PHP, Python, Ruby, Rust, Swift, Elixir, plus auto-instrumentation for frameworks like ASP.NET Core, Spring, Express, and Quarkus. |
| **OTLP (OpenTelemetry Protocol)** | Standard wire protocol for telemetry transport | Transmits telemetry data point-to-point over **gRPC** or **HTTP**. |
| **OTel Collector** | Vendor-agnostic telemetry pipeline (receive, process, export) | Runs as an **Agent** (sidecar/daemon) or standalone **Gateway**. Supports formats such as OTLP, Prometheus, Jaeger, and Fluent Bit—eliminating the need to run multiple vendor-specific agents. |

---

## OpenTelemetry vs. AWS Distro for OpenTelemetry (ADOT)

| Aspect | Upstream OpenTelemetry (OTel) | AWS Distro for OpenTelemetry (ADOT) |
| --- | --- | --- |
| **Maintainer** | CNCF open-source community | AWS-supported, production-ready distribution of OpenTelemetry |
| **Key Advantage** | Vendor-neutral standard across any cloud or backend | Pre-packaged, security-tested, and natively integrated with AWS services and EKS add-ons |

---

## AWS Distro for OpenTelemetry (ADOT)

**ADOT** is a secure, production-ready, AWS-supported distribution of the OpenTelemetry project.

Source: [AWS Distro for OpenTelemetry](https://aws-otel.github.io/)

<figure><img src="../../../../.gitbook/assets/Addon-2-1024x710.png" alt=""><figcaption></figcaption></figure>

### Supported Backends

* **Metrics**: Amazon Managed Service for Prometheus (AMP), Amazon CloudWatch
* **Traces**: AWS X-Ray
* **Logs & Analytics**: Amazon CloudWatch, Amazon OpenSearch Service
* **Streaming & Third-Party**: Amazon MSK (Managed Streaming for Apache Kafka), any OTLP-compliant third-party backend

### Supported Compute Environments

Amazon EC2, Amazon ECS (EC2 & Fargate), Amazon EKS, AWS App Runner, AWS Lambda, and on-premises servers.
