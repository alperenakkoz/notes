# Sharing VPC

**VPC Sharing** lets a VPC **owner** account share one or more subnets with **participant** accounts in the same **AWS Organization**. See [Share your VPC with other accounts](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html).

- Participants can create, view, modify, and delete their own application resources inside shared subnets.
- Participants **cannot** view, modify, or delete resources owned by the VPC owner or other participants.

## Prerequisites

1. Both owner and participant accounts must belong to the same **AWS Organization**.
2. Enable resource sharing within AWS Organizations from the management account in the **AWS RAM** console ([Enable resource sharing](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-orgs)).
3. Create an AWS RAM resource share specifying the subnets and target accounts ([Create a resource share](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-create)).
