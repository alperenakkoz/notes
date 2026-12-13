# Managed Compute, App Hosting & Integration Services

Additional SAA-C03 in-scope services for hosting web/mobile applications, running batch jobs, and integrating SaaS/media workflows.

---

## AWS Elastic Beanstalk

A managed Platform-as-a-Service (**PaaS**) for deploying and scaling web applications (Java, .NET, Python, Node.js, Go, Ruby, PHP, Docker) without manually configuring EC2, Auto Scaling, or Load Balancers.

* **Pricing**: **Free** service—you pay only for the underlying AWS resources (EC2, ELB, RDS, S3) it provisions.
* **Full Control**: Unlike pure serverless, you retain full access to the underlying EC2 instances and configuration (`.ebextensions`).
* **Deployment Policies**:
  * **All at once**: Fastest, causes brief downtime (dev/test only).
  * **Rolling**: Updates instances in batches; temporarily reduces capacity.
  * **Rolling with additional batch**: Launches a new batch first to maintain full capacity.
  * **Immutable**: Launches new instances in a temporary ASG, verifies health, swaps them in—safest in-place update with fast rollback.
  * **Traffic splitting**: Canary deployment routing a percentage of traffic to the new version.
  * **Blue/Green**: Clone environment and swap CNAMEs (zero downtime, instant rollback).

---

## AWS Batch

A fully managed service for running **batch computing workloads** (financial modeling, genomics, rendering, large ETL jobs) at any scale.

* Dynamically provisions **Amazon EC2** (On-Demand or Spot) or **AWS Fargate** compute environments based on job queue volume and **scales to zero** when idle.
* Supports **Docker container** jobs, multi-node parallel jobs, job dependencies, and automatic retries.
* **AWS Batch vs. AWS Lambda**: Choose **AWS Batch** when jobs exceed Lambda's **15-minute timeout**, **10 GB memory**, or **10 GB `/tmp`** limits, or require specialized EC2/GPU/Spot compute.

---

## Front-End, Mobile & Specialized Services

| Service | Category | Key Exam Use Cases |
| --- | --- | --- |
| **AWS App Runner** | Container Web Hosting | Build and deploy containerized web apps/APIs directly from source code or ECR with automatic HTTPS, load balancing, and scaling—zero cluster management. |
| **AWS Amplify** | Web & Mobile Hosting | Full-stack platform for hosting static/SSR web apps (CI/CD from Git) and provisioning mobile/web backends (auth, storage, GraphQL/REST APIs). |
| **AWS AppSync** | Managed GraphQL API | Combines data from multiple sources (DynamoDB, Lambda, RDS, OpenSearch, HTTP) in a single GraphQL request; supports **real-time WebSocket subscriptions** and **offline mobile sync**. |
| **Amazon AppFlow** | SaaS Data Integration | Serverless, no-code bidirectional data transfer between **SaaS apps** (Salesforce, ServiceNow, Slack, Zendesk) and AWS (**S3, Redshift**) with encryption and data masking. |
| **AWS Elemental MediaConvert** *(out of scope on SAA-C03)* | Video Transcoding | File-based video transcoding service for broadcast/streaming media formats (note: both Elastic Transcoder and MediaConvert are excluded from current SAA-C03 v1.1). |
| **AWS Device Farm** | Mobile & Web Testing | Tests mobile and web apps across real physical iOS/Android devices and desktop browsers in the AWS cloud. |
