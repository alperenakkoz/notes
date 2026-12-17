# Amazon ECS (Elastic Container Service)

**Amazon ECS** is a fully managed container orchestration service for deploying, managing, and scaling containerized applications on **Amazon EC2**, **AWS Fargate**, or on-premises (**ECS Anywhere**).

```text
ECS Cluster
 ├── Capacity Providers (EC2 ASG | FARGATE | FARGATE_SPOT | EXTERNAL)
 ├── Services (desired count, load balancing, self-healing)
 └── Tasks (running instances of a Task Definition)
      └── Containers (up to 10 per Task Definition)
```

---

## Core Architecture & Concepts

### Control Plane & Capacity Components

* **ECS Scheduler**: Places tasks onto cluster capacity and replaces unhealthy containers.
* **ECS Container Agent**: Runs on each EC2 container instance to register the host with the cluster and start/stop tasks.
* **Capacity Providers**: Manage infrastructure scaling for cluster tasks (e.g., linking an EC2 Auto Scaling Group to an ECS cluster, or using `FARGATE` and `FARGATE_SPOT`).

### Workload Building Blocks: Task Definition vs. Task vs. Service

| Concept | Role | Lifecycle & Behavior |
| --- | --- | --- |
| **Task Definition** | JSON blueprint for your application | Defines up to **10 containers**, including images, CPU/memory, networking, logging, and IAM roles. Versioned by `family`. |
| **Task** | Running instantiation of a Task Definition | Runs one or more containers. Standalone tasks stop once their workload completes. |
| **Service** | Long-running task manager | Maintains a desired number of tasks (e.g., web apps), integrates with load balancers, and replaces unhealthy tasks automatically. |

### IAM Roles: Task Execution Role vs. Task Role

| Role | Field in Task Definition | Assumed By | Purpose & Example Permissions |
| --- | --- | --- | --- |
| **ECS Task Execution Role** | `executionRoleArn` | ECS Container Agent / Fargate infrastructure | Pull private **ECR** images, fetch secrets from **Secrets Manager** / **SSM Parameter Store**, and push logs to **CloudWatch Logs**. |
| **ECS Task Role** | `taskRoleArn` | Application code inside the container | Access AWS services at runtime (e.g., **S3**, **DynamoDB**, **SSM Messages** for ECS Exec, or **AWS X-Ray**). |

---

## Launch Types & Compute Options

| Feature | Amazon EC2 | AWS Fargate | ECS Anywhere (`EXTERNAL`) |
| --- | --- | --- | --- |
| **Infrastructure Management** | You manage EC2 instances, OS patching, and scaling | Serverless—AWS manages underlying compute | You manage on-premises VMs or bare-metal servers |
| **Billing Model** | Underlying EC2 instance pricing | Per second (1-minute minimum) for allocated vCPU and memory | Per managed instance-hour |
| **Network Modes** | `awsvpc`, `bridge`, `host`, `none` | **`awsvpc` only** | `bridge`, `host`, `none` (`awsvpc` not supported) |
| **Capacity Providers** | EC2 Auto Scaling Groups | `FARGATE`, `FARGATE_SPOT` | Not supported |
| **ECS Exec** | Supported | Supported | Supported |

### AWS Fargate

**AWS Fargate** is a serverless compute engine for ECS (and EKS)—AWS manages the underlying servers so you never provision, patch, or scale EC2 instances.

* Billed per second (1-minute minimum) based on vCPU and memory allocated to the task.
* Requires **`awsvpc`** network mode, giving each task its own Elastic Network Interface (ENI) and private IP in your VPC.
* Load balancers must use **IP target type** (`ip`) for Fargate tasks.
* Supports two built-in capacity providers: **`FARGATE`** and **`FARGATE_SPOT`**.

> **Note:** Security Groups and IAM Task Roles can be assigned directly to both ECS EC2 (with `awsvpc`) and Fargate tasks/services.

### EC2 Host AMIs: ECS-Optimized AMI vs. Bottlerocket AMI

