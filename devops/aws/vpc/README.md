# VPC

A **Virtual Private Cloud (VPC)** is a logically isolated virtual network within AWS where you control IP address ranges, subnets, route tables, and network gateways.

```text
AWS Region
└── VPC (10.0.0.0/16) ── Internet Gateway (IGW)
    ├── Availability Zone A
    │   ├── Public Subnet  ──► Route Table (0.0.0.0/0 -> IGW) ──► NAT Gateway / Bastion
    │   └── Private Subnet ──► Route Table (0.0.0.0/0 -> NAT) ──► App / DB Instances
    └── Availability Zone B
        ├── Public Subnet  ──► Route Table (0.0.0.0/0 -> IGW) ──► NAT Gateway
        └── Private Subnet ──► Route Table (0.0.0.0/0 -> NAT) ──► App / DB Instances
```

## Core Properties & DNS Attributes

- **Scope**: Region-scoped. A VPC lives in a single AWS Region and spans all **Availability Zones (AZs)** in that Region.
- **Quota**: Default limit is **5 VPCs per Region** (adjustable).
- **VPC DNS Attributes**:
  - **`enableDnsSupport`**: Enables the Amazon DNS `.2` resolver inside the VPC.
  - **`enableDnsHostnames`**: Assigns public DNS hostnames to instances with public IP addresses.
  - > **Note:** Both `enableDnsSupport` and `enableDnsHostnames` must be enabled for **Route 53 Private Hosted Zones** and **Interface VPC Endpoint Private DNS** names to resolve inside the VPC.

## Default VPC

AWS automatically creates a default VPC in every Region so you can launch resources immediately:

- **IPv4 CIDR block**: `/16` (`172.31.0.0/16` — 65,536 addresses)
- **Subnets**: One `/20` default subnet in each Availability Zone (4,096 addresses each, minus 5 reserved)
- **Internet connectivity**: An [Internet Gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) attached to the VPC
- **Routing**: A main route table with a default route (`0.0.0.0/0`) targeting the IGW
- **Defaults**: A default Security Group, default Network ACL, and default DHCP options set

## IP Addressing, AZs & Subnets

### IPv4 CIDR Blocks

