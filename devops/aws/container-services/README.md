# Container Services

AWS provides an end-to-end container stack spanning **image storage**, **orchestration**, and **serverless or server-based compute**.

```text
Container Image (Amazon ECR)
        │
        ▼
Container Orchestrator (Amazon ECS  |  Amazon EKS)
        │
        ▼
Compute Engine (AWS Fargate  |  Amazon EC2  |  On-Premises / Hybrid)
```

---

## Amazon ECS vs. Amazon EKS

Choose an orchestrator based on whether you prefer AWS-native simplicity or open-source Kubernetes portability:

| Feature | Amazon ECS | Amazon EKS |
| --- | --- | --- |
| **Orchestration** | AWS-native container orchestration | Managed Kubernetes orchestration |
| **Operational Overhead** | Lower complexity and simpler setup | Higher complexity; requires Kubernetes expertise |
| **Control Plane Cost** | No additional control plane fee | Per-cluster hourly control plane fee |
| **Multi-Cluster Support** | Supports multiple clusters per account (up to 10,000 per Region) | Supports multiple clusters per account (dedicated control plane each) |
| **Portability** | AWS-proprietary (less portable) | Open-source Kubernetes standard (highly portable) |

---

## Amazon ECR (Elastic Container Registry)

**Amazon ECR** is a fully managed container registry for storing, managing, scanning, and deploying **Docker** and **Open Container Initiative (OCI)** container images and artifacts. Images can be pulled from Amazon ECS, AWS Fargate, Amazon EKS, AWS Lambda, or on-premises environments.

### Key Features

* **Image Scanning**: Scans images on push (basic or enhanced via Amazon Inspector) to detect software vulnerabilities.
* **Replication**: Cross-Region and cross-account replication for private registries.
* **Pull Through Cache**: Automatically caches and syncs images from upstream public/private registries.
* **Encryption**: Encrypts images at rest using AES-256 or AWS KMS.
* **Image Signing**: Supports cryptographic image signing via **AWS Signer**.
* **Lifecycle Policies**: Automates cleanup and expiration of old or untagged container images.
* **Tag Immutability**: Configure repository tags as **mutable** or **immutable** (recommended to prevent overwriting tags; raises `ImageTagAlreadyExistsException`).

### Public vs. Private Registries

| Registry Type | Visibility | Access Control |
| --- | --- | --- |
| **Public Registry** | Publicly accessible via Amazon ECR Public Gallery | Public pull access; IAM controls push/management |
| **Private Registry** | Private to your AWS account | Accessible only to authorized IAM principals |

### Private Registry Access Control: Registry Policy vs. Repository Policy

| Policy Type | Scope | Example Actions |
| --- | --- | --- |
| **Registry Policy** | Registry-level actions across the account | `ecr:ReplicateImage`, `ecr:CreateRepository`, `ecr:BatchImportUpstreamImage` |
| **Repository Policy** | Repository-level actions on a specific repo | `ecr:DescribeImages`, `ecr:DescribeRepositories`, `ecr:BatchGetImage` |

### Pushing an Image to ECR

Authenticate Docker with an ECR authorization token before building, tagging, and pushing:

```bash
aws ecr get-login-password --region <region> \
  | docker login --username AWS --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com

docker build -t my-image .
docker tag my-image:latest <ecr_uri>:latest
docker push <ecr_uri>:latest
```

<figure><img src="../../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

---

## Amazon EKS (Elastic Kubernetes Service) Overview

### Control Plane Architecture & Isolation

* **High-Availability Control Plane**: Runs a single-tenant, AWS-managed Kubernetes control plane per cluster (at least two API server nodes and three `etcd` nodes distributed across three Availability Zones).
* **Cluster Isolation**: Control planes are dedicated to a single EKS cluster and cannot be shared across clusters or AWS accounts.

> **Note:** EKS runs upstream-conformant Kubernetes while integrating AWS-specific managed components (VPC CNI, IAM/Pod Identity, Load Balancer Controller).

Source: [Amazon EKS Deployment Options](https://docs.aws.amazon.com/eks/latest/userguide/eks-deployment-options.html)

### EKS Compute Options: Amazon EC2 vs. AWS Fargate

| Workload Pattern | Amazon EC2 (EKS) | AWS Fargate (EKS) |
| --- | --- | --- |
| **Sustained High Utilization** | Ideal and cost-effective for steady, high-utilization workloads (supports Spot & Savings Plans). | Less cost-effective for sustained high utilization due to serverless per-pod pricing. |
| **One-Time / Burst Tasks** | Requires scaling and managing underlying EC2 nodes (e.g., via Karpenter or Cluster Autoscaler). | Ideal for burst or ad-hoc pods without managing node infrastructure. |
| **Scheduled Tasks** | Works well with predictable capacity and node scheduling. | Great for variable scheduled jobs—pay only while pods are running. |
