# Traces and Spans

In distributed tracing systems (such as **OpenTelemetry**, **Jaeger**, and **AWS X-Ray**), **traces** and **spans** model how a single request flows across microservices.

---

## Trace vs. Span

| Concept | Scope | Structure & Contents | Purpose |
| --- | --- | --- | --- |
| **Trace** | End-to-end request lifecycle | A **Directed Acyclic Graph (DAG)** of all spans generated for one request across services | Shows the complete execution path of a request through a distributed system |
| **Span** | Single logical unit of work | Operation name, start timestamp, duration, and optional attributes/events (e.g., an HTTP request, database query, or function call) | Measures individual operations and pinpoints latency bottlenecks |

---

## Span Nesting & Context Propagation

Spans can be nested (**parent-child**) and ordered chronologically to represent causal relationships and latency bottlenecks across services:

```text
Trace (End-to-End Request)
 ├── Root Span: API Gateway / Frontend HTTP Request
 │    ├── Child Span: Auth Service Validation
 │    └── Child Span: Order Service Handler
 │         └── Child Span: Database Query
```

<figure><img src="../../../../.gitbook/assets/spans-traces.png" alt=""><figcaption></figcaption></figure>

---

## How Traces & Spans Fit into Observability

| Signal | What It Captures | Best Used For |
| --- | --- | --- |
| **Traces** | End-to-end journey of a single request across services | Following distributed request flows and identifying failing hops |
| **Spans** | Timed building blocks inside a trace | Pinpointing exact latency bottlenecks (e.g., a slow DB query) |
| **Metrics** | Aggregated numerical time-series measurements | Dashboards, alerting, and tracking system health trends |
| **Logs** | Timestamped discrete event records | Detailed debugging of errors and application state |
