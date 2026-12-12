# AWS ECS

#### **AWS ECS (Elastic Container Service)**

ECS EC2 is a container orchestration service to run containers across a multiple EC2 machines managed in a cluster.

* **Task**: Launches containers defined in Task Definition. Tasks do not remain running once workload is complete.
* **Service** : Ensures tasks remain eg. web app.
* **Container Agent**: Binary on each EC2 instance which monitors, start and stops tasks.
* **ECS Controller / Scheduler** : Responsible for scheduling the deployment and placement of your containers, replace unhealthy containers. You can create your own schedulers or use third-party schedulers.
* **ECS Anywhere :** ECS Anywhere extends the capabilities of ECS to on-premises environments, enabling you to run containers on your own hardware or in third-party cloud environments.
* **Task Definition:** In ECS, a task definition is a blueprint for running containers. It defines the container image to use, CPU and memory requirements, networking configurations, and more. A JSON file that defines the configuration (up to 10) containers you want to run.
*   **ECS Execution Role** is the role used to prepare or manage the container.

    Common permissions;

    * Access to Secrets Manager or SSM Parameter Store
    * Access to download private image from ECR
    * Full access to Cloudwatch Logs
* **ECS Task Role**: Task Role is the role that is used by the **running** compute of the container.\
  Common Permissions;
  * Access to SSM Messages for ECS Exec
  * Cloudwatch Logs Full access so container can log
  * XRay Daemon Write Access so Xray can be used for tracability.
* **Capacity Providers**: manage the **scaling of infrastructure** for tasks in your clusters.&#x20;
  * **Each cluster can have one or more capacity providers and optional capacity provider strategy.**
  * You actually creating an ASG and associate that with your custom capacity provider. You then attach the custom capacity provider to ECS EC2
  * Cluster or Service/Task level

***

#### Fargate

ECS Fargate is serverless orchestration container service. AWS manages the underlying server, so you don't have to scale or upgrade the EC2 server.

* You can create empty ECS cluster and then launch Tasks as Fargate.
* You **no longer have to provision, configure and scale cluster** of EC2 instances to run containers.
* You're charged for at least a minute then by the second
* You pay based on duration and consumption
* Fargate must use **awslogs** networking mode, and will have an ENI in the VPC per task group.
* When using ELB to point to Fargate, **you have to use IP addresses** since Fargate tasks do not have a hostname.
* In your Fargate Task Definition, you define the memory and vCPU. You will then add your containers and allocate the memory and vCPU required for each.
* When you run the task, you can choose what VPC and subnet it will run in
* Apply a **Security Group** to a Task
* Apply an **IAM role** to the Task
* Fargate has two predefined capacity providers FARGATE and FATEGATE SPOT or you can create your own custom capacity provider. Cluster or Service/Task level

{% hint style="info" %}
You can apply SG and IAM roles for both ECS and Fargate Tasks and Services
{% endhint %}

***

#### **ECS Task Lifecycle**

<figure><img src="../../../.gitbook/assets/image.png" alt=""><figcaption></figcaption></figure>

***

#### **Task Definition JSON File**

