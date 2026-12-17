# Sharing VPC

**VPC Sharing** lets a VPC **owner** account share one or more subnets with **participant** accounts in the same **AWS Organization**. See [Share your VPC with other accounts](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html).

```text
AWS Organization
└── Owner Account (VPC, Subnets, Route Tables, NAT GW, VPC Endpoints, DX/VPN)
    └── AWS RAM Resource Share (Shared Subnets)
        ├── Participant Account A ──► Own EC2 / RDS / ECS resources
        └── Participant Account B ──► Own EC2 / RDS / ECS resources
```

## Ownership & Isolation Model

| Capability | VPC Owner Account | Participant Account |
| --- | --- | --- |
| **Network Infrastructure** (VPC, subnets, route tables, NAT Gateways, VPC Endpoints, DX/VPN) | Creates, owns, and manages | Uses shared subnets; does not manage underlying network |
| **Own Application Resources** | Creates, views, modifies, deletes | Creates, views, modifies, deletes inside shared subnets |
| **Other Accounts' Resources** | Cannot modify participant app resources | **Cannot** view, modify, or delete resources owned by the VPC owner or other participants |

## Prerequisites & Setup

1. Both owner and participant accounts must belong to the same **AWS Organization**.
2. Enable resource sharing within AWS Organizations from the management account in the **AWS RAM** console ([Enable resource sharing](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-orgs)).
3. Create an AWS RAM resource share specifying the subnets and target accounts ([Create a resource share](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-create)).

## Exam Benefits: VPC Sharing vs. VPC Peering / Transit Gateway

| Aspect | VPC Sharing | VPC Peering / Transit Gateway |
| --- | --- | --- |
| **Network Management** | **Centralized**: One networking team owns routing, NAT Gateways, VPC Endpoints, and Direct Connect/VPN while app teams deploy in their own accounts | Decentralized per-account VPCs require separate routing, NAT Gateways, and endpoints (or hub routing) |
| **IPv4 & Cost Efficiency** | Conserves IPv4 space, avoids duplicating NAT Gateways/VPC Endpoints per account, and incurs **zero data transfer charges** between accounts communicating inside the same AZ | Each VPC consumes separate CIDR blocks; cross-VPC traffic may incur peering/TGW transfer fees |
| **Security Group Referencing** | Participants can reference each other's Security Groups across accounts inside the shared VPC | Supported for same-Region VPC Peering; **not** supported across Transit Gateway |
