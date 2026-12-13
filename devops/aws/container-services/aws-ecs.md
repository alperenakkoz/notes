# Amazon ECS (Elastic Container Service)

**Amazon ECS** is a fully managed container orchestration service for deploying, managing, and scaling containerized applications on **Amazon EC2**, **AWS Fargate**, or on-premises (**ECS Anywhere**).

## Core Concepts

* **Task**: A running instantiation of a Task Definition (one or more containers). Standalone tasks stop once their workload completes.
* **Service**: Maintains a desired number of long-running tasks (e.g., web apps), integrates with load balancers, and replaces unhealthy tasks automatically.
* **ECS Container Agent**: Runs on each EC2 container instance to register the host with the cluster and start/stop tasks.
* **ECS Scheduler**: Places tasks onto cluster capacity and replaces unhealthy containers.
* **Task Definition**: A JSON blueprint defining up to 10 containers, including images, CPU/memory, networking, logging, and IAM roles.
* **ECS Task Execution Role**: IAM role assumed by the ECS agent/Fargate infrastructure to pull private **ECR** images, fetch secrets from **Secrets Manager** / **SSM Parameter Store**, and push logs to **CloudWatch Logs**.
* **ECS Task Role**: IAM role assumed by the **application code running inside the container** (e.g., accessing S3, DynamoDB, SSM Messages for ECS Exec, or AWS X-Ray).
* **Capacity Providers**: Manage infrastructure scaling for cluster tasks (e.g., linking an EC2 Auto Scaling Group to an ECS cluster, or using `FARGATE` and `FARGATE_SPOT`).

---

## AWS Fargate

**AWS Fargate** is a serverless compute engine for ECS (and EKS)—AWS manages the underlying servers so you never provision, patch, or scale EC2 instances.

* Billed per second (1-minute minimum) based on vCPU and memory allocated to the task.
* Requires **`awsvpc`** network mode, giving each task its own Elastic Network Interface (ENI) and private IP in your VPC.
* Load balancers must use **IP target type** (`ip`) for Fargate tasks.
* Supports two built-in capacity providers: **`FARGATE`** and **`FARGATE_SPOT`**.

> **Info:** Security Groups and IAM Task Roles can be assigned directly to both ECS EC2 (with `awsvpc`) and Fargate tasks/services.

---

## ECS Task Lifecycle

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

---

## Task Definition JSON

Key fields in a Task Definition:

* **`family`**: Groups revisions (versions) of a task definition.
* **`executionRoleArn` / `taskRoleArn`**: Infrastructure role vs. application runtime role.
* **`networkMode`**:
  * `awsvpc`: Dedicated ENI and private IP per task (optional public IP in public subnets). **Required for Fargate.** Host and container ports match.
  * `bridge`: Docker default bridge network on EC2; maps container ports to host ports.
  * `host`: Containers share the EC2 host network directly.
  * `none`: Disables external networking.
* **`requiresCompatibilities`**: `EC2`, `FARGATE`, or `EXTERNAL`.
* **`containerDefinitions`**: Container `name`, `image`, `essential` (at least one required; if an essential container exits, the entire task stops), `healthCheck`, `portMappings`, `environment`, `secrets`, and `logConfiguration`.

```json
{
  "family": "my-app-task-definition",
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "512",
  "memory": "1024",
  "executionRoleArn": "arn:aws:iam::123456789012:role/ecsTaskExecutionRole",
  "taskRoleArn": "arn:aws:iam::123456789012:role/ecsAppTaskRole",
  "containerDefinitions": [
    {
      "name": "my-app-container",
      "image": "123456789012.dkr.ecr.us-east-1.amazonaws.com/my-app:latest",
      "essential": true,
      "portMappings": [
        {
          "containerPort": 8080,
          "protocol": "tcp"
        }
      ],
      "healthCheck": {
        "command": [
          "CMD-SHELL",
          "curl -f http://localhost:8080/health || exit 1"
        ],
        "interval": 30,
        "timeout": 5,
        "retries": 3,
        "startPeriod": 15
      },
      "environment": [
        { "name": "ENVIRONMENT", "value": "production" },
        { "name": "LOG_LEVEL", "value": "info" }
      ],
      "secrets": [
        {
          "name": "DB_PASSWORD",
          "valueFrom": "arn:aws:ssm:us-east-1:123456789012:parameter/my-db-password"
        },
        {
          "name": "API_KEY",
          "valueFrom": "arn:aws:secretsmanager:us-east-1:123456789012:secret:myApiKeySecret-abc123"
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "/ecs/my-app",
          "awslogs-region": "us-east-1",
          "awslogs-stream-prefix": "ecs"
        }
      }
    }
  ]
}
```

