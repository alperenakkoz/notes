# Route 53

**Amazon Route 53** is a scalable, highly available **Domain Name System (DNS)** web service offered by AWS—similar to a domain registrar/DNS provider like GoDaddy, with native integrations across AWS services.

With Route 53 you can:

- **Register** and manage domain names
- Create DNS record sets for domains and subdomains
- Implement complex traffic flows (e.g., blue/green deployments, failovers)
- Continuously monitor endpoints via **health checks**
- Resolve private VPC DNS names from outside AWS

## Key Features

### 1. [Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)

- **Simple Routing**: Default policy. Maps a single record to one or more IP addresses; if multiple values are specified, all are returned in random order and the client picks one.
- **Weighted Routing**: Distributes traffic across resources based on assigned weights (e.g., 70% / 30%).
- **Latency-Based Routing**: Routes traffic to the AWS Region that provides the lowest latency to the user.
- **Failover Routing**: Active/passive (primary/secondary) setup that directs traffic to a backup resource when the primary fails its health check.
- **Geolocation Routing**: Routes traffic based on the geographic location of the requestor (e.g., Europe users to EU servers).
- **Geoproximity Routing**: Routes traffic based on the geographic location of your resources and optionally shifts traffic using a **bias** value. Supported in both standard Route 53 records and Route 53 Traffic Flow.
- **Multivalue Answer Routing**: Returns up to **8 healthy records** selected at random. Similar to simple routing, but checks resource health.
- **IP-Based Routing**: Routes traffic based on the source IP address blocks (CIDRs) of incoming requests.

### 2. Health Checks

- Default interval is **30 seconds** (can be reduced to **10 seconds**).
- Integrates with **CloudWatch Alarms** to alert on unhealthy endpoints.
- Supports **calculated health checks** that monitor other health checks.
- Up to **50 health checks for AWS endpoints** per month are included at no charge (default account quota is 200 health checks); non-AWS endpoints and optional features (fast intervals, HTTPS, string matching) incur additional charges.

### 3. Integration with AWS Services

Seamlessly routes traffic to **Elastic Load Balancers (ELB)**, **S3 buckets**, **CloudFront**, **API Gateway**, and **EC2 instances**.

### 4. Traffic Flow

Visual editor for building complex, versioned **traffic policies** combining routing rules and health checks across regions. Paid feature (\$50/month per policy record).

### 5. [DNSSEC (DNS Security Extensions)](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-ksk.html)

IETF extension suite that cryptographically signs DNS responses so resolvers can verify they came from Route 53 and were not tampered with.

## Common Use Cases

- **Website Hosting** & **Load Balancing**
- **Hybrid Cloud**: Routes DNS between on-premises networks and AWS over VPN or Direct Connect.
- **Disaster Recovery**: Automated active/passive or active/active failover.
- **Global Applications**: Low-latency routing via latency, geolocation, or geoproximity policies.

## Pricing Components

1. **Hosted Zones & DNS Queries**: Monthly fee per hosted zone plus per-million query charges.
2. **Domain Registration**: Annual fee depending on the top-level domain (TLD).
3. **Health Checks**: Charged per health check (first 50 AWS endpoint checks/month are free).
4. **Traffic Flow**: \$50 per policy record per month.

## Hosted Zones

A **hosted zone** is a container for record sets scoped to a specific domain or subdomain:

- **Public Hosted Zones**: Route traffic from the internet.
- **Private Hosted Zones**: Route traffic within one or more Amazon VPCs.

## Record Sets

A collection of DNS records (updated in batches) that determine where to send traffic:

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

## Alias Records

Route 53 **Alias records** extend DNS by routing directly to AWS resources (and automatically tracking underlying IP changes). Unlike `CNAME`, Alias records work at the **zone apex** (e.g., `example.com`) and queries to AWS resources are free.

Common Alias targets (typically `A` or `AAAA` records):

- CloudFront distributions
- Elastic Beanstalk environments
- Elastic Load Balancers (ALB, NLB, CLB)
- S3 website endpoints
- Another record set in the same hosted zone
- VPC interface endpoints
- API Gateway custom regional endpoints

### Alias vs. CNAME & TTL (SAA-C03)

| Feature | Alias Record *(AWS-specific)* | CNAME Record *(Standard DNS)* |
| --- | --- | --- |
| **Zone Apex (`example.com`)** | **Yes** | **No** (subdomains only, e.g., `www.example.com`) |
| **Target** | Supported AWS resources (ELB, CloudFront, S3 website, API GW, Global Accelerator, another record in same zone) — **cannot** target an EC2 DNS name directly | Any hostname (AWS or external) |
| **Query Cost** | **Free** for AWS targets | Billed as standard DNS queries |
| **Health Checking** | Native `EvaluateTargetHealth` | Requires explicit Route 53 health check |
| **TTL** | Automatically managed by AWS | Configurable (lower TTL = faster failover propagation, higher DNS query volume/cost) |

**Failover Alias Example:**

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

## Route 53 Resolver

**Amazon Route 53 Resolver** provides bidirectional DNS resolution between your VPCs and on-premises networks.

> **Info:** Previously referred to as the **.2 resolver** or **Amazon DNS server**.

<figure><img src="../../.gitbook/assets/image (8).png" alt="Route 53 Resolver"><figcaption></figcaption></figure>

- **Inbound Resolver Endpoints**: Allow DNS queries from your on-premises network or another VPC into your VPC.
- **Outbound Resolver Endpoints**: Forward DNS queries from your VPC to your on-premises network or another VPC.

## Zonal Shift

Part of **Route 53 Application Recovery Controller (Route 53 ARC)** that shifts traffic away from an impaired Availability Zone to healthy AZs with a single action.

- Supported on **ALB** and **NLB** (with cross-zone load balancing disabled), **EC2 Auto Scaling groups**, and **Amazon EKS**.
- Not supported when an ALB is used as an endpoint in AWS Global Accelerator.
- A zonal shift for a load balancer targets a **single AZ** at a time.

## Route 53 Profiles

**Route 53 Profiles** let you define and share DNS configurations across multiple VPCs and AWS accounts, including:

- Private hosted zones
- Route 53 Resolver rules
- DNS Firewall rule groups
