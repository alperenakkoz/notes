# Route 53

**Amazon Route 53** is a scalable, highly available **Domain Name System (DNS)** web service offered by AWS—similar to a domain registrar/DNS provider like GoDaddy, with native integrations across AWS services.

## Core Capabilities & AWS Integrations

With Route 53 you can:

- **Register** and manage domain names.
- Create DNS record sets for domains and subdomains.
- Implement complex traffic flows (e.g., blue/green deployments, failovers).
- Continuously monitor endpoints via **health checks**.
- Resolve private VPC DNS names from outside AWS.
- Seamlessly route traffic to **Elastic Load Balancers (ELB)**, **S3 buckets**, **CloudFront**, **API Gateway**, and **EC2 instances**.

---

## Hosted Zones

A **hosted zone** is a container for record sets scoped to a specific domain or subdomain:

| Hosted Zone Type | Scope | Purpose |
| --- | --- | --- |
| **Public Hosted Zone** | Public internet | Routes traffic from the internet to your domain/subdomains |
| **Private Hosted Zone** | One or more Amazon VPCs | Routes internal DNS traffic within associated VPCs |

---

## DNS Record Sets & Record Types

A **record set** is a collection of DNS records (updated in batches) that determine where to send traffic:

| Type | Purpose |
| --- | --- |
| **A** | Maps a domain name to an IPv4 address |
| **AAAA** | Maps a domain name to an IPv6 address |
| **CAA** | Specifies which certificate authorities (CAs) can issue SSL/TLS certificates for the domain |
| **CNAME** | Points one domain name to another domain name (cannot be used at zone apex) |
| **DS** | Delegation Signer record used for DNSSEC validation between parent and child zones |
| **MX** | Specifies mail servers for receiving email |
| **NAPTR** | Supports complex rewriting rules (e.g., VoIP, SIP) |
| **NS** | Authoritative name servers for the hosted zone |
| **PTR** | Maps an IP address to a domain name (reverse DNS) |
| **SOA** | Administrative info about the zone (primary NS, refresh settings) |
| **SPF** | Authorized mail senders (deprecated as a standalone type; use `TXT` records) |
| **SRV** | Host and port for specific services (e.g., SIP, LDAP) |
| **TXT** | Arbitrary text data (domain verification, SPF, DKIM, DMARC) |

---

## Alias Records vs. CNAME Records

Route 53 **Alias records** extend DNS by routing directly to AWS resources (and automatically tracking underlying IP changes). Unlike `CNAME`, Alias records work at the **zone apex** (e.g., `example.com`) and queries to AWS resources are free.

### Comparison (SAA-C03)

| Feature | Alias Record *(AWS-specific)* | CNAME Record *(Standard DNS)* |
| --- | --- | --- |
| **Zone Apex (`example.com`)** | **Yes** | **No** (subdomains only, e.g., `www.example.com`) |
| **Target** | Supported AWS resources (ELB, CloudFront, S3 website, API GW, Global Accelerator, another record in same zone) — **cannot** target an EC2 DNS name directly | Any hostname (AWS or external) |
| **Query Cost** | **Free** for AWS targets | Billed as standard DNS queries |
| **Health Checking** | Native `EvaluateTargetHealth` | Requires explicit Route 53 health check |
| **TTL** | Automatically managed by AWS | Configurable (lower TTL = faster failover propagation, higher DNS query volume/cost) |

### Common Alias Targets

Typically created as `A` or `AAAA` Alias records pointing to:

- CloudFront distributions
- Elastic Beanstalk environments
- Elastic Load Balancers (ALB, NLB, CLB)
- S3 website endpoints
- Another record set in the same hosted zone
- VPC interface endpoints
- API Gateway custom regional endpoints

### Failover Alias Example

```json
{
  "Comment": "Create primary failover alias record",
  "Changes": [
    {
      "Action": "UPSERT",
      "ResourceRecordSet": {
        "Name": "app.example.com",
        "Type": "A",
        "SetIdentifier": "primary-region",
        "Failover": "PRIMARY",
        "AliasTarget": {
          "HostedZoneId": "Z35SXDOTRQ7X7K",
          "DNSName": "my-alb-1234567890.us-east-1.elb.amazonaws.com",
          "EvaluateTargetHealth": true
        },
        "HealthCheckId": "optional-health-check-id"
      }
    }
  ]
}
```

```bash
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1R8UBAEXAMPLE \
  --change-batch file://change-resource-record-sets.json
```

---

## [Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)

