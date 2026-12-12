# Network Address Usage

Network Address Usage (NAU) is a metric applied to resources in your virtual network to help you plan for and monitor the size of your VPC. Helps you ensure you don't run out of room in your VPC.

VPC NAU limit 64000 default. 256000 quota increase.

Peered: 128000 default, 512000 quota increase

You can manually calculate or use CloudWatch NAU metrics to automatically keeping track. You need to enable it on VPC. Also add a CloudWatch Alarm for it

[https://docs.aws.amazon.com/vpc/latest/userguide/network-address-usage.html](https://docs.aws.amazon.com/vpc/latest/userguide/network-address-usage.html)

| Resource                                                                                                         | NAU units |
| ---------------------------------------------------------------------------------------------------------------- | --------- |
| Each private or public IPv4 and each IPv6 address assigned to a network interface for an EC2 instance in the VPC | 1         |
| Additional network interfaces attached to an EC2 instance                                                        | 1         |
| Prefix assigned to a network interface                                                                           | 1         |
| Network Load Balancer per AZ                                                                                     | 6         |
| Gateway Load Balancer per AZ                                                                                     | 6         |
| VPC endpoint per AZ                                                                                              | 6         |
| Transit gateway attachment                                                                                       | 6         |
| Lambda function                                                                                                  | 6         |
| NAT gateway                                                                                                      | 6         |
| EFS mount target                                                                                                 | 6         |
| EFA interface (EFA with an ENA device) or an EFA-only interface                                                  | 1         |
| Amazon EKS pod                                                                                                   | 1         |
