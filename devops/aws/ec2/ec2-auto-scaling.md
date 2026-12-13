# EC2 Auto Scaling

**Amazon EC2 Auto Scaling** automatically scales the number of EC2 instances up or down to match traffic demand, ensuring availability without over- or under-provisioning.

## Auto Scaling Groups (ASG)

An **Auto Scaling group** manages a logical collection of EC2 instances for automated scaling and health replacement.

> **Info:** ASGs scale EC2 instances (including ECS/EKS on EC2). **AWS Fargate does not use EC2 ASGs.**

Scaling triggers include:

- **Manual Scaling**: Adjusting capacity settings directly.
- **Health Check Replacements**: Automatically terminating and replacing unhealthy instances.
- **Dynamic Scaling Policies**: Simple, Step, and Target Tracking scaling.
- **Predictive Scaling**: Analyzes historical CloudWatch load data to detect daily/weekly patterns and scale proactively:
  - Requires at least **24 hours** of historical CloudWatch data (uses up to the last **14 days** to refine forecasts).
  - Generates hourly capacity forecasts for the next **48 hours**, refreshed every **6 hours**.

### Capacity Settings

- **Minimum Size**: Minimum number of instances always kept running (ASG automatically launches instances to maintain this floor).
- **Maximum Size**: Upper bound on the number of instances the ASG can launch.
- **Desired Capacity**: Target number of instances the ASG actively maintains.

### Health Check Replacements

When an instance fails a health check, the ASG terminates and replaces it automatically:

- **EC2 Health Check** *(default)*: Monitors EC2 system and instance status checks.
- **ELB Health Check**: Monitors application-level health via Elastic Load Balancer probes (path, port, and status code).

### ELB Integration

Attach an ELB to an ASG to distribute traffic and enable ELB health checks (CLB attaches directly; ALB, NLB, and GWLB attach via **Target Groups**):

```bash
aws autoscaling attach-load-balancer-target-groups \
  --auto-scaling-group-name my-asg \
  --target-group-arns arn:aws:elasticloadbalancing:us-east-1:123456789012:targetgroup/my-tg/1234567890abcdef
```

## [Dynamic Scaling Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)

Triggered by **CloudWatch Alarms** to adjust ASG capacity:

- **Target Tracking Scaling**: Automatically adjusts capacity to keep a metric near a target value (e.g., maintain `ASGAverageCPUUtilization` at 50%). Automatically creates 2 CloudWatch alarms (scale-out and scale-in).
- **Step Scaling Policy**: Scales capacity in variable steps depending on the size of the alarm breach.
- **Simple Scaling Policy**: Adds or removes a fixed capacity when an alarm triggers, then waits for a **cooldown period**. *(AWS recommends Target Tracking or Step Scaling over Simple Scaling.)*

> **Info:** Target Tracking automatically manages its 2 CloudWatch alarms; for Simple and Step Scaling, you create alarms yourself (unless configured through the AWS Console).

**Adjustment Types** *(Simple and Step Scaling only)*:

- `ChangeInCapacity`: Add/remove a specific number of instances.
- `ExactCapacity`: Set desired capacity to an exact number.
- `PercentChangeInCapacity`: Adjust capacity by a percentage.

## [Termination Policies](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-termination-policies.html)

Determine which instances the ASG terminates first when scaling in.

> **Info:** You can also implement a **custom termination policy** using an AWS Lambda function.

- **`Default`**:
  1. Checks if terminating an instance improves alignment with the group's [allocation strategy](https://docs.aws.amazon.com/autoscaling/ec2/userguide/allocation-strategies.html).
  2. Prioritizes instances with outdated configurations: launch configuration → older launch template → older version of the current launch template.
  3. Picks the instance closest to its next billing hour (or random if tied).
- **`AllocationStrategy`**: Aligns remaining instances with the configured Spot/On-Demand allocation strategy.
- **`OldestLaunchTemplate`**: Terminates instances using non-current or oldest launch template versions first.
- **`OldestLaunchConfiguration`**: Terminates instances using the oldest launch configuration first.
- **`ClosestToNextInstanceHour`**: Terminates instances closest to the next billing hour.
- **`NewestInstance`**: Terminates the most recently launched instance (useful when testing new templates).
- **`OldestInstance`**: Terminates the oldest instance first (useful when cycling to a newer instance type).

## Additional Scaling Features (SAA-C03)

- **Default Cooldown & Instance Warm-up**: Cooldown (default **300 seconds**) prevents Simple Scaling from launching/terminating again before metrics stabilize; **Default Instance Warm-up** tells Target Tracking/Step Scaling how long newly launched instances take before contributing to metrics.
- **Warm Pools**: Maintain a pool of pre-initialized EC2 instances (in `Stopped`, `Running`, or `Hibernated` state) ready to attach rapidly during traffic spikes—great for applications with slow bootstrap/initialization times.
- **Instance Refresh**: Performs automated rolling replacements of instances in an ASG (e.g., when updating an AMI or Launch Template) while preserving a minimum healthy percentage.
- **Lifecycle Hooks**: Pause instances during launch (`Pending:Wait`) or termination (`Terminating:Wait`) to run custom scripts, install software, or drain connections/ship logs before entering or leaving service.
- **AWS Auto Scaling vs. Amazon EC2 Auto Scaling**: **Amazon EC2 Auto Scaling** manages EC2 Auto Scaling Groups specifically, whereas **AWS Auto Scaling** provides unified scaling plans across multiple AWS resources simultaneously (**EC2 ASGs**, **EC2 Spot Fleets**, **Amazon ECS** tasks, **DynamoDB** tables/GSIs, and **Amazon Aurora** Replicas) to optimize for availability, cost, or a balance of both.
