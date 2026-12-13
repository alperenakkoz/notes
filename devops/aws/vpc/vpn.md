# VPN

**AWS VPN** establishes an encrypted, private **IPsec** tunnel between your on-premises network or end-user devices and the AWS global network.

## 1. AWS Client VPN

A fully managed, elastic VPN service for securely connecting **end-user devices** (laptops, desktops) to AWS or on-premises networks.

- **Authentication**:
  - **Active Directory** (via AWS Directory Service)
  - **Mutual Authentication** (X.509 certificates)
  - **Federated Authentication** (SAML 2.0 SSO)
- **Key details**:
  - Uses a single OpenVPN-based tunnel per client
  - Granular access control via Security Groups and AD/SAML groups
  - Self-service portal to download the AWS VPN Client
  - Roles: **Admins** (configure endpoints) and **Clients** (connect)

> **Info:** Useful for connecting developers directly to private resources such as an RDS database in a private subnet.

## 2. AWS Site-to-Site VPN

Creates an encrypted IPsec connection between your **on-premises network** and an **Amazon VPC** (via a VGW) or **Transit Gateway** over the public internet. See [Site-to-Site VPN Examples](https://docs.aws.amazon.com/vpn/latest/s2svpn/Examples.html).

- **Features**:
  - IKEv1/IKEv2, NAT traversal, 2-byte/4-byte [ASNs](https://www.cloudflare.com/learning/network-layer/what-is-an-autonomous-system/)
  - CloudWatch metrics and logging
  - Encryption options: AES-256, SHA-2 hashing, etc.
  - IPv6 traffic supported when attached to a **Transit Gateway**
  - **Accelerated Site-to-Site VPN** via AWS Global Accelerator
  - **Bandwidth & ECMP**: Each Site-to-Site VPN connection includes 2 redundant tunnels (up to **1.25 Gbps** per tunnel). To exceed 1.25 Gbps, attach multiple Site-to-Site VPN connections to an **AWS Transit Gateway** with **ECMP (Equal-Cost Multi-Path)** routing enabled to aggregate bandwidth across tunnels.
  - Integrates with **AWS Cloud WAN**
- **Pricing**: Charged per VPN connection-hour plus standard AWS data transfer out charges.
- **Limitations**:
  - IPv6 is **only** supported with Transit Gateway (not Virtual Private Gateway)
  - Non-overlapping CIDR blocks are recommended
  - Does not support [Path MTU Discovery](https://en.wikipedia.org/wiki/Path_MTU_Discovery)

## 3. AWS VPN CloudHub

A **hub-and-spoke** model for connecting multiple remote on-premises sites to AWS—and to each other—by attaching multiple Site-to-Site VPN connections to a single **Virtual Private Gateway** using BGP routing.

## Key Components

- **Virtual Private Gateway (VGW)**: AWS-side VPN endpoint attached to a single VPC. Uses Amazon's default ASN (`64512`) or a custom private ASN—**cannot be changed after creation**.
- **Customer Gateway (CGW)**: AWS resource representing your physical or software on-premises VPN device. Configured with its [BGP](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) ASN, external static IP address, and optional ACM private certificate (alternative to pre-shared keys).
- **Transit Gateway (TGW)**: Regional transit hub interconnecting multiple VPCs and on-premises VPN connections; supports both IPv4 and IPv6 inside VPN tunnels.
