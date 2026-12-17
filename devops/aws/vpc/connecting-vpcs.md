# Connecting VPCs

AWS provides multiple options for connecting VPCs to other VPCs, AWS/partner services, and on-premises networks.

## Connectivity Options at a Glance

| Option | Connects | Topology | Transitive Routing | Overlapping CIDRs | Traffic Path |
| --- | --- | --- | --- | --- | --- |
| **VPC Peering** | VPC ↔ VPC (same/cross-account, same/cross-Region) | 1-to-1 (or mesh) | **No** | **Not allowed** | AWS private backbone |
| **Transit Gateway (TGW)** | Many VPCs + VPNs + Direct Connect | Regional hub-and-spoke | **Yes** | Via Private NAT / custom routing | AWS private backbone |
| **VPC Endpoints / PrivateLink** | VPC → AWS or partner/custom service | Unidirectional (consumer → provider) | N/A | **Supported** (PrivateLink) | AWS private backbone |
| **Direct Connect** | On-premises ↔ AWS | Dedicated physical fiber | Via TGW / DX GW | N/A | Private physical link (not encrypted by default) |
| **Direct Connect Gateway** | Direct Connect ↔ VPCs / TGWs globally | Global multi-Region router | Via TGW | Non-overlapping recommended | AWS private backbone |

---

## 1. VPC-to-VPC Connectivity

### VPC Peering

Connects two VPCs (same or different AWS accounts, same or different Regions) so they route traffic over **private IP addresses** without traversing the public internet.

```text
VPC A ◄──(peered)──► VPC B ◄──(peered)──► VPC C
  ▲                                         ▲
  └────────── X  No transitive routing  X ──┘
```

- **No hardware / SPOF**: Not a gateway or VPN—no physical hardware and no single point of failure.
- **Topology**: 1-to-1 connection; peered VPCs communicate as if on the same network (can be combined into hub-and-spoke or mesh topologies).
- **Routing**: After creating and accepting the peering connection, you must manually update **route tables** in both VPCs.
- **Security Groups**: Security Groups in one VPC can reference Security Groups in a peered VPC (same Region).
- **Pricing**: Cross-AZ and cross-Region data transfer incurs charges.

#### Limitations

1. **No Transitive Peering**: If VPC A is peered with VPC B and VPC B is peered with VPC C, VPC A cannot reach VPC C through VPC B.
2. **No Overlapping CIDRs**: Peered VPCs must have non-overlapping CIDR blocks.

### AWS Transit Gateway (TGW)

A fully managed, regional **hub-and-spoke** network router that connects multiple VPCs and on-premises networks (via Site-to-Site VPN or Direct Connect) through a single central hub, avoiding complex full-mesh VPC peering.

- **Centralized routing**: Uses **centralized route tables** to control traffic between attachments.
- **Cross-account sharing**: Shareable across accounts via **AWS Resource Access Manager (AWS RAM)**.
- **Cross-Region**: Regional resource that can be **peered** with Transit Gateways in other Regions.
- **Quotas & performance**: Supports up to **50 Gbps** burst bandwidth per VPC attachment per AZ and up to **5,000 VPC attachments** per gateway (provisions an ENI in each attached subnet).
- **Inspection**: Supports attaching third-party virtual appliances for centralized traffic inspection.

<figure><img src="../../../.gitbook/assets/hub-and-spoke-design.png" alt="Transit Gateway hub-and-spoke architecture"><figcaption></figcaption></figure>

---

## 2. Private Service Connectivity

### VPC Endpoints

Privately connect your VPC to supported AWS services and partner services **without traversing the internet**—eliminating the need for an IGW, NAT Gateway, VPN, or Direct Connect, and requiring no public IPv4 addresses.

