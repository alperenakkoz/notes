# Container Services

#### **AWS ECR (Elastic Container Registry)**

A fully managed Docker container registry that makes it easy for developers to **store, manage** and **deploy** Docker container images.

You can pull ECR from ECS, Fargate, EKS, On-premise.

* ECR lets you store **Docker** and **Open Container Initiative (OCI)** images and artifacts.
* You can control private register access via Register policy
* You can control private repo access via a Repo Policy
* You can scans images on push to identify software vulnerabilities.
* Private image replication allows you to have cross-account and cross-region images.
* With ECR you can create a **Pull Through Cache** to sync the contents of an upstream registry.
* ECR **encrypts** at rest repo images.
* ECR lifecycle allow you to manage automate the cleaning up container images
* You can sign images via AWS Signer to ensure images are from your trusted developers
* Tags can be set to Mutable or Immutable. Effects all!!! It's best practice. Prevents image tags from being overwritten. ImageTagAlreadyExistsException

ECR supports:

* Public registries
* Private Registries : only accessible to those within the AWS account
  * Control access via **Register Policy**
    * ecr:ReplicateImage
    * ecr:CreateRepository
    * ecr:BatchImportUpstreamImage
  * Control access via **Repo Policy**
    * ecr:DescribeImages
    * ecr:DescribeRepositories

To push to ECR you must first **remotely login using docker**. You need to have authorization token and have AWS credentials configure in your environment to get said token.

```bash
aws ecr get-login-password \
    --region <region> \
| docker login \
    --username AWS \
    --password-stdin <aws_account_id>.dkr.ecr.<region>.amazonaws.com

docker build -t my-image
docker tag my-image:latest <ecr_uri>:latest
docker push <ecr_uri>:latest
```

<figure><img src="../../../.gitbook/assets/image (9).png" alt=""><figcaption></figcaption></figure>

***

#### **AWS EKS (Elastic Kubernetes Service)**

1. **Control Plane Architecture**\
   AWS EKS runs a single-tenant Kubernetes control plane for each cluster. It is fully managed by AWS, and the control plane includes at least 2 API server nodes and 3 etcd nodes, distributed across 3 Availability Zones (AZs) for high availability. This architecture ensures that the control plane is resilient to AZ failures.
2. **Cannot Be Shared**\
   Each EKS cluster is isolated, meaning that you cannot share an EKS cluster across different AWS accounts or Kubernetes clusters. The control plane is dedicated to a single cluster, ensuring that the resources are only used by that cluster.

[https://docs.aws.amazon.com/eks/latest/userguide/eks-deployment-options.html](https://docs.aws.amazon.com/eks/latest/userguide/eks-deployment-options.html)

> **Info:** Not same as k8s. It has specifics too and AWS owned.

| **Feature**                            | **Amazon EC2 (EKS)**                                                                                                                                                                              | **AWS Fargate (EKS)**                                                                                                                                                                                  |
| -------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Good for High Resource Utilization** | Yes, EC2 instances are ideal for running high-resource workloads that require sustained utilization.                                                                                              | Not optimal. Fargate is designed for flexible resource allocation but may not be as cost-effective for consistently high-resource utilization due to serverless pricing.                               |
| **One-Time Tasks**                     | EC2 can handle one-time tasks by scaling instances up or down. However, you'll need to manage the EC2 instance lifecycle (start/stop).                                                            | Ideal for one-time or burst workloads. Fargate can spin up tasks as needed without managing the underlying infrastructure.                                                                             |
| **Scheduled Tasks**                    | EC2 instances can be scheduled to run at specific times, but require manual management of instances (starting, stopping). EC2 is good for scheduled workloads that need more predictable pricing. | Fargate supports scheduled tasks, and as a serverless service, you only pay for the actual resources used during the task execution, making it great for scheduled tasks with variable resource needs. |

***

#### **ECS vs EKS Comparison Table**

| **Amazon ECS**                                     | **Amazon EKS**                                               |
| -------------------------------------------------- | ------------------------------------------------------------ |
| AWS-specific container orchestration service       | Kubernetes-based container orchestration                     |
| Simplified container management with less overhead | Advanced container orchestration with Kubernetes flexibility |
| Lower cost                                         | Higher cost                                                  |
| Simpler to set up and use                          | More complex, requires Kubernetes expertise. But flexibly.   |
| No, one ECS cluster per account                    | Yes, supports managing multiple clusters                     |
| AWS owned. Not portable.                           | Open source. Portable                                        |
