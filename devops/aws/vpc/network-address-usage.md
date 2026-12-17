# Network Address Usage

**Network Address Usage (NAU)** is a metric applied to resources in a VPC to help you plan, monitor, and ensure you do not hit VPC scaling limits. See [Network Address Usage in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/network-address-usage.html).

## NAU Quotas & Monitoring

| Scope | Default Quota | Maximum Adjustable Quota |
| --- | --- | --- |
| **Single VPC** | `64,000` NAU units | `256,000` NAU units |
| **Peered VPCs (combined)** | `128,000` NAU units | `512,000` NAU units |

> **Tip:** Enable **CloudWatch NAU metrics** on the VPC and configure a **CloudWatch Alarm** to track usage automatically before approaching limits.

## NAU Unit Weights by Resource

### 1 NAU Unit (IPs, Interfaces & Pods)

| Resource | NAU Units |
| --- | --- |
| Each private/public IPv4 or IPv6 address assigned to an EC2 ENI in the VPC | `1` |
| Additional network interfaces attached to an EC2 instance | `1` |
| Prefix assigned to a network interface | `1` |
| EFA interface (EFA with ENA or EFA-only) | `1` |
| Amazon EKS pod | `1` |

### 6 NAU Units (Managed Endpoints, Load Balancers & Gateways)

| Resource | NAU Units |
| --- | --- |
| Network Load Balancer (per AZ) | `6` |
| Gateway Load Balancer (per AZ) | `6` |
| VPC Endpoint (per AZ) | `6` |
| Transit Gateway attachment | `6` |
| Lambda function (ENI) | `6` |
| NAT Gateway | `6` |
| EFS mount target | `6` |
