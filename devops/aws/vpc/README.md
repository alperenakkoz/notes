# VPC

A **Virtual Private Cloud (VPC)** is a logically isolated network within the **AWS cloud** where you can define and control the network topology, including IP address ranges, subnets, route tables, and network gateways.&#x20;

A VPC is **region-specific**, meaning each VPC is created and managed within a single AWS region, but it can span multiple **Availability Zones (AZs)** within that region for high availability and fault tolerance. Max number of VPC is 5 per region but can be increased.&#x20;

A default VPC always created for every region.&#x20;

* Create a VPC with a size `/16` IPv4 CIDR block (`172.31.0.0/16`). This provides up to 65,536 private IPv4 addresses.
* Create a size `/20` default subnet in each Availability Zone. This provides up to 4,096 addresses per subnet, a few of which are reserved for our use.
* Create an [internet gateway](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html) and connect it to your default VPC.
* Add a route to the main route table that points all traffic (`0.0.0.0/0`) to the internet gateway.
* Create a default security group and associate it with your default VPC.
* Create a default network access control list (ACL) and associate it with your default VPC.
* Associate the default DHCP options set for your AWS account with your default VPC.



When you create a VPC, you must specify an IPv4 CIDR block for the VPC. The allowed block size is between a `/16` netmask (65,536 IP addresses) and `/28` netmask (16 IP addresses). Up to 5 IPv4 CIDR blocks per VPC. Can be increased to 50