* Family : a way of group similar task definitions ( it's how versioning works)
* Execution Role : the role used to prepare or manage the container
* Task Role : the role that is used by the running compute of container.
* Network Mode
  * Host : most basic mode, connect directly to the host machine
  * Bridge : isolate between containers but they can still commute with each other
  * AWSVPC : creates an ENI in your VPC with a private IP address
    * **Fargate can only use AWSVPC mode**
  * None : disable networking
* CPU and Memory
* Requires compatibilities : EC2, FARGATE, EXTERNAL
* **Container definition**: Defines the connection of containers to be provisioned on the compute.
  * Name: name of container
  * Image: a URI to container image
  * Essential: There always has to be one essential container, if this container fails all containers fail.
  * Health Check: Performs a healthcheck
  * Port Mappings: map the guest to host ports
    * Bridge mode: Container (guest) port maps to hosts different port.
    * Host Mode: Directly maps to same host's port. The guest and host will be the same. No need to define hostPort.
    * AWSVPC: Gives the container its own network interface (ENI) with a direct public IP. The guest and host port will be the same. No need to define hostPort.
  * Log configuration : Write Logs to AWS CloudWatch
  * Environment: Env vars you want to set for your container
  * Secrets: secrets pulled from Secret Manager or SSM parameter store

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

***

#### **ECS Exec**

Allows you to directly interact with containers without needing to first interact with the host contrainer OS, open inbound ports or manage SSH keys.

{% hint style="info" %}
Both works in Fargate and ECS EC2 containers
{% endhint %}

* ECS Exec commands run as root
* ECS Exec commands cannot be executed via Management Console. You must use a terminal
* ECS Exec session has an idle timeout 20 minutes
* **ECS Exec must be turned on at the launch of a task.**
* In your task definition to avoid Zombie SSM Agent children, set initProcessEnabled for Linux

**Prerequisites:**

* AWS CLI installed
* Session Manager Plugin installed
* The task role must have **permissions**
  * ssmmessages:CreateControlChannel
  * ssmmessages:CreateDataChannel
  * ssmmessages:OpenControlChannel
  * ssmmessages:OpenDataChannel
* You must meet version requirements for ECS and Fargate

***

#### Log Configuration

When configuring your containers in your Task Definition you can set a log driver. A log driver tells where the container should log. Default one is **awslogs,** it will log to Cloudwatch Logs.

Awslogs by default is blocking and you may want to configure it for nonblock or use AWS FireLens.

**AWS FireLens** works with either fluent bit or fluentd. That run as a sidecar container in the same ECS task. FireLens is used to avoid backpressure.

There are other third-party log drivers you can use:

ECS EC2 log support;

* awslogs
* fluentd
* gelf
* json-file
* journald
* logentries
* syslog
* splunk
* awsfirelens

Fargate log;

* awslogs
* splunk
* awsfirelens

***

#### ECS Service Connect

Makes it easy to setup a service mesh for service-to-service communication. Service Connect is an evolution of App Mesh, abstracting a lot of the configuration between App Mesh, Cloud Map and ELB.

Service Connect will deploy a sidecar proxy container eg. Envoy

You can use the **service discovery name** to easily talk to other services. eg. Instead of giving IP you can reference it like wordpress.local etc.

Features:

* Service Discovery
* Consistent approach to handle service-to-service communications
* Encrypts data in transit between service using TLS
* Telemetry data in the ECS Console and CloudWatch
* Traffic health checks
* Automatic Retries
* Rolling Deployments

When you create your cluster you'll define a ServiceConnectDefaults. This creates a [**CloudMap Namespace**](https://docs.aws.amazon.com/cloud-map/latest/dg/working-with-namespaces.html)**.** When you create your service you configure it for Service Connect providing the **namespace, its discover name** and **port name** (actually the container name goes there)

***

#### **ECS Optimized AMI**

ECS Optimized AMIs are preconfigured with the requirements and recommendations to run your container workloads.

{% hint style="info" %}
When you launch EC2 instance via ECS EC2 management console it will automatically use an optimized AMI **by default**
{% endhint %}

**Features:**

* Comes with Docker installed
* Comes with ECS Container Agent installed
* OS-level optimized for containers
* There is a variant of ECS optimized with GPUs

To change the AMI (if you needed for GPU variant) would be adjusted in the launch template.

***

#### **ECS Optimized Bottlerocket AMI**

BottleRocket is a Linux-based open-source operation system that is purpose-built by AWS for running containers on Virtual Machines or bare metal hosts.

* Doesn't include a package manager
* Software can only be run as containers
* Updates are both applied and can be rolled back in a single step, which reduces the likehood of update errors.

Doesn't support the following:

* ECS Anywhere
* Service Connect
* Amazon EFS in encrypted mode and awsvpc network mode

***

#### Registering ECS EC2 Instances to Cluster

To add an ECS EC2 instance to a cluster you have to set this using **userdata**

```toml
## userdata.toml
[settings.ecs]
cluster = "my-cluster-name"
```

***

#### **ECS Anywhere**

Allows you to register external VMs residing from your on-premise network to your ECS Cluster.

* Costs per hour for each managed ECS Anywhere on-premises instance.
* You can register an external instance to a single cluster.
* External instances require an IAM role that allows them to communicate with AWS APIs.[ IAM anywhere role](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html)
* ECS Exec is supported on external instances
* awsvpc network isn't supported
* Service Load Balancing isn't supported
* Service Discovery  isn't supported
* ECS Capacity Providers  aren't supported
* Uses the launch type EXTERNAL
* SELinux isn't supported
* EFS volumes aren't supported
* You can run on Windows but you need a Windows License

To install you need to:

* Create SSM activation pair
* Download the install script to your machine
* run the install script

```bash
# Create a Systems Manager activation pair
aws ssm create-activation --iam-role ecsAnywhereRole | tee ssm-activation.json

# Download Install Script
curl --proto "https" -o "/tmp/ecs-anywhere-install.sh" \
  "https://amazon-ecs-agent.s3.amazonaws.com/ecs-anywhere-install-latest.sh"

# Run the Install Script
sudo bash /tmp/ecs-anywhere-install.sh \
  --region $REGION \
  --cluster $CLUSTER_NAME \
  --activation-id $ACTIVATION_ID \
  --activation-code $ACTIVATION_CODE

```

The install scripts runs and starts the ECS service which you can manage via systemctl

```bash
sudo systemctl start ecs.service
```
