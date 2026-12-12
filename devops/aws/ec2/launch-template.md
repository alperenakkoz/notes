# Launch template

A **Launch Template** in AWS is a resource in **Amazon EC2** that helps you define the configuration for instances you want to launch. It provides a reusable and standardized way to configure and launch EC2 instances with specific settings, such as instance type, AMI (Amazon Machine Image), network settings, security groups, and more.

#### **Key Features of Launch Templates**:

1. **Standardized Configuration**:
   * A launch template contains all the configuration details needed to launch an EC2 instance, making it easier to ensure consistency across multiple instances.
   * It includes parameters like **AMI**, **instance type**, **key pair**, **security groups**, **user data**, and more.
2. **Versioning**:
   * Each launch template can have multiple **versions**, which means you can have different configurations for the same template over time.
   * For example, you might have one version for a specific AMI, another for a different instance type, and so on. This allows you to easily roll back to a previous version if needed.
3. **Simplifies Instance Launching**:
   * Instead of manually specifying instance configurations every time you launch an EC2 instance, you can use a launch template to automatically fill in the parameters, making it faster and less error-prone.
4. **Compatibility with Auto Scaling**:
   * Launch templates are essential for use with **EC2 Auto Scaling** groups. They allow you to specify the configuration for instances in the auto scaling group, ensuring that all instances launched as part of the group follow the same configuration.
5. **Supports Spot Instances**:
   * You can use a launch template to configure and launch **Spot Instances**, ensuring that you can use your desired instance configuration while taking advantage of the cost savings offered by spot pricing.
6. **Dynamic Settings**:
   * Launch templates allow you to specify some dynamic parameters, such as **Elastic IPs**, **placement group**, or even **block device mappings**.
7. **Integration with EC2 Fleet and On-Demand Instances**:
   * Launch templates are useful when managing large fleets of EC2 instances. You can specify configurations for both **On-Demand Instances** and **Spot Instances** within the same template.

[https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-template.html](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-template.html)
