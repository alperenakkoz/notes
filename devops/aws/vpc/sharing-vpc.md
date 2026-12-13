# Sharing VPC

**VPC Sharing** lets a VPC **owner** account share one or more subnets with **participant** accounts in the same **AWS Organization**. See [Share your VPC with other accounts](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html).

- Participants can create, view, modify, and delete their own application resources inside shared subnets.
- Participants **cannot** view, modify, or delete resources owned by the VPC owner or other participants.

## Prerequisites

1. Both owner and participant accounts must belong to the same **AWS Organization**.
2. Enable resource sharing within AWS Organizations from the management account in the **AWS RAM** console ([Enable resource sharing](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-orgs)).
3. Create an AWS RAM resource share specifying the subnets and target accounts ([Create a resource share](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-create)).

## Exam Benefits vs. VPC Peering / Transit Gateway

- **Centralized Network Management**: One networking team owns routing, NAT Gateways, VPC Endpoints, and Direct Connect/VPN connectivity while application teams deploy resources in their own accounts.
- **Cost & IP Efficiency**: Conserves IPv4 space, avoids duplicating NAT Gateways/VPC Endpoints per account, and incurs **zero data transfer charges** between accounts communicating inside the same AZ.
- **Security Group Referencing**: Participants can reference each other's Security Groups across accounts inside the shared VPC.
