# Gateways

A **gateway** is a networking component that sits between two different networks, often functioning as a router, firewall, reverse proxy, or load balancer.

In AWS, "gateway" appears across **VPC networking**, **hybrid connectivity**, **traffic inspection**, and **application/storage services**. Grouping them by layer clarifies how each one differs.

## 1. Internet & Egress Gateways (VPC Perimeter)

| Gateway | Traffic Direction | IP Version | Purpose |
| --- | --- | --- | --- |
| **Internet Gateway (IGW)** | Bidirectional | IPv4 & IPv6 | Connects public VPC resources to the internet |
| **Egress-Only Internet Gateway (EO-IGW)** | Outbound only | IPv6 only | Provides outbound-only internet access for private IPv6 instances (blocks unsolicited inbound traffic; requires a `::/0` route) |
| **NAT Gateway** | Outbound only | IPv4 (plus NAT64/DNS64) | Managed outbound internet or private-network address translation for IPv4 traffic in private subnets |
| **Carrier Gateway** | Bidirectional (telecom) | IPv4 | Connects a Wavelength Zone VPC subnet to a telecom carrier network |

## 2. Hybrid & Multi-VPC Connectivity Gateways

| Gateway | Scope | Purpose |
| --- | --- | --- |
| **Virtual Private Gateway (VGW)** | Single VPC | AWS-side Site-to-Site VPN / Direct Connect endpoint attached to a single VPC |
| **Customer Gateway (CGW)** | On-premises | AWS resource representing your on-premises VPN device |
| **Transit Gateway (TGW)** | Regional hub | Regional hub-and-spoke router connecting multiple VPCs, VPNs, and Direct Connect links |
| **Direct Connect Gateway** | Global | Global routing resource linking Direct Connect connections (hosted: 50 Mbps–10 Gbps; dedicated: 1, 10, 100 Gbps; billed by port hours and outbound data transfer) to VPCs across multiple Regions |

<figure><img src="../../../.gitbook/assets/vpn-how-it-works-vgw.png" alt="Virtual Private Gateway VPN architecture"><figcaption></figcaption></figure>

## 3. Traffic Inspection Gateway

- **Gateway Load Balancer (GWLB)**: Layer 3/4 gateway for deploying and scaling third-party virtual appliances (firewalls, IDS/IPS).

## 4. Application, Storage & IoT Gateways

These are managed AWS services outside VPC packet routing:

| Service | Domain | Purpose |
| --- | --- | --- |
| **Amazon API Gateway** | Application / APIs | Fully managed service for creating, publishing, and securing REST, HTTP, and WebSocket APIs |
| **AWS Storage Gateway** | Hybrid Storage | Hybrid cloud storage service bridging on-premises workloads with AWS storage (S3, EBS, FSx) |
| **AWS Backup Gateway** | Hybrid Backup | Connects on-premises VMware/Hyper-V/KVM environments to AWS Backup |
| **AWS IoT Core Device Gateway** | IoT Messaging | Managed entry point for IoT devices to communicate over MQTT, HTTP, and WebSockets |
