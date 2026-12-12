# EC2 Auto Scaling

**Auto Scaling** in Amazon EC2 allows you to automatically scale the number of instances in your application up or down to meet changing traffic demands. It helps ensure that you have the right amount of compute capacity available at any time to meet the demands of your application, without over-provisioning or under-provisioning resources.

### **Auto Scaling Groups (ASG)**

An **Auto Scaling group** contains a collection of EC2 instances that are treated as a group for the purposes of automatic scaling and management.&#x20;

Automatic scaling can occur via:

* **Capacity Settings :** set the expected range of capacity
  * Manual Scaling
* **Health Check Replacements :** replaces instances if they are determined unhealthy.
  * EC2 or ELB health checks
* **Scaling Policies** : set complex rules to determine when to scale up or down
  * Simple Scaling
  * Step Scaling
  * Target Tracking Scaling
  * Predictive Scaling : Triggers scaling by **analyzing historical load data** to detect **daily** or **weekly** patterns in traffic flows.&#x20;
    * You need a forecast 24 hour CloudWatch data before you can create this.
    * Use the last 14 days of data to tweak the policy
    * Produces hourly forecast for capacity requirements for the next 48 hours
    * Update every 6 hours using the latest CloudWatch data.

> ASGs are used to scale EC2 instances. ECS/EKS with EC2 will work. Fargate _**does not use**_ ASGs.

#### **Capacity Settings (manual scaling)**:

* **Minimum Size**: The minimum number of instances that should always be running. If your Auto Scaling group goes below this number, Auto Scaling will automatically launch new instances.
* **Maximum Size**: The maximum number of instances that can be launched in the Auto Scaling group. If your scaling policies request more instances than this maximum, Auto Scaling will cap the scaling action.
* **Desired Capacity**: The number of instances that you want the Auto Scaling group to run. Auto Scaling will try to maintain this number of instances, scaling up or down based on the demand.

> ASG will always lunch instances to meet the minimum size capacity.

#### Health Check Replacements

Health check replacements is when an ASG replaces if the instance is considered unhealthy. If an instance fails the health check, it will be **terminated** and replaced automatically.

* **EC2 Health Check**: Checks the health status of the EC2 instance itself.
* **ELB Health Check**: Checks the health of the instance based on Elastic Load Balancer (ELB) health checks. ELB pings an HTTP endpoint at a specific path, port and status code.

#### ELB Integration

ELB can be attached to your ASG. For Classic LB you can directly associate but with ALB, NLB, GWLB are associated via their target groups. Main advantage is using ELB health checks.

```bash
aws autoscaling attach-load-balancer-target-groups \
--auto-scaling-group-name my-asg \
--target-group-arns ...
```

#### [**Dynamic Scaling Policy**](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)

Dynamic scaling policies are how much ASG should change capacity. Policies are triggered by based on CloudWatch Alarms.

* **Target Tracking**:
  * Automatically scales the capacity of your ASG based on a target metric value.
  * Example: If the target CPU utilization is set to 50%, Auto Scaling will adjust the number of instances to maintain the target CPU utilization at that value. ASGAverageCPUUtilization etc.
* **Step Scaling Policy**:
  * Change capacity in either direction by a certain amount at **different thresholds (steps)** when a CloudWatch Alram is repeatedly triggered.
* **Simple Scaling Policy**:
  * Simply change capacity in either direction by a certain amount when a CloudWatch Alarm is triggered.
  * Scale in and out different policies. You create an alarm for each policy.
  * **It' recommended to not use this. If you are using this use it with cooldown period.**
  * For example: If CPU utilization exceeds 80% for 5 minutes, increase the desired capacity by 1 instance.

> Target tracking policy will create 2 cloudwatch alarm where as simple and step scaling policy you have to create those alarms yourself (unless you're using the AWS Management Console)

Adjustment Types determine how capacity should change and is **only for Simple and Step scaling** policies:

* **ChangeInCapacity** : based on scaling adjustment
* **ExactCapacity** : to an exact number
* **PercentChangeInCapacity :** by a percentage

***

#### [**Termination Policies**](https://docs.aws.amazon.com/autoscaling/ec2/userguide/ec2-auto-scaling-termination-policies.html)

When an Auto Scaling group needs to **scale down** (reduce capacity), it has to determine which instance to terminate. The **termination policy** defines this.

> **You can create a custom termination policy by invoking o Lambda Function.**

Common termination policies include:

* `Default` – Terminate instances according to the default termination policy.

1. Determine whether any of the instances can be terminated to improve alignment with the specified [allocation strategy](https://docs.aws.amazon.com/autoscaling/ec2/userguide/allocation-strategies.html) for the Auto Scaling group. If no instances are identified for optimization, or there are multiple instances to choose from, the evaluation continues.
2.  Determine whether any of the instances use outdated configurations, prioritizing in this order:

    1. First, check for instances launched with a launch configuration.
    2. Then, check for instances launched using a different launch template instead of the current launch template.
    3. Finally, check for instances using the oldest version of the current launch template.

    If no instances with outdated configurations are found, or there are multiple instances to choose from, the evaluation continues.
3. Determine whether any of the instances are closest to the next billing hour. If multiple instances are equally close, choose one at random.

* `AllocationStrategy` – Terminate instances in the Auto Scaling group to align the remaining instances to the allocation strategy for the type of instance that is terminating (either a Spot Instance or an On-Demand Instance).&#x20;
* `OldestLaunchTemplate` – Terminate instances that have the oldest launch template. With this policy, instances that use the noncurrent launch template are terminated first, followed by instances that use the oldest version of the current launch template.
* `OldestLaunchConfiguration` – Terminate instances that have the oldest launch configuration. This policy is useful when you're updating a group and phasing out the instances from a previous configuration. With this policy, instances that use the noncurrent launch configuration are terminated first.
* `ClosestToNextInstanceHour` – Terminate instances that are closest to the next billing hour.&#x20;
* `NewestInstance` – Terminate the newest instance in the group. This policy is useful when you're testing a new launch configuration but don't want to keep it in production.
* `OldestInstance` – Terminate the oldest instance in the group. This option is useful when you're upgrading the instances in the Auto Scaling group to a new EC2 instance type.&#x20;