| Policy | How It Routes | Health Checks | Best For |
| --- | --- | --- | --- |
| **Simple** *(Default)* | Maps a single record to one or more IPs; if multiple values exist, all are returned in random order and the client picks one | No | Single-resource domains without health-check failover |
| **Multivalue Answer** | Returns up to **8 healthy records** selected at random | Yes | Simple client-side load balancing with health awareness |
| **Failover** | Active/passive (primary/secondary); directs traffic to secondary when primary fails its health check | Yes | Disaster recovery (DR) |
| **Weighted** | Distributes traffic proportionally by assigned weights (e.g., 70% / 30%) | Optional | Canary testing, A/B testing, blue/green deployments |
| **Latency-Based** | Routes traffic to the AWS Region providing the **lowest latency** to the user | Optional | Global low-latency applications |
| **Geolocation** | Routes based on the **geographic location of the user/requestor** (e.g., EU users → EU servers) | Optional | Content localization, compliance/data residency |
| **Geoproximity** | Routes based on the **geographic location of resources** and optionally shifts traffic using a **bias** value (supported in both standard Route 53 records and Traffic Flow) | Optional | Shifting traffic across geographic boundaries |
| **IP-Based** | Routes traffic based on the **source IP address blocks (CIDRs)** of incoming requests | Optional | ISP/network-specific routing optimization |

---

## Health Checks & Traffic Flow

### Health Checks

- **Intervals**: Default is **30 seconds** (fast interval can be reduced to **10 seconds**).
- **CloudWatch integration**: Integrates with **CloudWatch Alarms** to alert on unhealthy endpoints.
- **Calculated health checks**: Monitor the combined status of multiple other health checks.
- **Quotas & free tier**: Up to **50 health checks for AWS endpoints** per month are included at no charge (default account quota is **200 health checks**); non-AWS endpoints and optional features (fast intervals, HTTPS, string matching) incur additional charges.

### Route 53 Traffic Flow

Visual editor for building complex, versioned **traffic policies** combining routing rules and health checks across Regions. Paid feature (**\$50/month per policy record**).

---

## Hybrid DNS & Multi-Account Management

### Route 53 Resolver

**Amazon Route 53 Resolver** provides bidirectional DNS resolution between your VPCs and on-premises networks.

> **Note:** Previously referred to as the **.2 resolver** or **Amazon DNS server**.

<figure><img src="../../.gitbook/assets/image (8).png" alt="Route 53 Resolver"><figcaption></figcaption></figure>

| Endpoint Type | Direction | Purpose |
| --- | --- | --- |
| **Inbound Resolver Endpoint** | On-premises / other VPC → Your VPC | Allows external DNS queries to resolve private records inside your VPC |
| **Outbound Resolver Endpoint** | Your VPC → On-premises / other VPC | Forwards DNS queries from your VPC to on-premises DNS servers or another VPC |

### Route 53 Profiles

**Route 53 Profiles** let you define and share DNS configurations across multiple VPCs and AWS accounts, including:

- Private hosted zones
- Route 53 Resolver rules
- DNS Firewall rule groups

---

## Security & Resilience

### [DNSSEC (DNS Security Extensions)](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-ksk.html)

IETF extension suite that cryptographically signs DNS responses so resolvers can verify they came from Route 53 and were not tampered with.

### Zonal Shift

Part of **Route 53 Application Recovery Controller (Route 53 ARC)** that shifts traffic away from an impaired Availability Zone to healthy AZs with a single action.

- **Supported targets**: **ALB** and **NLB** (with cross-zone load balancing disabled), **EC2 Auto Scaling groups**, and **Amazon EKS**.
- **Scope**: A zonal shift for a load balancer targets a **single AZ** at a time.
- **Limitation**: Not supported when an ALB is used as an endpoint in AWS Global Accelerator.

---

## Common Use Cases & Pricing

### Common Use Cases

- **Website Hosting** & **Load Balancing**
- **Hybrid Cloud**: Routes DNS between on-premises networks and AWS over VPN or Direct Connect.
- **Disaster Recovery**: Automated active/passive or active/active failover.
- **Global Applications**: Low-latency routing via latency, geolocation, or geoproximity policies.

### Pricing Components

| Component | Billing Model |
| --- | --- |
| **Hosted Zones & DNS Queries** | Monthly fee per hosted zone plus per-million query charges |
| **Domain Registration** | Annual fee depending on the top-level domain (TLD) |
| **Health Checks** | Charged per health check (first 50 AWS endpoint checks/month are free) |
| **Traffic Flow** | \$50 per policy record per month |
