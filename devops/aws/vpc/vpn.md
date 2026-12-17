# VPN

**AWS VPN** establishes an encrypted, private **IPsec** (or OpenVPN for Client VPN) tunnel between your on-premises network or end-user devices and the AWS global network.

## AWS VPN Options at a Glance

| Service | Connects | Protocol | AWS-Side Endpoint | Primary Use Case |
| --- | --- | --- | --- | --- |
| **AWS Site-to-Site VPN** | On-premises network ↔ VPC / TGW | IPsec (2 redundant tunnels, up to 1.25 Gbps each) | Virtual Private Gateway (VGW) or Transit Gateway (TGW) | Hybrid cloud network-to-network connectivity |
| **AWS VPN CloudHub** | Multiple remote on-premises sites ↔ AWS & each other | IPsec + BGP | Single Virtual Private Gateway (VGW) | Hub-and-spoke connectivity across branch offices |
| **AWS Client VPN** | End-user devices (laptops/desktops) ↔ AWS / on-premises | OpenVPN (1 tunnel per client) | Managed Client VPN Endpoint | Remote developer/user access to private subnets |

---

## Core Components

- **Customer Gateway (CGW)**: AWS resource representing your physical or software on-premises VPN device. Configured with its [BGP](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) ASN, external static IP address, and optional ACM private certificate (alternative to pre-shared keys).
- **Virtual Private Gateway (VGW)**: AWS-side VPN endpoint attached to a single VPC. Uses Amazon's default ASN (`64512`) or a custom private ASN—**cannot be changed after creation**.
- **Transit Gateway (TGW)**: Regional transit hub interconnecting multiple VPCs and on-premises VPN connections; supports both IPv4 and IPv6 inside VPN tunnels.

### VGW vs. TGW for Site-to-Site VPN

| Feature | Virtual Private Gateway (VGW) | Transit Gateway (TGW) |
| --- | --- | --- |
| **VPC Scope** | Single VPC | Multiple VPCs (hub-and-spoke) |
| **IPv6 inside VPN Tunnels** | Not supported | **Supported** |
| **Bandwidth Aggregation (ECMP)** | Up to 1.25 Gbps per tunnel (no ECMP across multiple VPNs) | **ECMP supported** across multiple VPN connections to exceed 1.25 Gbps |
| **ASN Mutability** | Default `64512` or custom private ASN (cannot change after creation) | Configurable per Transit Gateway |

---

## 1. AWS Site-to-Site VPN

Creates an encrypted IPsec connection between your **on-premises network** and an **Amazon VPC** (via a VGW) or **Transit Gateway** over the public internet. See [Site-to-Site VPN Examples](https://docs.aws.amazon.com/vpn/latest/s2svpn/Examples.html).

```text
On-Premises Network ──► Customer Gateway (CGW)
                              ├── IPsec Tunnel 1 (up to 1.25 Gbps) ──► VGW or TGW ──► VPC(s)
                              └── IPsec Tunnel 2 (up to 1.25 Gbps) ──► VGW or TGW ──► VPC(s)
```

### Features

- **Protocols & encryption**: IKEv1/IKEv2, NAT traversal, 2-byte/4-byte [ASNs](https://www.cloudflare.com/learning/network-layer/what-is-an-autonomous-system/), AES-256, SHA-2 hashing, etc.
- **Bandwidth & ECMP**: Each Site-to-Site VPN connection includes **2 redundant tunnels** (up to **1.25 Gbps** per tunnel). To exceed 1.25 Gbps, attach multiple Site-to-Site VPN connections to an **AWS Transit Gateway** with **ECMP (Equal-Cost Multi-Path)** routing enabled to aggregate bandwidth across tunnels.
- **Accelerated Site-to-Site VPN**: Uses **AWS Global Accelerator** to route VPN traffic over the AWS global network backbone for lower latency and better reliability.
- **IPv6 & Cloud WAN**: IPv6 traffic is supported when attached to a **Transit Gateway**; integrates with **AWS Cloud WAN**.
- **Observability**: CloudWatch metrics and logging.

### Pricing & Limitations

- **Pricing**: Charged per VPN connection-hour plus standard AWS data transfer out charges.
- **Limitations**:
  - IPv6 is **only** supported with Transit Gateway (not Virtual Private Gateway).
  - Non-overlapping CIDR blocks are recommended.
  - Does not support [Path MTU Discovery](https://en.wikipedia.org/wiki/Path_MTU_Discovery).

---

## 2. AWS VPN CloudHub

A **hub-and-spoke** model for connecting multiple remote on-premises sites to AWS—and to each other—by attaching multiple Site-to-Site VPN connections to a single **Virtual Private Gateway** using BGP routing.

---

## 3. AWS Client VPN

A fully managed, elastic VPN service for securely connecting **end-user devices** (laptops, desktops) to AWS or on-premises networks.

### Authentication Options

| Method | Mechanism |
| --- | --- |
| **Active Directory** | User authentication via AWS Directory Service |
| **Mutual Authentication** | Client and server X.509 certificates |
| **Federated Authentication** | SAML 2.0 Single Sign-On (SSO) |

### Key Details

- Uses a single **OpenVPN-based** tunnel per client.
- Granular access control via **Security Groups** and AD/SAML groups.
- Self-service portal for users to download the AWS VPN Client.
- **Roles**: **Admins** (configure endpoints) and **Clients** (connect).

> **Tip:** Useful for connecting developers directly to private resources such as an RDS database in a private subnet.