- **Allowed VPC CIDR size**: **`/16`** (65,536 IPs) to **`/28`** (16 IPs).
- **Quota**: Up to **5 IPv4 CIDR blocks per VPC** by default (adjustable up to 50).
- **Disallowed CIDR ranges**:
  - `0.0.0.0/8`
  - `127.0.0.0/8` (loopback)
  - `169.254.0.0/16` ([link-local](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html#link-local-addresses))
  - `224.0.0.0/4` (multicast)

### Availability Zones (AZs)

Distinct, fault-isolated locations within an AWS Region (typically 3 or more per Region). A **VPC** spans across all AZs in the Region, while each **subnet** resides in a **single AZ**.

### Subnets

A **subnet** is a sub-range of a VPC's CIDR block located within a single Availability Zone.

- **Allowed IPv4 size**: `/28` to `/16`.
- **Quota**: Default **200 subnets per VPC**.
- **CIDR planning tool**: [cidr.xyz](https://cidr.xyz/).

| Subnet Type | Definition | Typical Workloads |
| --- | --- | --- |
| **Public Subnet** | Associated with a route table that has a route to an **Internet Gateway (IGW)** | Load balancers, NAT Gateways, Bastion hosts |
| **Private Subnet** | Associated with a route table that has **no direct route** to an IGW | Application servers, databases, internal microservices |

#### Reserved IP Addresses per Subnet

AWS reserves the **first 4 and last 1** IP addresses in every subnet. For example, in `10.0.0.0/24`:

| IP Address | Purpose |
| --- | --- |
| `10.0.0.0` | Network address |
| `10.0.0.1` | Reserved for the VPC router |
| `10.0.0.2` | Reserved for the [Amazon DNS server](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html#AmazonDNS) (base of VPC primary CIDR + 2; also reserved per subnet) |
| `10.0.0.3` | Reserved by AWS for future use |
| `10.0.0.255` | Network broadcast address (VPCs do not support broadcast) |

## Routing & Internet Gateways

### Route Tables (RT)

A **route table** contains **routes** that direct network traffic leaving a subnet or gateway. See [Destination vs. Target in Route Tables](https://stackoverflow.com/questions/47374929/what-is-destination-and-target-in-route-table-aws-vpc).

- **Subnet association**: Every subnet is associated with **exactly one** route table at a time (a single route table can serve multiple subnets).
- **Main Route Table**: Created automatically with the VPC, cannot be deleted, and applies implicitly to any subnet without an explicit association.
- **Destination**: Where traffic is headed (IPv4/IPv6 CIDR block or managed prefix list).
- **Target**: Where to send matching traffic—e.g., `local`, IGW, Virtual Private Gateway, NAT Gateway, Egress-Only IGW, EC2 Instance, ENI, Carrier Gateway, Core Network (AWS Cloud WAN), Gateway Load Balancer Endpoint, VPC Peering Connection, or Transit Gateway.
- **Longest Prefix Match**: When multiple routes match a packet's destination IP, AWS always chooses the **most specific route** (longest CIDR prefix, e.g., `/24` beats `/16`, which beats `0.0.0.0/0`). The `local` route cannot be deleted or overridden for intra-VPC traffic.

### Internet Gateway (IGW)

Enables bidirectional communication between resources in your VPC and the internet (**1 IGW per VPC**). Public subnets include a catch-all route (`0.0.0.0/0` for IPv4 or `::/0` for IPv6) targeting the IGW.

## Outbound Access from Private Subnets (NAT)

### NAT Gateway

A **fully managed**, highly available AWS service that lets instances in private subnets initiate outbound connections while blocking unsolicited inbound connections.

- **Availability & placement**: Redundant within a single **Availability Zone**—deploy one NAT Gateway per AZ (in a public subnet) for AZ-level high availability and to avoid cross-AZ data transfer charges.
  - > **Tip:** For non-production or strict cost-optimization scenarios where AZ-level HA is not required, a **single shared NAT Gateway** saves hourly gateway charges at the cost of a single point of failure and cross-AZ transfer fees.
- **Pricing**: Charged **per hour** plus **per GB processed** (can get expensive at high volume).
- **NAT64 and DNS64**: Supports [NAT64 and DNS64](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html), enabling **IPv6-only** workloads in private subnets to connect to **IPv4-only** services (AWS or internet) by synthesizing IPv6 addresses (DNS64) and translating IPv6 packets to IPv4 (NAT64).

#### NAT Gateway Connectivity Types

| Connectivity Type | Elastic IP / IGW Required | Routing Purpose |
| --- | --- | --- |
| **Public** *(default)* | Yes (requires Elastic IP and IGW) | Routes outbound traffic from private subnets to the public internet |
| **[Private](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/private-nat-gateway.html)** | No | Translates source IPs to route private subnet traffic to other VPCs or on-premises networks via a Transit Gateway or Virtual Private Gateway—ideal for connecting VPCs with **overlapping IPv4 CIDR blocks** |

### NAT Instance *(Legacy)*

An EC2 instance configured to route outbound internet traffic from private subnets. Customers must manage scaling, HA, and patching themselves. Official AWS NAT AMI maintenance ended in **December 2023** (community AMIs remain available).

### NAT Gateway vs. NAT Instance

| Feature | NAT Gateway | NAT Instance *(Legacy)* |
| --- | --- | --- |
| **Management** | Fully managed by AWS | Self-managed EC2 instance (patching, scaling, HA) |
| **High Availability** | Built-in redundancy within a single AZ | Manual failover required |
| **Connectivity Types** | Public (internet) and Private (TGW/VGW, overlapping CIDRs) | Public internet outbound routing |
| **IPv6 Support** | Supports NAT64 / DNS64 | Manual configuration |
| **AWS Maintenance** | Active, recommended default | Official AWS NAT AMI maintenance ended December 2023 |

## Network Interfaces, Elastic IPs & Bastion Hosts

### Elastic Network Interface (ENI)

A **virtual network card** attached to an EC2 instance in a VPC.

- **Primary ENI**: Created automatically with every EC2 instance (cannot be detached).
- **Secondary ENIs**: Can be created, attached, detached, and moved between instances in the same AZ.
- **Attributes**: Supports one or more private IPv4/IPv6 addresses, optional public/Elastic IPs, and attached Security Groups.

### Elastic IP (EIP)

A **static public IPv4 address** that can be associated with an EC2 instance or ENI and quickly reassigned to another resource in the same Region.

- **Pricing**: Since February 1, 2024, AWS charges for **all public IPv4 addresses** (\$0.005/hour), including Elastic IPs whether attached to a running instance or idle.
- **Limitations**: Region-specific; default quota is **5 EIPs per Region** per account (adjustable).

### Bastion Host (Jumpbox)

A hardened EC2 instance in a **public subnet** acting as a secure entry point (via **SSH** or **RDP**) to instances in private subnets.

- Do **not** use NAT instances/gateways as bastions—NAT is only for outbound internet access.
- Community and third-party jumpbox AMIs are available in AWS Marketplace.

> **Tip:** AWS Systems Manager [Session Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) can replace bastion hosts without requiring open inbound SSH/RDP ports or public IPs.

<figure><img src="../../../.gitbook/assets/NM-diagram-061316-a.png" alt="Bastion host architecture"><figcaption></figcaption></figure>

## Security: Security Groups vs. Network ACLs

| Feature | Security Group (SG) | Network ACL (NACL) |
| --- | --- | --- |
| **Scope** | Instance / ENI level (EC2, RDS, Lambda, etc.); scoped to a VPC | Subnet level; controls traffic entering/leaving associated subnets |
| **Statefulness** | **Stateful**: return traffic is automatically allowed | **Stateless**: both inbound and outbound rules must explicitly allow traffic (remember to allow **ephemeral ports `1024–65535`** for return traffic) |
| **Default Behavior** | Denies all inbound, allows all outbound (for newly created SGs) | Default NACL allows all inbound & outbound; custom NACLs deny all by default |
| **Rule Types** | **Allow** rules only (implicit deny) | Both **Allow** and **Deny** rules |
| **Rule Evaluation** | Evaluates **all rules** before deciding (any matching Allow permits traffic) | Evaluates rules **in ascending numerical order**; first matching rule wins (max rule number `32766`) |
| **Logging Support** | Logged via **VPC Flow Logs** | Logged via **VPC Flow Logs** |
| **Custom Protocol / Port Range** | Yes | Yes |
| **Source / Destination** | IPv4/IPv6 CIDRs, another Security Group, or managed prefix list | IPv4/IPv6 CIDRs only |
| **Quotas** | 2,500 SGs per Region (up to 10,000); 60 inbound + 60 outbound rules; 5 SGs per ENI (up to 16) | 200 NACLs per VPC; 20 inbound + 20 outbound rules (up to 40) |

## Monitoring & Diagnostics

### VPC Flow Logs

Captures metadata about **IP traffic** going to and from network interfaces in your VPC.

- **Traffic filters**: `ACCEPT`, `REJECT`, or `ALL`
- **Destinations**: Amazon S3, CloudWatch Logs, or Amazon Data Firehose
- **Scopes**: VPC, Subnet, Elastic Network Interface (ENI), Transit Gateway, or Transit Gateway Attachment

<figure><img src="../../../.gitbook/assets/image (2).png" alt="VPC Flow Log format"><figcaption></figcaption></figure>

- `version`: VPC Flow Logs format version
- `srcaddr` / `dstaddr`: Source and destination IPv4/IPv6 addresses (the ENI's IPv4 is always its private IPv4)
- `log-status`: `OK`, `NODATA`, or `SKIPDATA`

### Static Analysis Tools: Reachability Analyzer vs. Network Access Analyzer

| Tool | Purpose | Example Use Case |
| --- | --- | --- |
| **VPC Reachability Analyzer** | Static configuration analysis that traces and diagnoses network connectivity between **two specific VPC resources** (checking SGs, NACLs, route tables) **without sending live packets** | Troubleshooting why an EC2 instance cannot reach an RDS instance |
| **VPC Network Access Analyzer** | Audits your overall VPC network configuration to identify **unintended network access paths** | Verifying there is no route from an IGW to sensitive database subnets |

## Application Networking: Amazon VPC Lattice

A fully managed **application networking** service for connecting, securing, and monitoring microservices within a single VPC or across multiple VPCs and AWS accounts.

- Handles NAT for IPv4, IPv6, and overlapping CIDR networks
- Integrates with **IAM** for service-level auth policies
- Supports weighted routing (canary and blue/green deployments)
- Supports **HTTP, HTTPS, gRPC, and TLS** traffic with custom domain names and custom SSL/TLS certificates

### Key Components

- **Service Network**: Logical boundary grouping services and associated VPCs that can communicate.
- **Listener**: Protocol and port a service listens on (default quota: 2 listeners per service) with routing rules and a default action.
- **Target Group**: Collection of backend targets (EC2 instances, IP addresses, Lambda functions, ALBs, or Kubernetes pods).
- **Service Directory**: Central registry of all VPC Lattice services you own or that are shared via AWS RAM.

<figure><img src="../../../.gitbook/assets/image (3).png" alt="VPC Lattice overview"><figcaption></figcaption></figure>

## Cost Rules & VPC Deletion

### Billable VPC Components

NAT Gateways, Site-to-Site VPN connections, Interface VPC Endpoints, Public IPv4 / Elastic IPs, Transit Gateways, etc.

### Data Transfer Cost Rules (SAA-C03)

| Traffic Path | Cost |
| --- | --- |
| **Inbound** from the internet | **Free** |
| **Same-AZ** over private IPs | **Free** |
| **Cross-AZ** and **Cross-Region** | Per-GB charges |
| **S3 / DynamoDB via NAT Gateway** | Per-GB NAT processing charges — replace with a free **Gateway VPC Endpoint** to eliminate |

### Deleting a VPC

Requires removing attached dependencies (IGWs, subnets, route tables, ENIs); the AWS Management Console can automatically clean up most dependencies when deleting a VPC.
