# Network Address Usage

**Network Address Usage (NAU)** is a metric applied to resources in a VPC to help you plan, monitor, and ensure you do not hit VPC scaling limits. See [Network Address Usage in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/userguide/network-address-usage.html).

- **Single VPC NAU quota**: `64,000` default (adjustable up to `256,000`)
- **Peered VPCs combined NAU quota**: `128,000` default (adjustable up to `512,000`)
- Enable **CloudWatch NAU metrics** on the VPC and configure a **CloudWatch Alarm** to track usage automatically.

| Resource | NAU Units |
| --- | --- |
| Each private/public IPv4 or IPv6 address assigned to an EC2 ENI in the VPC | 1 |
| Additional network interfaces attached to an EC2 instance | 1 |
| Prefix assigned to a network interface | 1 |
| Network Load Balancer (per AZ) | 6 |
| Gateway Load Balancer (per AZ) | 6 |
| VPC Endpoint (per AZ) | 6 |
| Transit Gateway attachment | 6 |
| Lambda function (ENI) | 6 |
| NAT Gateway | 6 |
| EFS mount target | 6 |
| EFA interface (EFA with ENA or EFA-only) | 1 |
| Amazon EKS pod | 1 |
