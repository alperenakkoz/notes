# Observability Services

#### **The Pillars of Observability**

**What is Observability?**\
The ability to measure and understand how internal systems work in order to answer questions regarding performance, tolerance, security and faults within a system / application.

To obtain observability you need to use **Metrics, Logs and Traces**.\
You have to use them together, using them in isolate does not gain you observability.

**Metrics**

A number that is measured over period of time.\
eg. If we measured the CPU usage and aggregated it over a period of time we could have an **Average CPU metric**.

**Logs**

A text file where each line contains event data about what happened at a certain time.

**Traces**

A history of request that is travels through multiple Apps/services so we can pinpoint performance or failure.

\* **Alarms** is sometimes considered the **fourth Pillar of Observability**.

***

#### **CloudWatch**

Amazon **CloudWatch** is a comprehensive monitoring and observability service that provides real-time insights into the performance and operational health of AWS resources and applications. It offers metrics, logs, and alarms to track various AWS services, enabling you to visualize performance data, troubleshoot issues, and automate operational responses. With features like CloudWatch Logs, CloudWatch Metrics, and CloudWatch Dashboards, you can gain deep visibility into system behavior, detect anomalies, and set up automated actions based on predefined thresholds.

#### **EventBridge**

Amazon **EventBridge** is a serverless event bus service that facilitates the connection of various AWS services and third-party applications. It enables real-time event-driven architectures by routing events from sources like AWS Lambda, S3, DynamoDB, and external SaaS applications to targets like Lambda functions, Step Functions, and more. EventBridge helps build scalable, loosely coupled applications that react to system changes or triggers, improving the observability of workflows, and enabling automation in response to events across your AWS environment.

#### **AWS Health**

**AWS Health** is a service that provides personalized, real-time insights into the status and health of your AWS resources and services. It offers both **AWS Health Dashboard** and **AWS Health API**, giving you notifications and detailed reports of incidents, scheduled maintenance, and other changes that could affect your AWS infrastructure. This service helps ensure that you are proactively informed about operational issues, enabling you to respond quickly to any potential disruptions to your applications and workloads.

#### **Trusted Advisor**

**AWS Trusted Advisor** is an online resource that provides real-time guidance to help you optimize your AWS environment. It evaluates your AWS account against best practices in five categories: cost optimization, performance, security, fault tolerance, and service limits. Trusted Advisor offers actionable recommendations, such as identifying unused resources, improving security configurations, and optimizing for cost savings. By following these suggestions, you can improve operational efficiency, reduce risks, and enhance the performance of your cloud resources.

#### **CloudTrail**

**AWS CloudTrail** is a service that enables governance, compliance, and operational auditing of your AWS account by logging and continuously monitoring API calls made within your environment. CloudTrail records details about each API call, including the identity of the caller, the time of the request, the source IP, and the parameters passed. This allows you to track activity, troubleshoot issues, and detect unauthorized access. CloudTrail is essential for maintaining security, auditing usage patterns, and ensuring that you can meet compliance requirements.

***

| **Feature**          | **CloudWatch**                                                                         | **EventBridge**                                                | **AWS Health**                                                                         | **Trusted Advisor**                                                                | **CloudTrail**                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| **Purpose**          | Monitor and observability                                                              | Event-driven architecture for event routing and processing     | Provides personalized alerts and information about AWS infrastructure issues           | Provides real-time best practice guidance for provisioning resources               | Provides governance, compliance, and operational auditing by logging API calls                            |
| **Primary Function** | Collect and monitor metrics and logs, create alarms, and automate responses            | Event routing and event-driven workflows across AWS services   | Monitor and notify about AWS service issues affecting your account                     | Offers recommendations on cost, security, fault tolerance, performance, and limits | Capture and log API calls made on AWS services for auditing and compliance                                |
| **Data Type**        | Metrics, logs, alarms, system performance data, dashboard                              | Events, messages, JSON-based payloads                          | Information about AWS service disruptions, maintenance events                          | cost optimization, vulnerabilities, performance improvements                       | API activity logs                                                                                         |
| **Event Handling**   | Alerts based on metrics/thresholds, automated responses to alarms (e.g., Auto Scaling) | Event filtering, routing, and target triggering based on rules | Alerts and notifications for ongoing and past events affecting your AWS infrastructure | Real-time guidance and best practices for resource configuration                   | Capture, log, and store API activities for audit purposes; integrate with CloudWatch for real-time alerts |
