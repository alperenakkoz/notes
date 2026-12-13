# Gateways

## What Is a Gateway?

A **gateway** is a networking component that sits between two different networks, often functioning as a router, firewall, reverse proxy, or load balancer.

## AWS Gateway Types

- **Internet Gateway (IGW)**: Bidirectional internet connectivity for IPv4 and IPv6 traffic in a VPC.
- **Egress-Only Internet Gateway (EO-IGW)**: Outbound-only internet access for private IPv6 instances (blocks unsolicited inbound traffic; requires a `::/0` route).
- **NAT Gateway**: Managed outbound internet or private-network translation for IPv4 traffic in private subnets.
- **Carrier Gateway**: Connects a Wavelength Zone VPC subnet to a telecom carrier network.
- **Virtual Private Gateway (VGW)**: AWS-side VPN/Direct Connect endpoint attached to a single VPC.
- **Customer Gateway (CGW)**: AWS resource representing your on-premises VPN device.
- **Transit Gateway (TGW)**: Regional hub-and-spoke router connecting multiple VPCs, VPNs, and Direct Connect links.
- **Gateway Load Balancer (GWLB)**: Layer 3/4 gateway for deploying and scaling third-party virtual appliances (firewalls, IDS/IPS).
- **Direct Connect Gateway**: Global routing resource linking Direct Connect connections (hosted: 50 Mbps–10 Gbps; dedicated: 1, 10, 100 Gbps; billed by port hours and outbound data transfer) to VPCs across multiple Regions.
- **Amazon API Gateway**: Fully managed service for creating, publishing, and securing REST, HTTP, and WebSocket APIs.
- **AWS Storage Gateway**: Hybrid cloud storage service bridging on-premises workloads with AWS storage (S3, EBS, FSx).
- **AWS Backup Gateway**: Connects on-premises VMware/Hyper-V/KVM environments to AWS Backup.
- **AWS IoT Core Device Gateway**: Managed entry point for IoT devices to communicate over MQTT, HTTP, and WebSockets.

<figure><img src="../../../.gitbook/assets/vpn-how-it-works-vgw.png" alt="Virtual Private Gateway VPN architecture"><figcaption></figcaption></figure>
