# Route 53

**Amazon Route 53** is a **scalable and highly available Domain Name System (DNS)** web service offered by AWS. Think of it like GoDaddy but with integrations with AWS Services.

You can:

* **Register** and manage domains
* Create various record sets on a domain
* Implement complex traffic flows eg. blue/green deployment, failovers
* Continuously monitor record via health checks
* Resolve VPC's outside of AWS

**Key Features of Amazon Route 53:**

1. [**Routing Policies**](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html):
   * Route 53 supports several **routing policies** to control how traffic is directed to your resources. Some of the popular routing policies are:
     * **Simple Routing**: Default routing policy.
       * 1 record and provide multiple IP addresses.
       * When multiple values specified for a record, will return all values back to user in a **random order**. Picks one at random.
     * **Weighted Routing**: Distributes traffic across multiple resources based on weights (e.g., 70% to one resource, 30% to another).
     * **Latency-Based Routing**: Routes traffic to the resource that provides the lowest latency to the user **based on region**. Requires a latency resource record to be set for the EC2 or ELB resource that hosts your application in each region.
     * **Failover Routing**: Directs traffic to a backup resource when the primary resource is unavailable. Active / Passive , Primary/ Secondary.
     * **Geolocation Routing**: Routes traffic based on the geographic location of the requestor (e.g., send traffic from Europe to servers in Europe).
     * **Geoproximity Routing**: Routes traffic based on the location of your resources and, optionally, shift traffic from resources in one location to resources in another.
       * You can route more or less traffic to a specific resource by specifying a **Bias** value.
       * Y**ou must use Route 53 Traffic flow for geoproximity.**
     * **Multi-value Answer Routing:** responds to DNS queries with up to eight healthy records selected at random.
       * Multiple values can be specified for almost any record. Route 53 automatically performs health checks on resources and only returns values of ones deemed healthy.
       * Similar to simple routing but has health check for record set resources.
     * **IP-based routing policy** – Use when you want to route traffic based on the location of your users, and have the IP addresses that the traffic originates from.
2. **Health Checks**:
   * By default every 30s. Can be reduced to 10s.
   * A CloudWatch Alarm can be created to alert you of status unhealthy.
   * A health check can **monitor other health checks** to create a chain of reactions.
   * Can create up to 50 health checks for AWS endpoints within or linked to the same AWS account.
   * Non-AWS endpoint more expensive.
3. **Integration with Other AWS Services**:
   * Route 53 integrates seamlessly with AWS resources like **Elastic Load Balancers (ELB)**, **S3 buckets**, **CloudFront**, and **EC2 instances**. This makes it simple to set up DNS records that point to your AWS services.
4. **Traffic Flow**:
   * Amazon Route 53 Traffic Flow allows you to create and manage sophisticated routing configurations for your DNS records. It provides a visual editor for creating **traffic policies** based on routing rules and health checks, simplifying traffic management across multiple regions and resources. It's supports versioning. Not free and expensive.
5. **DNSSEC (DNS Security Extensions)**:
   * DNSSEC are a suite of extension specifications by the IETF for **securing data exchanged in the DNS in IP networks.**
   * DNSSEC signing lets DNS resolvers validate that a DNS response came from Route 53 and has not been tampered with.

[https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-ksk.html](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/dns-configuring-dnssec-ksk.html)

***

#### **Common Use Cases for Route 53**:

1. **Website Hosting**:
2. **Load Balancing**
3. **Hybrid Cloud**:
   * Route 53 enables hybrid cloud architectures by routing traffic between **on-premises resources** and AWS services. It can be used to facilitate **VPN-based** or **Direct Connect-based** connectivity.
4. **Disaster Recovery**
5. **Global Applications**:
   * For global applications, you can use **geolocation** or **geoproximity routing** to route users to the closest AWS region, ensuring better performance and lower latency.

***

#### **Amazon Route 53 Pricing**:

Route 53 pricing is based on the following key components:

1. **DNS Queries**:
   * You're charged based on the number of DNS queries Route 53 handles for your domain. There are different price tiers based on the volume of queries.
2. **Domain Registration**:
   * Route 53 charges an annual fee for domain name registration, which varies depending on the domain's top-level domain (TLD).
3. **Health Checks**:
   * You incur a cost for each health check that you configure. Additionally, there is a charge for checking the health of resources such as EC2 instances or load balancers.
4. **Traffic Flow**:
   * If you use Route 53 Traffic Flow for advanced routing, there are charges based on the number of policies and rule evaluations. 50 USD per policy record / month

***

#### Hosted Zone

