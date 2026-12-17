# Managed Compute, App Hosting & Integration Services

Additional SAA-C03 in-scope services for hosting web/mobile applications, running batch jobs, and integrating SaaS/media workflows.

---

## Managed Compute & App Hosting Comparison

| Service | Category | Compute / Hosting Model | Infrastructure Control | Best Use Cases |
| --- | --- | --- | --- | --- |
| **AWS Elastic Beanstalk** | PaaS Web App Hosting | Managed EC2, ASG, ELB, RDS (Java, .NET, Python, Node.js, Go, Ruby, PHP, Docker) | **High** — full access to EC2 instances and `.ebextensions` | Deploying traditional web apps without manually wiring EC2/ELB/ASG |
| **AWS App Runner** | Container Web Hosting | Fully managed containers built from source code or ECR (auto HTTPS, LB, scaling) | **Minimal** — zero cluster management | Containerized web apps and APIs needing fast, zero-ops deployment |
| **AWS Amplify** | Full-Stack Web & Mobile | Managed static/SSR web hosting (Git CI/CD) + mobile/web backends (auth, storage, GraphQL/REST) | **Minimal** — frontend/mobile-first workflow | Static/SSR web apps and full-stack mobile/web backends |
| **AWS Batch** | Batch Computing | Dynamically provisions EC2 (On-Demand/Spot) or Fargate; **scales to zero** when idle | **Configurable** — compute environments & Docker job definitions | Large-scale batch jobs (financial modeling, genomics, rendering, large ETL) |

---

## AWS Elastic Beanstalk

A managed Platform-as-a-Service (**PaaS**) for deploying and scaling web applications (**Java, .NET, Python, Node.js, Go, Ruby, PHP, Docker**) without manually configuring EC2, Auto Scaling, or Load Balancers.

- **Pricing**: **Free** service—you pay only for the underlying AWS resources (EC2, ELB, RDS, S3) it provisions.
- **Full Control**: Unlike pure serverless platforms, you retain full access to the underlying EC2 instances and configuration via `.ebextensions`.

### Deployment Policies

| Policy | Deployment Mechanism | Downtime? | Capacity Impact | Rollback Speed / Safety |
| --- | --- | --- | --- | --- |
| **All at once** | Deploys to all instances simultaneously | **Yes** (brief) | Drops to 0 during update | Fastest deploy; dev/test only |
| **Rolling** | Updates instances in batches | No | Temporarily **reduced** capacity | Requires redeploying old version |
| **Rolling with additional batch** | Launches a new batch first, then updates in batches | No | Maintains **full capacity** | Requires redeploying old version |
| **Immutable** | Launches new instances in a temporary ASG, verifies health, then swaps them in | No | Full capacity maintained | **Safest in-place update**; fast rollback by terminating temp ASG |
| **Traffic splitting** | Canary deployment routing a percentage of traffic to the new version | No | Full capacity maintained | Fast rollback by shifting traffic back |
| **Blue/Green** | Clones environment and swaps Route 53 CNAMEs | **Zero downtime** | Full capacity maintained | **Instant rollback** via CNAME swap |

---

## AWS Batch

A fully managed service for running **batch computing workloads** (financial modeling, genomics, rendering, large ETL jobs) at any scale.

- Dynamically provisions **Amazon EC2** (On-Demand or Spot) or **AWS Fargate** compute environments based on job queue volume and **scales to zero** when idle.
- Supports **Docker container** jobs, multi-node parallel jobs, job dependencies, and automatic retries.

### AWS Batch vs. AWS Lambda

| Dimension | AWS Lambda | AWS Batch |
| --- | --- | --- |
| **Execution Timeout** | Max **15 minutes** | **No timeout limit** (long-running jobs) |
| **Memory & Ephemeral Storage** | Max **10 GB** RAM, **10 GB** `/tmp` | Bounded only by chosen EC2/Fargate compute |
| **Compute Hardware** | Serverless managed runtime | Specialized **EC2**, **GPU**, **Spot**, or **Fargate** compute |
| **Best Fit** | Short, event-driven serverless functions | Long-running, compute-heavy, or GPU/Spot batch workloads |

---

## API, SaaS Integration, Testing & Media Services

| Service | Category | Key Exam Use Cases |
| --- | --- | --- |
| **AWS AppSync** | Managed GraphQL API | Combines data from multiple sources (DynamoDB, Lambda, RDS, OpenSearch, HTTP) in a single GraphQL request; supports **real-time WebSocket subscriptions** and **offline mobile sync**. |
| **Amazon AppFlow** | SaaS Data Integration | Serverless, no-code bidirectional data transfer between **SaaS apps** (Salesforce, ServiceNow, Slack, Zendesk) and AWS (**S3, Redshift**) with encryption and data masking. |
| **AWS Device Farm** | Mobile & Web Testing | Tests mobile and web apps across real physical iOS/Android devices and desktop browsers in the AWS cloud. |
| **AWS Elemental MediaConvert** *(out of scope on SAA-C03)* | Video Transcoding | File-based video transcoding service for broadcast/streaming media formats. *(Note: both Elastic Transcoder and MediaConvert are excluded from current SAA-C03 v1.1.)* |
