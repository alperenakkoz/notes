# AWS Network Firewall

It's a stateful, managed, network firewall and IDS/IPS for VPCs.

Filter outbound and inbound traffic at the perimeter of your VPC:

* IGW traffic
* NAT Gateway
* VPN
* Amazon Direct Connect

[Suricata](https://suricata.io/)

Use-cases:

* Pass traffic through only from known AWS service domains or IP address endpoints. eg S3
* Use custome lists of known bad domains to limit the types of domain names that your apps can access
* perform deep packet inspection
* use stateful protocol detection to filter protocols like HTTPS or an indepedent port is used