* You can't specify the following CIDR blocks for your VPCs:
  * 0.0.0.0/8
  * 127.0.0.0/8 (internal host loopback address range)
  * 169.254.0.0/16 ([link-local address range](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-instance-addressing.html#link-local-addresses))
  * 224.0.0.0/4 (multicast address range)

**Subnets**

A subnet is a range of IP addresses in your VPC. Subnets are used to divide the VPC into smaller, isolated networks to organize resources based on their accessibility and function.

* **Public Subnets**: Subnets with direct access to the internet via an Internet Gateway (IGW).
* **Private Subnets**: Subnets without direct internet access.

200 subnets per VPC.

[https://cidr.xyz/](https://cidr.xyz/)

Each subnet must have a **CIDR block** (a range of IP addresses). This block must be a subset of the VPC's CIDR range. The allowed IPv4 CIDR block size for a subnet is between a `/28` netmask and `/16` netmask. The first four IP addresses and the last IP address in each subnet CIDR block are not available for your use, and they cannot be assigned to a resource, such as an EC2 instance. For example, in a subnet with CIDR block `10.0.0.0/24`, the following five IP addresses are reserved:

* 10.0.0.0: Network address.
* 10.0.0.1: Reserved by AWS for the VPC router.
* 10.0.0.2: Reserved by AWS. The IP address of the DNS server is the base of the VPC network range plus two. For VPCs with multiple CIDR blocks, the IP address of the DNS server is located in the primary CIDR. We also reserve the base of each subnet range plus two for all CIDR blocks in the VPC. For more information, see [Amazon DNS server](https://docs.aws.amazon.com/vpc/latest/userguide/AmazonDNS-concepts.html#AmazonDNS).
* 10.0.0.3: Reserved by AWS for future use.
* 10.0.0.255: Network broadcast address. We do not support broadcast in a VPC, therefore we reserve this address.

#### **Availability Zones (AZs)**

Availability Zones are distinct locations within an AWS region that are engineered to be isolated from failures in other AZs. Each AWS region consists of **multiple AZs** (typically 3 or more), and a VPC can span across these AZs.

#### **Internet Gateway (IGW)**

An Internet Gateway allows communication between resources in your VPC and the internet. One per VPC. Public subnets have routes to the IGW in their route tables.

Default route or catch-all route : 0.0.0.0/0 or ::/0 giving access to anywhere or the internet without restriction

#### Route Table (RT)

A _route table_ serves as the traffic controller for your virtual private cloud (VPC). Each route table contains a set of rules, called _routes_, that determine where network traffic from your subnet or gateway is directed.&#x20;

Each subnet must explicitly or implicitly associated with route table. A subnet can only have one RT at a time. You can associate multiple subnets with the same RT.

**Main Route Table** is used if subnet doesn't have explicit route table. It come with VPC when it's created and cannot be deleted.

Destination is the where request will go (IPv4 and IPv6 CIDR blocks or managed prefix list) .

[https://stackoverflow.com/questions/47374929/what-is-destination-and-target-in-route-table-aws-vpc](https://stackoverflow.com/questions/47374929/what-is-destination-and-target-in-route-table-aws-vpc)

Target;

* Local
* IGW
* Virtual Private Gateway
* NAT Gateway
* Egress only gateway
* Instance
* ENI
* Carrier Gateway
* Core Network : aws WAN
* Gateway Load Balancer Endpoint
* Peering connection
* TGW

#### **VPC Flow Logs**

**VPC Flow Logs** are a powerful tool in AWS for capturing information about the **IP traffic** that flows to and from network interfaces in your **VPC**.&#x20;

You can monitor ACCEPT, REJECT and ALL

Logs can be delivered to S3 bucket, CloudWatch Logs, Kinesis Data Firehose&#x20;

Scoped for the following:

* VPC, Subnets
* Elastic Network Interfaces (ENIs)
* Transit Gateway
* Transit Gateway Attachment

<figure><img src="../../../.gitbook/assets/image (2).png" alt=""><figcaption></figcaption></figure>

Version : VPC flow logs version\
srcaddr dstaddr: IPv4 or IPv6. The IPv4 address of the interface always its private IPv4.\
logstatus: OK , NODATA , SKIPDATA

#### **Security Group vs Network ACLs**

| **Feature**                              | **Security Group**                                                                                                                                                            | **Network ACL (NACL)**                                                                                                  |
| ---------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| **Scope**                                | <p>Works at the <strong>instance level</strong>. Controls inbound and outbound traffic to EC2 instances, RDS, Lambda, etc.<br><strong>Bounded to VPC not subnets</strong></p> | Works at the **subnet level**. Controls inbound and outbound traffic to/from **subnets** in the VPC.                    |
| **Statefulness**                         | **Stateful**: If inbound traffic is allowed, the response traffic is automatically allowed, regardless of outbound rules.                                                     | **Stateless**: You need to explicitly allow both inbound and outbound traffic; responses are not automatically allowed. |
| **Default Behavior**                     | By default, **all inbound traffic is denied**, and **all outbound traffic is allowed**.                                                                                       | By default, **all inbound and outbound traffic is allowed**.                                                            |
| **Allow/Deny Rules**                     | Only **Allow** rules. Deny is implicit; if no Allow rule exists, traffic is implicitly denied.                                                                                | Can have both **Allow** and **Deny** rules, providing more granular control over the traffic.                           |
| **Rule Evaluation**                      | Security groups use **"OR" logic** for rule evaluation. Multiple rules are evaluated, and if any rule allows the traffic, it's allowed.                                       | NACLs use **"AND" logic**. A packet must match all rules in both directions (inbound and outbound) to be allowed.       |
| **Logging Support**                      | Does not support logging of traffic.                                                                                                                                          | Supports **VPC Flow Logs**, which logs traffic accepted or rejected by the NACL.                                        |
| Rule number                              |                                                                                                                                                                               | max 32766. Determines rule precedence. Low is higher priority                                                           |
| Can insert custom protocol or port range | true                                                                                                                                                                          | true                                                                                                                    |
| Destination                              | <p>IPv4 and IPv6 CIDR blocks,<br>Another security group,<br>managed prefix list</p>                                                                                           |                                                                                                                         |
| Limits                                   | <p>2500 groups per region (up to 10000 if increased)<br>60 inbound and 60 outbound rules<br>5 groups per ENI (up to 16)</p>                                                   |                                                                                                                         |

#### **Bastion Host /** Jumpbox

A Bastion Host is a special-purpose instance deployed in a **public subnet** that acts as a **secure entry point** to a private network (e.g., EC2 instances in private subnets). You can use RCP or SSH.&#x20;

NATs cannot/should not be used as bastions! NAT are only intended for to gain outbound access for things such as security updates.

**AWS Marketplace** will have community or third-party jumpboxes.

> System Manager's [Sessions Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html) can replace the need for bastions

<figure><img src="../../../.gitbook/assets/NM-diagram-061316-a.png" alt=""><figcaption></figcaption></figure>

#### **Elastic Network Interface (ENI)**

**ENI** is a **virtual network interface** attached to an **EC2 instance** in a VPC. It represents a network adapter, allowing instances to communicate over the network. Each ENI can be assigned one or more private IP addresses, and optionally, one or more **Elastic IPs (EIP)** and **public IPs**. ENIs enable flexible network configurations for instances in your VPC.

* **Primary ENI**: Every EC2 instance has a default network interface (primary ENI) that comes with the instance. This primary ENI can be assigned a **private IP**.
* **Secondary ENIs**: You can create additional **secondary ENIs** and attach them to EC2 instances.
* **Security Groups**: Each ENI can be associated with one or more **security groups**, which provide access control.

#### **Elastic IP (EIP)**

An **Elastic IP (EIP)** is a **static IPv4 address** designed for dynamic cloud computing. It is primarily used to associate a **public IP** with an EC2 instance, and unlike regular public IPs, EIPs can be **disassociated** and reassigned to another EC2 instance as needed.  To ENI or EC2.

* EIPs are free to use as long as they are associated with a running instance. However, AWS charges for **unused EIPs** that are not associated with any instance, as it considers these IPs as idle resources.

**Limitations:**

* **Region-Specific**: An EIP can only be associated with resources in the same region.
* **One per Account (by default)**: Each AWS account has a default limit on how many EIPs can be allocated, which can be increased upon request.

#### **NAT Instance (Legacy)**

A **NAT Instance** is an **EC2 instance** configured to forward traffic from instances in a private subnet to the internet (and vice versa). It acts as a gateway for instances in private subnets to access the internet securely while preventing inbound internet traffic from directly reaching those private instances.&#x20;

It's required the customer to handle scaling. NAT AMI maintenance support ended on December 2023.

You can find community AMIs in marketplace.

#### **NAT Gateway**

A **NAT Gateway** is a fully **managed service** provided by AWS that performs the same function as a NAT instance but with more **scalability**, **high availability**, and **ease of use**. It enables instances in private subnets to initiate outbound traffic to the internet while ensuring that inbound traffic cannot reach those instances.

Redundant within a single subnet. You need NAT Gateway per subnet.

You pay; per hour, per GB . Can get expensive quickly

[https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html](https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-nat64-dns64.html)

Two connection modes;

* Public (Default)
  * Needs EIP
  * Cannot receive unsolicited inbound connections from the internet
  * Instances in private subnets can connect to the Internet through a public NAT Gateway
* [Private](https://docs.aws.amazon.com/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/private-nat-gateway.html)
  * Instances in private subnets can connect to other VPCs or your on-premises network through private NAT gateway.
  * You cannot associate EIP
  * You can route traffic from the NAT Gateway through a Transit Gateway or Virtual Private Gateway.

***

Costs money; NAT Gateway, VPN gateway, VPC Endpoint, Elastic IP, DNS hostnames etc.

***

To delete a VPC you need to delete some components like IGWs, route tables etc. but if you do that in management console it will try to delete those things for you.

***

#### VPC Lattice

Amazon VPC Lattice is a fully managed application networking service that you use to connect, secure, and monitor the services and resources for your application. **You can use VPC Lattice with a single virtual private cloud (VPC) or across multiple VPCs from one or more accounts.**

Easily turn your AWS resources into services for a micro-services architecture.

* Performs NAT for IPv4, IPv6, and overlapping networks
* Integrates with IAM
* Weight routing for traffic (canary deployment, blue/green deployment)
* Uses **HTTP/S** for service to service communication
* Supports custom domain names
* You can bring your own SSL/TLS certificate

**Service Network**: **The logical container** for all services which can communicate with each other in the associated VPCs.

**Listener**: The protocol and port the service listens to. Can have up to 2 listeners. A listener contains routing rules and has a default rule.

**Target Group:** A collection of resources of a specific type. EC2, IP addresses, Lambda functions, ALBs, k8s pods

**Service Directory:** A central registry of all VPC Lattice services that you own or are shared with your account through AWS Resource Access Manager (AWS RAM)

<figure><img src="../../../.gitbook/assets/image (3).png" alt=""><figcaption></figcaption></figure>