| Endpoint Type | Powered by PrivateLink | Mechanism | Supported Targets | Cost |
| --- | --- | --- | --- | --- |
| **Interface VPC Endpoint** | Yes | Provisions **ENIs** with private IPs in your subnets; enable **Private DNS** so standard AWS SDK hostnames resolve automatically to the private endpoint IP | Most AWS services, custom Endpoint Services, partner SaaS | Billed per AZ-hour and per GB processed |
| **Gateway VPC Endpoint** | No | Adds a **prefix-list route** to your VPC route table directing traffic privately to the service | **Amazon S3** and **Amazon DynamoDB** only | **Free** |
| **Gateway Load Balancer Endpoint** | Yes | Routes traffic transparently to a fleet of third-party network appliances behind a Gateway Load Balancer | Third-party firewalls, IDS/IPS | Billed per AZ-hour and per GB processed |

> **Note:** **VPC Endpoint Policies** are resource-based policies attached to Gateway or Interface VPC Endpoints to restrict which IAM principals, S3 buckets, or services can be accessed through that endpoint (e.g., preventing data exfiltration to external S3 buckets).

<figure><img src="../../../.gitbook/assets/image (5).png" alt="VPC Endpoints overview"><figcaption></figcaption></figure>

### AWS PrivateLink

Securely exposes specific services over private AWS networking to other VPCs without exposing traffic to the public internet:

- Supported AWS services
- Custom services hosted in other AWS accounts
- [AWS Marketplace PrivateLink-ready partner SaaS services](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-saas.html)

#### PrivateLink vs. VPC Peering

| Feature | AWS PrivateLink | VPC Peering |
| --- | --- | --- |
| **Scope** | Exposes a **specific service** only | Connects **entire VPCs** |
| **Directionality** | **Unidirectional** (consumer → provider) | **Bidirectional** |
| **Architecture** | Consumer **Interface Endpoint (ENI)** → Provider **Endpoint Service (NLB/GWLB)** | Direct route-table peering between VPCs |
| **Overlapping CIDRs** | **Supported** | **Not allowed** |

---

## 3. Hybrid Connectivity (On-Premises to AWS)

### AWS Direct Connect

A **dedicated, private physical fiber connection** between your on-premises data center/office and an AWS Direct Connect location, bypassing the public internet for consistent, lower-latency, high-throughput connectivity.

#### Virtual Interfaces (VIFs)

| VIF Type | Connects To | Target / Gateway |
| --- | --- | --- |
| **Private VIF** | Private resources inside a VPC | Virtual Private Gateway or Direct Connect Gateway |
| **Public VIF** | AWS public service endpoints (e.g., Amazon S3, DynamoDB, Glacier, public VPN endpoints) | AWS public network |
| **Transit VIF** | One or more AWS Transit Gateways across Regions | Direct Connect Gateway → Transit Gateway(s) |

#### Encryption Options

> **Warning:** Direct Connect is **not** encrypted by default.

| Encryption Method | Layer | Details |
| --- | --- | --- |
| **MACsec** | Layer 2 | Native line-rate hardware encryption on **10, 100, and 400 Gbps** dedicated connections (protects all VIF types) |
| **Site-to-Site VPN over Public VIF** | Layer 3 (IPsec) | End-to-end IPsec encryption over Direct Connect using public IP endpoints |
| **Private IP VPN over Transit VIF** | Layer 3 (IPsec) | End-to-end IPsec encryption to a Transit Gateway using entirely private IP addresses |

#### Resiliency, Scaling & Limitations

- **Link Aggregation Groups (LAG)**: Bundle multiple connections (up to **4**) into a single logical link.
- **High Availability**: Deploy redundant Direct Connect connections across separate DX locations, or add an **AWS Site-to-Site VPN** backup.
- **Limitations**: Higher setup cost and lead time (**weeks to months**) for physical fiber/hardware; requires proximity to a Direct Connect location or partner.

### AWS Direct Connect Gateway

A global routing resource that lets you connect a **Direct Connect** connection in one location to **multiple VPCs across any AWS Regions** (via Virtual Private Gateways or Transit Gateways) within the same or different AWS accounts.