| Feature | ECS-Optimized AMI | Bottlerocket AMI |
| --- | --- | --- |
| **OS Base** | Amazon Linux (with GPU variants available via Launch Templates) | Open-source, minimal Linux OS purpose-built by AWS for containers |
| **Preinstalled Tooling** | Docker, ECS Container Agent, container-tuned OS settings | Minimal attack surface: no package manager, no SSH server by default; workloads run strictly as containers |
| **Updates** | Standard OS package updates | Atomic, single-step OS updates with automatic rollback on failure |
| **Cluster Registration** | Shell script in EC2 User Data (`/etc/ecs/ecs.config`) | TOML configuration in EC2 User Data (`[settings.ecs]`) |

Registering an **ECS-Optimized AMI** instance via User Data:

```bash
#!/bin/bash
echo "ECS_CLUSTER=my-cluster-name" >> /etc/ecs/ecs.config
```

Registering a **Bottlerocket** instance via TOML User Data:

```toml
[settings.ecs]
cluster = "my-cluster-name"
```

### ECS Anywhere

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

---

## ECS Task Lifecycle

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

---

## Task Definitions & Networking

### Key Task Definition Fields

* **`family`**: Groups revisions (versions) of a task definition.
* **`executionRoleArn` / `taskRoleArn`**: Infrastructure role vs. application runtime role.
* **`requiresCompatibilities`**: `EC2`, `FARGATE`, or `EXTERNAL`.
* **`containerDefinitions`**: Container `name`, `image`, `essential` (at least one required; if an essential container exits, the entire task stops), `healthCheck`, `portMappings`, `environment`, `secrets`, and `logConfiguration`.

### Network Modes Compared

| Network Mode | Behavior | Key Details |
| --- | --- | --- |
| **`awsvpc`** | Dedicated ENI and private IP per task (optional public IP in public subnets) | **Required for Fargate.** Host and container ports match. Supports per-task Security Groups. |
| **`bridge`** | Docker default bridge network on EC2 | Maps container ports to EC2 host ports. |
| **`host`** | Containers share the EC2 host network directly | Bypasses Docker virtual networking; no port remapping. |
| **`none`** | Disables external networking | Containers have no external network connectivity. |

### Example Task Definition JSON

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

## Service-to-Service Networking: ECS Service Connect

**ECS Service Connect** provides built-in service discovery and service-mesh-style communication between ECS services using an Envoy proxy sidecar (simplifying **AWS Cloud Map** and load balancer configuration).

* **Features**: Friendly DNS discovery names (e.g., `wordpress.local`), TLS encryption in transit, automatic retries, health checks, and CloudWatch/ECS console telemetry.
* **Setup**: Define `serviceConnectDefaults` (creates a [Cloud Map Namespace](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-namespaces.html)) on the cluster, then configure the service with the namespace, discovery name, and `portName` (matching the named port in `portMappings`).

---

## Operations, Debugging & Logging

### ECS Exec

**ECS Exec** lets you run interactive commands directly inside running containers (both **EC2** and **Fargate**) via AWS Systems Manager without opening inbound ports or managing SSH keys.

* Must be enabled when the task/service is launched (`--enable-execute-command`).
* Commands run via the AWS CLI (not the Management Console) with a **20-minute idle timeout**.
* Set `initProcessEnabled: true` in Linux parameters to prevent zombie SSM agent child processes.

**Prerequisites:**
* AWS CLI and **Session Manager Plugin** installed locally.
* **Task Role** permissions: `ssmmessages:CreateControlChannel`, `ssmmessages:CreateDataChannel`, `ssmmessages:OpenControlChannel`, `ssmmessages:OpenDataChannel`.

### Log Configuration & Supported Drivers

| Log Router / Driver | How It Works | Destinations & Notes |
| --- | --- | --- |
| **`awslogs`** *(default)* | Sends container logs directly to Amazon CloudWatch Logs | Configure `mode: non-blocking` to avoid blocking container output on log backpressure. |
| **AWS FireLens** (`awsfirelens`) | Runs a **Fluent Bit** or **Fluentd** sidecar container | Routes logs to CloudWatch, OpenSearch, S3, Datadog, Splunk, etc., while avoiding backpressure. |

**Supported Log Drivers by Launch Type:**

| Launch Type | Supported Log Drivers |
| --- | --- |
| **Amazon EC2** | `awslogs`, `awsfirelens`, `fluentd`, `gelf`, `json-file`, `journald`, `syslog`, `splunk` |
| **AWS Fargate** | `awslogs`, `awsfirelens`, `splunk` |
