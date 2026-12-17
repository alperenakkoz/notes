# Observability Services

**Observability** is the ability to measure and understand a system's internal state from its outputs to diagnose performance, reliability, and security issues.

---

## The Pillars of Observability

Observability combines three core telemetry signals—alongside **Alarms** as an actionable fourth pillar:

| Pillar | Definition | Example |
| --- | --- | --- |
| **Metrics** | Numerical measurements aggregated over time | Average EC2 CPU utilization, ALB 5xx error count |
| **Logs** | Timestamped text or structured records of discrete events | Application stack traces, VPC Flow Logs, CloudTrail API logs |
| **Traces** | End-to-end execution paths of requests across distributed services | Request latency from API Gateway → Lambda → DynamoDB |
| **Alarms** | Threshold-based alerts that notify teams or trigger automated remediation | Scale out ASG when CPU > 70% for 3 consecutive periods |

---

## Service Comparison: Choosing the Right Service

| Service | Question It Answers | Primary Function | Data Type | Event / Alert Handling |
| --- | --- | --- | --- | --- |
| **[Amazon CloudWatch](cloudwatch.md)** | *"How is my system performing?"* | Collect metrics/logs, trigger alarms, visualize dashboards | Metrics, logs, alarms, dashboards | Threshold alarms & automated actions (SNS, Auto Scaling, EC2, SSM) |
| **[AWS CloudTrail](cloudtrail.md)** | *"Who made what API call and when?"* | Governance, compliance, and API activity auditing | API call event logs | Deliver logs to S3, CloudWatch Logs, or EventBridge |
| **AWS Config** | *"What did this resource's configuration look like over time?"* | Track resource configuration history & evaluate compliance rules | Configuration snapshots & compliance timelines | Config Rules, Conformance Packs, and SSM auto-remediation |
| **[Amazon EventBridge](eventbridge.md)** | *"How do I react to and route events?"* | Serverless event bus for event-driven routing and automation | JSON event payloads | Rule-based content filtering & target invocation |
| **AWS X-Ray** | *"Where is the latency or error inside my microservices?"* | Distributed request tracing and service map visualization | Traces (segments & subsegments) | Service map & latency/fault analytics |
| **[AWS Trusted Advisor](trusted-advisor.md)** | *"Am I following AWS best practices?"* | Real-time checks across cost, security, fault tolerance, performance, limits, and ops | Best-practice checks & recommendations | Traffic-light status checks (green / yellow / red) |
| **[AWS Health](aws-health.md)** | *"Is AWS experiencing an outage or maintenance affecting my account?"* | Account-specific AWS service disruption and maintenance alerts | Service disruption & scheduled maintenance events | Health Dashboard, Health API, and EventBridge integration |

---

## Core AWS Observability & Governance Services

* **[Amazon CloudWatch](cloudwatch.md)**: Collects metrics, logs, alarms, and dashboards to monitor AWS resources and applications in real time.
* **[AWS CloudTrail](cloudtrail.md)**: Records API calls and account activity for governance, security auditing, and compliance.
* **AWS Config**: Continuously records resource configuration changes and evaluates compliance against desired rules (see [Organizations, Cost & Backup](../organizations-and-cost-management.md)).
* **[Amazon EventBridge](eventbridge.md)**: Serverless event bus for building event-driven architectures by filtering and routing events across AWS services, custom apps, and SaaS partners.
* **AWS X-Ray**: Distributed tracing service that analyzes and debugs microservices and serverless applications (API Gateway, Lambda, ECS/EKS, EC2) by generating an end-to-end **service map** of latency bottlenecks and errors using **segments**, **subsegments**, and **sampling rules** (instrumented via the X-Ray SDK or OpenTelemetry / ADOT).
* **[AWS Trusted Advisor](trusted-advisor.md)**: Evaluates your AWS account against best practices across cost optimization, performance, security, fault tolerance, service limits, and operational excellence.
* **[AWS Health](aws-health.md)**: Delivers personalized, real-time alerts about AWS service disruptions, scheduled maintenance, and account-specific operational events.

> **Tip:** On the exam, remember the classic triad: **CloudWatch** = performance metrics & logs; **CloudTrail** = *who* called *which* API; **AWS Config** = *what* resource configuration changed and whether it is compliant.
