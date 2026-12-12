# Sharing VPC

[https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-sharing.html)

In this model, the account that owns the VPC (owner) shares one or more subnets with other accounts (participants) that belong to the same organization from AWS Organizations. After a subnet is shared, the participants can view, create, modify, and delete their application resources in the subnets shared with them. Participants cannot view, modify, or delete resources that belong to other participants or the VPC owner.

This section contains prerequisites for working with shared subnets:

* The accounts for the VPC owner and participant must be managed by AWS Organizations.
* You must enable resource sharing in the AWS RAM console from the management account for your organization. For more information, see [Enable resource sharing within AWS Organizations](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-orgs) in the _AWS RAM User Guide_.
* You must create a resource share. You can specify the subnets to share when you create the resource share, or add the subnets to the resource share later on using the procedure in the next section. For more information, see [Create a resource share](https://docs.aws.amazon.com/ram/latest/userguide/getting-started-sharing.html#getting-started-sharing-create) in the _AWS RAM User Guide_.
