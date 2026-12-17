# EC2 Auto Scaling

**Amazon EC2 Auto Scaling** automatically scales the number of EC2 instances up or down to match traffic demand, ensuring availability without over- or under-provisioning.

> **Note:** Auto Scaling Groups (ASGs) scale **EC2 instances** (including ECS/EKS on EC2). **AWS Fargate does not use EC2 ASGs.**

---

## Auto Scaling Group (ASG) Core Concepts

An **Auto Scaling group** manages a logical collection of EC2 instances for automated scaling and health replacement.

### Capacity Settings

| Setting | Purpose |
| --- | --- |
| **Minimum Size** | Floor — minimum number of instances always kept running (ASG launches instances to maintain this). |
| **Desired Capacity** | Target number of instances the ASG actively maintains. |
| **Maximum Size** | Ceiling — upper bound on the number of instances the ASG can launch. |

### Health Checks & ELB Integration

When an instance fails a health check, the ASG terminates and replaces it automatically.

| Health Check Type | What It Monitors |
| --- | --- |
| **EC2 Health Check** *(default)* | EC2 system and instance status checks |
| **ELB Health Check** | Application-level health via Elastic Load Balancer probes (path, port, and HTTP status code) |

Attach an ELB to an ASG to distribute traffic and enable ELB health checks (CLB attaches directly; **ALB, NLB, and GWLB** attach via **Target Groups**):

```bash
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name my-asg \
  --target-group-arns arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/1234567890abcdef
```

---

## Scaling Approaches

| Approach | Trigger | Best Use Case |
| --- | --- | --- |
| **Manual Scaling** | Direct updates to min/desired/max capacity | One-off or static capacity changes |
| **Health Check Replacements** | Failed EC2 or ELB health check | Maintaining baseline availability |
| **Dynamic Scaling** | CloudWatch Alarms (Target Tracking, Step, Simple) | Reactive scaling for unpredictable load spikes |
| **Predictive Scaling** | Machine learning forecast from historical CloudWatch metrics | Proactive scaling for recurring daily/weekly traffic patterns |

---

## [Dynamic Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)

| Policy Type | How It Works | CloudWatch Alarms | Recommendation |
| --- | --- | --- | --- |
| **Target Tracking Scaling** | Automatically adjusts capacity to keep a metric near a target value (e.g., `ASGAverageCPUUtilization` at 50%) | Automatically creates and manages **2 alarms** (scale-out & scale-in) | **Recommended** default for most workloads |
| **Step Scaling** | Scales capacity in variable steps based on the magnitude of the alarm breach | User-managed (or created via Console) | Recommended when fine-grained step responses are needed |
| **Simple Scaling** | Adds/removes a fixed capacity on alarm trigger, then waits for a **cooldown period** | User-managed (or created via Console) | Legacy — AWS recommends Target Tracking or Step Scaling instead |

### Adjustment Types *(Simple & Step Scaling Only)*

| Adjustment Type | Behavior |
| --- | --- |
| `ChangeInCapacity` | Add or remove a specific number of instances |
| `ExactCapacity` | Set desired capacity to an exact number |
| `PercentChangeInCapacity` | Adjust capacity by a percentage |

---

## Predictive Scaling

Analyzes historical CloudWatch load data to detect daily and weekly traffic patterns and scale capacity proactively before load arrives:

- **Historical data**: Requires at least **24 hours** of CloudWatch data (uses up to the last **14 days** to refine forecasts).
- **Forecast window**: Generates hourly capacity forecasts for the next **48 hours**, refreshed every **6 hours**.

---

## Timing Controls: Cooldown vs. Instance Warm-Up

| Control | Applies To | Purpose |
| --- | --- | --- |
| **Default Cooldown** *(default: **300 seconds**)* | **Simple Scaling** | Prevents Simple Scaling from launching or terminating additional instances before previous scaling effects stabilize. |
| **Default Instance Warm-Up** | **Target Tracking** & **Step Scaling** | Tells the ASG how long newly launched instances take before contributing to CloudWatch metrics, avoiding premature scale-out. |

---

## Lifecycle & Deployment Features

### Lifecycle Hooks

Pause instances during launch or termination so you can run custom scripts, install software, drain connections, or ship logs before instances enter or leave service.

```text
Launch:      Pending ──► Pending:Wait (Hook) ──► InService
Termination: InService ──► Terminating:Wait (Hook) ──► Terminated
```

### Warm Pools

Maintain a pool of pre-initialized EC2 instances (in **`Stopped`**, **`Running`**, or **`Hibernated`** state) ready to attach rapidly during traffic spikes—ideal for applications with slow bootstrap/initialization times.

### Instance Refresh

Performs automated **rolling replacements** of instances in an ASG (e.g., when updating an AMI or Launch Template) while preserving a configurable minimum healthy percentage.

---

## [Termination Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-termination-policies.html)

Determine which instances the ASG terminates first when scaling in.

> **Tip:** You can also implement a **custom termination policy** using an **AWS Lambda** function.

### Default Termination Policy Order

1. Checks if terminating an instance improves alignment with the group's [allocation strategy](https://docs.aws.amazon.com/autoscaling/ec2/userguide/allocation-strategies.html).
2. Prioritizes instances with outdated configurations: **launch configuration** → **older launch template** → **older version of the current launch template**.
3. Picks the instance **closest to its next billing hour** (or random if tied).

### Built-In Termination Policies

| Policy | Instance Terminated First |
| --- | --- |
| **`Default`** | Evaluates allocation strategy → outdated launch config/template → closest to next billing hour |
| **`AllocationStrategy`** | Aligns remaining instances with the configured Spot/On-Demand allocation strategy |
| **`OldestLaunchTemplate`** | Non-current or oldest launch template version |
| **`OldestLaunchConfiguration`** | Oldest launch configuration |
| **`ClosestToNextInstanceHour`** | Closest to its next billing hour |
| **`NewestInstance`** | Most recently launched instance (useful when testing new templates) |
| **`OldestInstance`** | Oldest running instance (useful when cycling to a newer instance type) |

---

## Amazon EC2 Auto Scaling vs. AWS Auto Scaling

| Feature | Amazon EC2 Auto Scaling | AWS Auto Scaling |
| --- | --- | --- |
| **Scope** | **EC2 Auto Scaling Groups** only | Unified scaling plans across **multiple AWS services** simultaneously |
| **Supported Resources** | EC2 instances | **EC2 ASGs**, **EC2 Spot Fleets**, **Amazon ECS** tasks, **DynamoDB** tables/GSIs, **Amazon Aurora** Replicas |
| **Optimization Goal** | Maintain EC2 capacity and health | Optimize across resources for **availability**, **cost**, or a **balance of both** |
