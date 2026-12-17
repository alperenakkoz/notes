# AWS Network Firewall

A stateful, managed network firewall and **intrusion detection and prevention system (IDS/IPS)** for Amazon VPCs. See the [AWS Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html).

## Protected VPC Perimeters

Filters inbound and outbound traffic at the perimeter of your VPC across:

- **Internet Gateways (IGW)**
- **NAT Gateways**
- **AWS Site-to-Site VPN**
- **AWS Direct Connect**

## Rule Engines: Stateless vs. Stateful Rule Groups

| Feature | Stateless Rule Group | Stateful Rule Group |
| --- | --- | --- |
| **Inspection Depth** | Fast **5-tuple** packet filtering (source/dest IP, port, protocol) | Deep packet inspection (DPI), domain lists, and protocol inspection |
| **Engine / Compatibility** | Standard stateless packet rules | **[Suricata](https://suricata.io/)-compatible IPS** rules, custom/AWS-managed domain lists, stateful protocol detection |
| **Typical Use** | High-speed allow/drop/forward decisions on packet headers | Blocking malicious domains, filtering HTTPS/SSH regardless of port, IPS threat prevention |

## Architecture & Deployment Patterns (SAA-C03)

AWS Network Firewall is built on **Gateway Load Balancer (GWLB)** under the hood and provisions firewall endpoints in dedicated **firewall subnets** (one per AZ for high availability).

### 1. Distributed Deployment (Per-VPC)

Traffic is steered through the firewall endpoints using **VPC route tables** (including **IGW Ingress Routing** for inbound traffic):

```text
Internet ──► IGW (Ingress Route) ──► Firewall Subnet (NFW Endpoint) ──► Public/Private Subnets
```

### 2. Centralized Deployment (Multi-VPC)

Inspect traffic centrally across multiple VPCs via an **Inspection VPC** attached to an **AWS Transit Gateway**:

```text
Spoke VPCs ──► Transit Gateway ──► Inspection VPC (Firewall Subnets / NFW Endpoints) ──► IGW / Other VPCs
```

### Multi-Account Management

- Manage firewall policies and deployments centrally across multiple accounts in an AWS Organization using **AWS Firewall Manager**.

## Common Use Cases

- Allow outbound traffic only to approved AWS service domains or IP endpoints (e.g., Amazon S3).
- Block access to known malicious domains using custom or AWS-managed domain lists.
- Perform **deep packet inspection (DPI)** on VPC traffic.
- Use stateful protocol detection to filter protocols (such as HTTPS or SSH) regardless of which port is used.