---

## ECS Exec

**ECS Exec** lets you run interactive commands directly inside running containers (both **EC2** and **Fargate**) via AWS Systems Manager without opening inbound ports or managing SSH keys.

* Must be enabled when the task/service is launched (`--enable-execute-command`).
* Commands run via the AWS CLI (not the Management Console) with a 20-minute idle timeout.
* Set `initProcessEnabled: true` in Linux parameters to prevent zombie SSM agent child processes.

**Prerequisites:**
* AWS CLI and **Session Manager Plugin** installed locally.
* Task Role permissions: `ssmmessages:CreateControlChannel`, `ssmmessages:CreateDataChannel`, `ssmmessages:OpenControlChannel`, `ssmmessages:OpenDataChannel`.

---

## Log Configuration

* **`awslogs`** (default): Sends container logs to **Amazon CloudWatch Logs** (configure `mode: non-blocking` to avoid blocking container output on log backpressure).
* **AWS FireLens**: Runs a **Fluent Bit** or **Fluentd** sidecar container to route logs to CloudWatch, OpenSearch, S3, Datadog, Splunk, etc., while avoiding backpressure.
* **EC2 supported drivers**: `awslogs`, `awsfirelens`, `fluentd`, `gelf`, `json-file`, `journald`, `syslog`, `splunk`.
* **Fargate supported drivers**: `awslogs`, `awsfirelens`, `splunk`.

---

## ECS Service Connect

**ECS Service Connect** provides built-in service discovery and service-mesh-style communication between ECS services using an Envoy proxy sidecar (simplifying **AWS Cloud Map** and load balancer configuration).

* **Features**: Friendly DNS discovery names (e.g., `wordpress.local`), TLS encryption in transit, automatic retries, health checks, and CloudWatch/ECS console telemetry.
* **Setup**: Define `serviceConnectDefaults` (creates a [Cloud Map Namespace](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-namespaces.html)) on the cluster, then configure the service with the namespace, discovery name, and `portName` (matching the named port in `portMappings`).

---

## ECS-Optimized AMIs & Bottlerocket

### ECS-Optimized AMI

Preconfigured with Docker, the ECS Container Agent, and container-tuned OS settings (GPU variants are also available via Launch Templates).

To register an Amazon Linux ECS-optimized EC2 instance to a cluster via User Data:

```bash
#!/bin/bash
echo "ECS_CLUSTER=my-cluster-name" >> /etc/ecs/ecs.config
```

### Bottlerocket AMI

**Bottlerocket** is an open-source, Linux-based OS purpose-built by AWS for running containers.

* Minimal attack surface: no package manager, no SSH server by default, and workloads run strictly as containers.
* Atomic, single-step OS updates with automatic rollback on failure.

Registering a Bottlerocket instance to a cluster via TOML User Data:

```toml
[settings.ecs]
cluster = "my-cluster-name"
```

---

## ECS Anywhere

**ECS Anywhere** lets you register external/on-premises VMs or bare-metal servers to an ECS cluster using the `EXTERNAL` launch type (billed per managed instance-hour).

* Uses **AWS Systems Manager (SSM)** hybrid activations and an IAM role to authenticate with AWS APIs.
* **Supported**: ECS Exec, Linux and Windows hosts (BYOL for Windows).
* **Not supported**: `awsvpc` network mode, ECS Service Load Balancing, Service Discovery, ECS Capacity Providers, Amazon EFS volumes, and SELinux.

Installation steps:

```bash
# 1. Create a Systems Manager hybrid activation
aws ssm create-activation --iam-role ecsAnywhereRole | tee ssm-activation.json

# 2. Download the ECS Anywhere install script
curl --proto "https" -o "/tmp/ecs-anywhere-install.sh" \
  "https://amazon-ecs-agent.s3.amazonaws.com/ecs-anywhere-install-latest.sh"

# 3. Run the installer
sudo bash /tmp/ecs-anywhere-install.sh \
  --region $REGION \
  --cluster $CLUSTER_NAME \
  --activation-id $ACTIVATION_ID \
  --activation-code $ACTIVATION_CODE

# Manage the ECS service via systemd
sudo systemctl start ecs.service
```
