# Purchase Options of EC2

See [Amazon EC2 Instance Purchasing Options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html).

- **[On-Demand Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-on-demand-instances.html)** — Pay by the second (or hour for some OSes) with no long-term commitment.
- **[Savings Plans](https://docs.aws.amazon.com/savingsplans/latest/userguide/what-is-savings-plans.html)** — Flexible discount model committing to a consistent USD/hour spend for a 1- or 3-year term.
- **[Reserved Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-reserved-instances.html)** — Discounted capacity (1- or 3-year term; All Upfront, Partial Upfront, or No Upfront):
  - **Standard RI**: Highest discount (up to ~72%); locked to instance family, OS, and tenancy (size-flexible within Linux regional RIs).
  - **Convertible RI**: Slightly lower discount (up to ~66%), allows exchanging for different instance families, OS, or tenancy during the term.
- **[Spot Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-spot-instances.html)** — Use spare EC2 capacity at up to 90% off On-Demand prices (can be interrupted with a 2-minute notice).
- **[Dedicated Hosts](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-hosts-overview.html)** — Physical server dedicated exclusively to your account with visibility into sockets and physical cores; required for **BYOL** per-socket, per-core, or per-VM licenses (pair with **AWS License Manager** to track compliance).
- **[Dedicated Instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/dedicated-instance.html)** — Instances running on single-tenant hardware isolated at the host level, without visibility into physical sockets/cores (billed per instance; may share hardware with other instances in the *same* AWS account).
- **[Capacity Reservations](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/capacity-reservation-overview.html)** — Reserve guaranteed On-Demand EC2 capacity in a specific Availability Zone for any duration (no billing discount by itself, but combines with Regional RIs or Savings Plans).
