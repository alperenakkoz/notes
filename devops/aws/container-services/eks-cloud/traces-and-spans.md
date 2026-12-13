# Traces and Spans

In distributed tracing (such as OpenTelemetry, Jaeger, and AWS X-Ray), **traces** and **spans** model how a request flows through microservices.

* **Trace**: The complete end-to-end execution path of a request through a system, represented as a **Directed Acyclic Graph (DAG)** of spans.
* **Span**: A single logical unit of work within a trace (e.g., an HTTP request, database query, or function call), containing an operation name, start timestamp, duration, and optional attributes/events.
* **Nesting & Context**: Spans can be nested (parent-child) and ordered to represent causal relationships and latency bottlenecks across services.

<figure><img src="../../../../.gitbook/assets/spans-traces.png" alt=""><figcaption></figcaption></figure>
