# Load Balancer

A **load balancer** (hardware or software) accepts incoming traffic and distributes it across multiple targets based on configured rules.

> **Info:** **Elastic Load Balancing (ELB)** is AWS's managed suite of load balancers for distributing traffic across EC2, EKS, ECS, Fargate, Lambda, and IP targets.

## Core Components

- **Listeners**: Evaluate incoming traffic matching a configured protocol and port (commonly port `443` for HTTPS or `80` for HTTP).
- **Rules (ALB only)**: Invoked by listeners to decide how to route HTTP/HTTPS requests (e.g., path-based or host-based forwarding to a target group), since ALB operates at OSI Layer 7.
- **Target Groups (ALB, NLB, GWLB)**: Logical groupings of targets such as EC2 instances, IP addresses, or Lambda functions. *(Classic Load Balancer registers EC2 instances directly without target groups.)*

## Cross-Zone Load Balancing

- **Enabled**: Each load balancer node distributes traffic evenly across registered targets in **all enabled Availability Zones**.
- **Disabled**: Each load balancer node distributes traffic only to registered targets in **its own Availability Zone**.

| Load Balancer | Default Setting |
| --- | --- |
| **ALB** | Always enabled at load balancer level (can be disabled per target group) |
| **NLB** | Disabled by default |
| **GWLB** | Disabled by default |
| **CLB** | Disabled via CLI/API; enabled by default in the AWS Console |

<figure><img src="../../.gitbook/assets/cross_zone_load_balancing_enabled.png" alt="Cross-zone load balancing enabled"><figcaption><p>Enabled</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/cross_zone_load_balancing_disabled.png" alt="Cross-zone load balancing disabled"><figcaption><p>Disabled</p></figcaption></figure>

## 1. Application Load Balancer (ALB)

**Layer: Application Layer (OSI Layer 7)**

Ideal for web applications, HTTP/HTTPS traffic, and advanced content-based routing.

- **Request Routing**: Route by URL path, hostname, HTTP headers, query strings, or source IP.
- **Protocols**: Supports HTTP/HTTPS, WebSockets, HTTP/2, and gRPC.
- **Authentication**: Integrates with **Amazon Cognito** and OIDC providers to authenticate users at the load balancer.
- **Mutual TLS (mTLS)**: Supports client X.509 certificate authentication in **passthrough** mode (forwards certificate to targets) or **verify** mode (validates against a trust store and forwards `X-Amzn-Mtls-*` headers).
- **Hostname Only**: Accessed via DNS hostname. If you need static IP addresses, place an **NLB** (with an ALB target group) or [AWS Global Accelerator](https://aws.amazon.com/global-accelerator/) in front of the ALB.
- **Security & Caching**: Integrates with **AWS WAF** (OWASP protection), **AWS Certificate Manager (ACM)** for SSL/TLS certificates, and **Amazon CloudFront** for global caching.
- **Routing Algorithm**: Uses **round-robin** by default (also supports least outstanding requests and weighted random).
- **Sticky Sessions**: Supported via **cookies** (load balancer-generated or application-generated).
- **Client IP & SNI**: Passes the original client IP, protocol, and port to targets via **`X-Forwarded-For`**, `X-Forwarded-Proto`, and `X-Forwarded-Port` headers (targets see the ALB's private IP at Layer 4). Supports **SNI (Server Name Indication)** to serve **multiple SSL/TLS certificates** for different domains on a single HTTPS listener.

## 2. Network Load Balancer (NLB)

**Layer: Transport Layer (OSI Layer 4)**

Built for ultra-low latency and high throughput—capable of handling **millions of requests per second** for **TCP, UDP, and TLS** traffic.

- **Static IP**: Provides a static IP per Availability Zone (and supports assigning Elastic IPs).
- **Client IP Preservation**: Preserves the original client source IP address natively (instance targets) or via **PROXY Protocol v2** (optional for IP/ALB targets). Also supports **SNI** on TLS listeners.
- **Security Groups**: Supports attaching **Security Groups** (must be associated at creation time).
- **Mutual TLS (mTLS)**: Supports native mTLS verification on TLS listeners against a trust store.
- **Target Types**: Instance IDs, IP addresses, or an **Application Load Balancer** (for static IPs + L7 routing).
- **Global Availability**: Can be paired with [AWS Global Accelerator](https://aws.amazon.com/global-accelerator/).
- **Cross-Zone Load Balancing**: Supported, but **disabled by default**.
- **Health Checks**: Lightweight TCP, HTTP, or HTTPS health checks.
- **Sticky Sessions**: Supported at Layer 4 via **source IP affinity**.

## 3. Classic Load Balancer (CLB)

**Layer: Layer 4 (TCP/SSL) & Layer 7 (HTTP/HTTPS)** *(Legacy)*

The previous-generation load balancer. AWS recommends using **ALB** or **NLB** for new workloads.

- Registers EC2 instances directly (no target groups).
- Supports HTTP/HTTPS and TCP/SSL listeners.
- **Sticky Sessions**: Supported via **cookies** for HTTP/HTTPS listeners.

## 4. Gateway Load Balancer (GWLB)

**Layer: Network Layer (OSI Layer 3) + Layer 4**

Designed to deploy, scale, and manage third-party **virtual network appliances** such as **firewalls**, **intrusion detection/prevention systems (IDS/IPS)**, and **deep packet inspection** tools using the GENEVE protocol (port `6081`).

## Connection Draining / Deregistration Delay

Prevents dropping active in-flight requests when a target is deregistered or becomes unhealthy:

- **ALB & NLB**: Configured per target group as **Deregistration Delay** (default **300 seconds**; configurable from `0` to `3,600` seconds).
- **CLB**: Called **Connection Draining**.
- Setting it lower speeds up deployments/scale-in; setting `0` disables draining immediately.
