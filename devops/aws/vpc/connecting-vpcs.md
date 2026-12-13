# Connecting VPCs

## 1. VPC Peering

Connects two VPCs (same or different AWS accounts, same or different Regions) so they route traffic over **private IP addresses** without traversing the public internet.

- Not a gateway or VPN—no physical hardware and no single point of failure.
- Peered VPCs communicate as if on the same network (1-to-1 connection; can be combined into hub-and-spoke or mesh topologies).
- After creating and accepting the peering connection, you must manually update **route tables** in both VPCs.
- Cross-AZ and cross-Region data transfer incurs charges.
- Security Groups in one VPC can reference Security Groups in a peered VPC (same Region).

**Limitations:**

1. **No Transitive Peering**: If VPC A is peered with VPC B and VPC B is peered with VPC C, VPC A cannot reach VPC C through VPC B.
2. **No Overlapping CIDRs**: Peered VPCs must have non-overlapping CIDR blocks.

## 2. VPC Endpoints

Privately connect your VPC to supported AWS services and partner services **without traversing the internet**—eliminating the need for an IGW, NAT Gateway, VPN, or Direct Connect, and requiring no public IPv4 addresses.

There are **three** types of VPC endpoints:

1. **Interface VPC Endpoints (AWS PrivateLink)**: Provisions **Elastic Network Interfaces (ENIs)** with private IPs in your subnets as entry points to supported AWS or partner services. Billed per AZ-hour and per GB processed. Enable **Private DNS** so standard AWS SDK hostnames resolve automatically to the private endpoint IP.
2. **Gateway VPC Endpoints *(Free)***: Specifically for **Amazon S3** and **Amazon DynamoDB** (not powered by PrivateLink). Adds a prefix-list route to your VPC route table directing traffic privately to the service.
3. **Gateway Load Balancer Endpoints (AWS PrivateLink)**: Routes traffic transparently to a fleet of third-party network appliances (firewalls, IDS/IPS) behind a Gateway Load Balancer.

> **Info:** **VPC Endpoint Policies** are resource-based policies attached to Gateway or Interface VPC Endpoints to restrict which IAM principals, S3 buckets, or services can be accessed through that endpoint (e.g., preventing data exfiltration to external S3 buckets).

<figure><img src="../../../.gitbook/assets/image (5).png" alt="VPC Endpoints overview"><figcaption></figcaption></figure>

## 3. AWS PrivateLink

Securely exposes services over private AWS networking to other VPCs without exposing traffic to the public internet:

- Supported AWS services
- Custom services hosted in other AWS accounts
- [AWS Marketplace PrivateLink-ready partner SaaS services](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-saas.html)

**PrivateLink vs. VPC Peering:**

- **VPC Peering** connects entire VPCs bidirectionally.
- **AWS PrivateLink** exposes a specific service unidirectionally using an **Interface Endpoint (ENI)** on the consumer side and an **Endpoint Service (NLB/GWLB)** on the provider side—even if CIDR blocks overlap.

## 4. AWS Transit Gateway (TGW)

A fully managed, regional **hub-and-spoke** network router that connects multiple VPCs and on-premises networks (via Site-to-Site VPN or Direct Connect) through a single central hub, avoiding complex full-mesh VPC peering.

- Uses **centralized route tables** to control traffic between attachments.
- Shareable across accounts via **AWS Resource Access Manager (AWS RAM)**.
- Regional resource that can be **peered** with Transit Gateways in other Regions.
- Supports up to **50 Gbps** burst bandwidth per VPC attachment per AZ and up to **5,000 VPC attachments** per gateway (provisions an ENI in each attached subnet).
- Supports attaching third-party virtual appliances for centralized traffic inspection.

<figure><img src="../../../.gitbook/assets/hub-and-spoke-design.png" alt="Transit Gateway hub-and-spoke architecture"><figcaption></figcaption></figure>

## 5. AWS Direct Connect

A **dedicated, private physical fiber connection** between your on-premises data center/office and an AWS Direct Connect location, bypassing the public internet for consistent, lower-latency, high-throughput connectivity.

* **Virtual Interfaces (VIFs)**:
  * **Private VIF**: Connects to private resources inside a VPC (via a Virtual Private Gateway or Direct Connect Gateway).
  * **Public VIF**: Connects to AWS public service endpoints (e.g., Amazon S3, DynamoDB, Glacier, public VPN endpoints).
  * **Transit VIF**: Connects to a **Direct Connect Gateway** linked to one or more **AWS Transit Gateways** across Regions.
* **Encryption** *(Direct Connect is **not** encrypted by default)*:
  * **MACsec (Layer 2)**: Native line-rate hardware encryption on 10, 100, and 400 Gbps dedicated connections (protects all VIF types).
  * **Site-to-Site VPN over Public VIF (IPsec)**: End-to-end IPsec encryption over Direct Connect using public IP endpoints.
  * **Private IP VPN over Transit VIF (IPsec)**: End-to-end IPsec encryption to a Transit Gateway using entirely private IP addresses.
* **Resiliency & Scaling**: Use **Link Aggregation Groups (LAG)** to bundle multiple connections (up to 4) into a single logical link; deploy redundant Direct Connect connections across separate DX locations (or add an **AWS Site-to-Site VPN** backup) for high availability.
* **Limitations**: Higher setup cost and lead time (weeks to months) for physical fiber/hardware; requires proximity to a Direct Connect location or partner.

## 6. AWS Direct Connect Gateway

A global routing resource that lets you connect a **Direct Connect** connection in one location to **multiple VPCs across any AWS Regions** (via Virtual Private Gateways or Transit Gateways) within the same or different AWS accounts.
