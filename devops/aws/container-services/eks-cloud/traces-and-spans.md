# Traces and Spans

A trace is data/execution path through the system, and can be thought of asa a directed acyclic graph (DAG) of spans.

<figure><img src="../../../../.gitbook/assets/spans-traces.png" alt=""><figcaption></figcaption></figure>

A span represents a logical unit of work in Jaeger that has an operation name, the start time of the operation, and the duration.

Spans may be nested and ordered to model causal relationships.