A hosted zone is a **container for record sets,** scoped to route traffic for a specific domain or **subdomains**.

* Public hosted zones : How you want to route traffic inbound from the Internet
* Private hosted zones: How you want to route traffic inbound within an Amazon VPC.

#### Record Sets

Record sets are a collection of records which determine where to send traffic. Changed in batch.

Supported ones;

* **A record type:** Maps a domain name to an IPv4 address.
* **AAAA record type:** Maps a domain name to an IPv6 address.
* **CAA record type:** Specifies which certificate authorities (CAs) are allowed to issue SSL/TLS certificates for the domain.
* **CNAME record type:** Points one domain name to another domain name (an alias).
* **DS record type:** Provides the Delegation Signer info used for DNSSEC validation between parent and child zones.
* **MX record type:** Specifies the mail servers responsible for receiving email for the domain.
* **NAPTR record type:** Supports more complex rewriting rules for applications like VoIP or SIP-based services.
* **NS record type:** Specifies the authoritative name servers for the domain.
* **PTR record type:** Maps an IP address to a domain name (used for reverse DNS lookups).
* **SOA record type:** Contains administrative information about the zone, including the primary name server and refresh settings.
* **SPF record type:** Lists which mail servers are permitted to send email on behalf of the domain (now typically stored in TXT records).
* **SRV record type:** Defines the location (host and port) of specific services, such as SIP or LDAP servers.
* **TXT record type:** Holds arbitrary text data, commonly used for verification, SPF, DKIM, and security policies.

#### Alias Record

AWS has its own special Alias Record which extends DNS functionality. It will route traffic to specific AWS resources. Alias Records are smart where they can detect the change of an IP address and continuously keep that endpoint pointed to the correct resource.

Alias records are type a records with the Alias Target configured. Alias target can point to:

* CloudFront
* Elastic Beanstalk
* ELB
* S3 website endpoint
* Resource record set
* VPC endpoint
* API gateway endpoint custom regional API

**Failover Alias Syntax**:

```json
{
  "Comment": "optional comment about the changes in this change batch request",
  "Changes": [
    {
      "Action": "CREATE"|"DELETE"|"UPSERT",
      "ResourceRecordSet": {
        "Name": "DNS domain name",
        "Type": "SOA"|"A"|"TXT"|"NS"|"CNAME"|"MX"|"PTR"|"SRV"|"SPF"|"AAAA",
        "SetIdentifier": "unique description for this resource record set",
        "Failover": "PRIMARY" | "SECONDARY",
        "AliasTarget": {
          "HostedZoneId": "hosted zone ID for your CloudFront distribution, Amazon S3 bucket, Elastic Load Balancing load balancer, or Amazon Route 53 hosted zone",
          "DNSName": "DNS domain name for your CloudFront distribution, Amazon S3 bucket, Elastic Load Balancing load balancer, or another resource record set in this hosted zone",
          "EvaluateTargetHealth": true|false
        },
        "HealthCheckId": "optional ID of an Amazon Route 53 health check"
      }
    },
    {...}
  ]
}

```

```bash
aws route53 change-resource-record-sets \
--hosted-zone-id Z1R8UBAEXAMPLE \
--change-batch file://C:\awscli\route53\change-resource-record-sets.json
```

***

#### Route 53 Resolver

Amazon Route 53 Resolver is a DNS server that allows you to resolve DNS queries between your on-premise network and your VPC.&#x20;

> other names previously: **.2 resolver** and **Amazon DNS server**

<figure><img src="../../.gitbook/assets/image (8).png" alt=""><figcaption></figcaption></figure>

**Inbound Resolver Endpoints :** Allow DNS queries to your VPC from your on-premises network or another VPC.

**Outbound Resolver Endpoints :** Allow DNS queries from your VPC to your on-premises network or another VPC.

#### Zonal Shift

is a capability in Route 53 Application Recovery Controller (Route 53 ARC)

> Shifts a load balancer resource away from **an impaired Availability Zone to healthy AZ** with a single action.

* Zonal shifts are only supported on ALB and NLB with cross-zone load balancing turned off.
* Zonal shifts isn't supported when you use ALB as an accelerator endpoint in AWS Global Accelerator.
* You can start a zonal shift for a specific load balancer only for a single AZ. You can't start a zonal shift for multiple AZs.

#### Route 53 Profiles

Route 53 Profiles, lets you apply and manage DNS-related Route 53 configurations across many VPCs and in different AWS account. Resources;

* Private hosted zones
* Route 53 resolver rules
* DNS Firewall rule groups
