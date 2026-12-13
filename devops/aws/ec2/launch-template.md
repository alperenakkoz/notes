# Launch Template

An **Amazon EC2 Launch Template** stores reusable, standardized instance configuration parameters (AMI, instance type, key pair, security groups, user data, networking, storage) so you can launch consistent instances without re-specifying every setting. See [Create a Launch Template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-template.html).

## Key Features

- **Standardized Configuration**: Captures AMI, instance type, key pair, security groups, IAM instance profile, user data, and block device mappings.
- **Versioning**: Supports multiple numbered versions (with `$Latest` and `$Default` aliases), making updates and rollbacks simple.
- **Auto Scaling Integration**: Required modern standard for **EC2 Auto Scaling groups** (replaces legacy Launch Configurations).
- **Mixed Purchase Options**: Supports **On-Demand** and **Spot** instances, as well as **EC2 Fleet**.
- **Advanced Parameters**: Supports Elastic IPs, placement groups, T2/T3 Unlimited credit specifications, and network interfaces.
