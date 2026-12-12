# Open Telemetry

OTEL is a collection open source tools, APIs and SDKs to instrument, generate, collect and export telemetry data.

OTEL is **standardizes** the way **telemetry data (metrics, logs and traces)** are generated and collected.

Wire protocol: A wire protocol refers to a way of getting data form point to point eg. SOAP

OTEL Library -> Otel collector (agent) -> otel collector (service) -> backend

**Instrumentation** is the act of embedding a monitoring library into your existing application in order to capture monitoring data such as metrics, traces or logging.

Supported language;\
c++, .net, go, java, js, php, python, ruby, rust, swift, elixir ... \
Also ASP.NET CORE, Spring, Express, Quarkus has plug and play libraries

**Collector** is an agent installed on the target machine, or as a dedicate server and is vendor-agnostic way to receive, process and export telemetry data. It removes the need to run, operate and maintain multiple agent/collectors.

This works with improved scalability and supports open-source observability data formats (Jaeger, Pormetheus, Fluent bit etc.) sending to one or more open-source or commercial back ends.

The local Collector Agent is the default location to which instrumentation libraries export their telemetry data.

***

#### AWS Distro for OpenTelemetry

ADOT is a secure, production-ready, AWS supported distribution of the OpenTelemetry project.

[https://aws-otel.github.io/](https://aws-otel.github.io/)

<figure><img src="../../../../.gitbook/assets/Addon-2-1024x710.png" alt=""><figcaption></figcaption></figure>

Send correlated logs, metrics, and traces to or from more observability backends such as:

* Amazon Managed Service for Prometheus (AMP)
* Amazon Managed Streaming for Apache Kafka (MSK)
* Amazon CloudWatch
* AWS X-Ray
* Amazon Open Search
* any OpenTelemetry Portocol (OTLP) compliant backend

Oberserve apps running in:

* EC2
* ECS EC2
* Fargate
* EKS
* AWS App Runner
* AWS Lambda
* On-premise
