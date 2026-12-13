# AWS Network Firewall

A stateful, managed network firewall and **intrusion detection and prevention system (IDS/IPS)** for Amazon VPCs. See the [AWS Network Firewall Developer Guide](https://docs.aws.amazon.com/network-firewall/latest/developerguide/what-is-aws-network-firewall.html).

Filters inbound and outbound traffic at the perimeter of your VPC across:

- Internet Gateways (IGW)
- NAT Gateways
- AWS Site-to-Site VPN
- AWS Direct Connect

Supports both **stateless** (fast 5-tuple packet filtering) and **stateful** ([Suricata](https://suricata.io/)-compatible IPS, domain list, and protocol inspection) rule groups.

## Architecture & Deployment Pattern (SAA-C03)

- Built on **Gateway Load Balancer (GWLB)** under the hood—provisions firewall endpoints in dedicated **firewall subnets** (one per AZ for high availability).
- Traffic is steered through the firewall endpoints using **VPC route tables** (including **IGW Ingress Routing** for inbound traffic) or centrally across multiple VPCs via an **Inspection VPC** attached to an **AWS Transit Gateway**.
- Managed across multiple accounts in an Organization using **AWS Firewall Manager**.

## Common Use Cases

- Allow outbound traffic only to approved AWS service domains or IP endpoints (e.g., S3).
- Block access to known malicious domains using custom or AWS-managed domain lists.
- Perform **deep packet inspection (DPI)** on VPC traffic.
- Use stateful protocol detection to filter protocols (such as HTTPS or SSH) regardless of which port is used.
