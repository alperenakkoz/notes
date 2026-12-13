# Observability Services

## The Pillars of Observability

**Observability** is the ability to measure and understand a system's internal state from its outputs to diagnose performance, reliability, and security issues. It relies on combining three core signals (often with **Alarms** as a fourth pillar):

* **Metrics**: Numerical measurements aggregated over time (e.g., average CPU utilization).
* **Logs**: Timestamped text or structured records of discrete events.
* **Traces**: End-to-end execution paths of requests traveling across distributed services.
* **Alarms**: Threshold-based alerts that notify teams or trigger automated remediation.

---

## Core AWS Observability & Governance Services

* **Amazon CloudWatch**: Collects metrics, logs, alarms, and dashboards to monitor AWS resources and applications in real time.
* **Amazon EventBridge**: Serverless event bus for building event-driven architectures by filtering and routing events across AWS services, custom apps, and SaaS partners.
* **AWS Health**: Delivers personalized, real-time alerts about AWS service disruptions, scheduled maintenance, and account-specific operational events.
* **AWS Trusted Advisor**: Evaluates your AWS account against best practices across cost optimization, performance, security, fault tolerance, service limits, and operational excellence.
* **AWS CloudTrail**: Records API calls and account activity for governance, security auditing, and compliance.
* **AWS X-Ray**: Distributed tracing service that analyzes and debugs microservices and serverless applications (API Gateway, Lambda, ECS/EKS, EC2) by generating an end-to-end **service map** of latency bottlenecks and errors using segments, subsegments, and sampling rules (instrumented via X-Ray SDK or OpenTelemetry / ADOT).

---

## Comparison

| Feature | Amazon CloudWatch | Amazon EventBridge | AWS Health | AWS Trusted Advisor | AWS CloudTrail |
| --- | --- | --- | --- | --- | --- |
| **Purpose** | Monitoring and observability | Event-driven routing and automation | Account-specific AWS health alerts | Real-time best-practice guidance | Governance, compliance, and API auditing |
| **Primary Function** | Collect metrics/logs, trigger alarms, visualize dashboards | Filter and route events from sources to targets | Notify on AWS outages and scheduled maintenance | Recommend cost, security, reliability, and limit optimizations | Log and retain API calls across AWS |
| **Data Type** | Metrics, logs, alarms, dashboards | JSON event payloads | Service disruption and maintenance events | Best-practice checks and recommendations | API activity event logs |
| **Event Handling** | Threshold alarms and automated actions (e.g., Auto Scaling) | Rule-based pattern matching and target invocation | Dashboard, Health API, and EventBridge integration | Traffic-light status checks (green/yellow/red) | Deliver logs to S3, CloudWatch Logs, or EventBridge |
