# Launch Template

An **Amazon EC2 Launch Template** stores reusable, standardized instance configuration parameters (AMI, instance type, key pair, security groups, IAM instance profile, user data, networking, and storage) so you can launch consistent instances without re-specifying every setting. See [Create a Launch Template](https://docs.aws.amazon.com/autoscaling/ec2/userguide/create-launch-template.html).

## Launch Templates vs. Launch Configurations *(Legacy)*

| Feature | Launch Template *(Recommended)* | Launch Configuration *(Legacy)* |
| --- | --- | --- |
| **Status** | Required modern standard for EC2 Auto Scaling | Legacy (deprecated in favor of Launch Templates) |
| **Versioning** | Supports multiple numbered versions (`$Latest` and `$Default` aliases) for easy updates and rollbacks | Immutable; no versioning (must create a new configuration for every change) |
| **Mixed Purchase Options** | Supports **On-Demand** + **Spot** mixed instances policies and **EC2 Fleet** | Single purchase option only |
| **Advanced Parameters** | Supports Elastic IPs, placement groups, T2/T3 Unlimited credit specs, and network interfaces | Limited parameter set |

## What a Launch Template Captures

- **Compute & Image**: AMI ID, instance type, key pair.
- **Security & Access**: Security groups, IAM instance profile.
- **Bootstrap & Storage**: User data scripts, block device mappings.
- **Networking & Placement**: Network interfaces, Elastic IPs, placement groups, T2/T3 Unlimited credit specifications.
