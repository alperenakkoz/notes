# Load Balancer

A **load balancer** (hardware or software) accepts incoming traffic and distributes it across multiple targets based on configured rules.

> **Note:** **Elastic Load Balancing (ELB)** is AWS's managed suite of load balancers for distributing traffic across EC2, EKS, ECS, Fargate, Lambda, and IP targets.

## Core Components

```text
Client ──► Listener (Protocol + Port) ──► [Rules (ALB only)] ──► Target Group ──► Backend Targets
```

- **Listeners**: Evaluate incoming traffic matching a configured protocol and port (commonly port `443` for HTTPS or `80` for HTTP).
- **Rules (ALB only)**: Invoked by listeners to decide how to route HTTP/HTTPS requests (e.g., path-based or host-based forwarding to a target group), since ALB operates at OSI Layer 7.
- **Target Groups (ALB, NLB, GWLB)**: Logical groupings of targets such as EC2 instances, IP addresses, or Lambda functions. *(Classic Load Balancer registers EC2 instances directly without target groups.)*

---

## ELB Types Comparison

| Feature | Application Load Balancer (ALB) | Network Load Balancer (NLB) | Gateway Load Balancer (GWLB) | Classic Load Balancer (CLB) *(Legacy)* |
| --- | --- | --- | --- | --- |
| **OSI Layer** | Layer 7 (Application) | Layer 4 (Transport) | Layer 3 (Network) + Layer 4 | Layer 4 & Layer 7 |
| **Protocols** | HTTP, HTTPS, WebSockets, HTTP/2, gRPC | TCP, UDP, TLS | IP packets via **GENEVE** (port `6081`) | HTTP, HTTPS, TCP, SSL |
| **IP Addressing** | Dynamic DNS hostname only | **Static IP per AZ** (supports Elastic IPs) | Endpoint-based (GWLB Endpoint) | Dynamic DNS hostname |
| **Target Registration** | Target Groups (EC2, IP, Lambda) | Target Groups (Instance ID, IP, **ALB**) | Target Groups (virtual appliances) | Direct EC2 instances (no target groups) |
| **Client IP Preservation** | Via `X-Forwarded-For` header (L4 sees ALB private IP) | Native (instance targets) or **PROXY Protocol v2** (IP/ALB targets) | Transparent L3/L4 forwarding | `X-Forwarded-For` (HTTP/S) |
| **Sticky Sessions** | Cookies (LB-generated or app-generated) | Source IP affinity (Layer 4) | N/A | Cookies (HTTP/HTTPS) |
| **Cross-Zone Default** | Always enabled at LB level (can disable per target group) | Disabled by default | Disabled by default | Disabled via CLI/API; enabled in Console |
| **Best For** | Web apps, microservices, path/host routing, WAF/Cognito | Ultra-low latency, millions of RPS, static IPs, TCP/UDP | Third-party firewalls, IDS/IPS, DPI appliances | Legacy workloads only (use ALB/NLB for new apps) |

---

## 1. Application Load Balancer (ALB)

**OSI Layer 7 (Application Layer)** — Ideal for web applications, HTTP/HTTPS traffic, and advanced content-based routing.

- **Request routing**: Route by URL path, hostname, HTTP headers, query strings, or source IP.
- **Protocols**: Supports HTTP/HTTPS, WebSockets, HTTP/2, and gRPC.
- **Routing algorithms**: Uses **round-robin** by default (also supports least outstanding requests and weighted random).
- **Sticky sessions**: Supported via **cookies** (load balancer-generated or application-generated).
- **Client IP forwarding**: Passes original client IP, protocol, and port to targets via **`X-Forwarded-For`**, `X-Forwarded-Proto`, and `X-Forwarded-Port` headers (targets see the ALB's private IP at Layer 4).
- **SNI (Server Name Indication)**: Serves **multiple SSL/TLS certificates** for different domains on a single HTTPS listener.
- **Authentication**: Integrates with **Amazon Cognito** and OIDC providers to authenticate users at the load balancer.
- **Mutual TLS (mTLS)**: Supports client X.509 certificate authentication in:
  - **Passthrough mode**: Forwards the client certificate to backend targets.
  - **Verify mode**: Validates against a trust store and forwards `X-Amzn-Mtls-*` headers.
- **Security & caching integrations**: Integrates with **AWS WAF** (OWASP protection), **AWS Certificate Manager (ACM)** for SSL/TLS certificates, and **Amazon CloudFront** for global caching.
- **Static IP workaround**: Accessed via DNS hostname only. If you need static IP addresses, place an **NLB** (with an ALB target group) or [AWS Global Accelerator](https://aws.amazon.com/global-accelerator/) in front of the ALB.

---

## 2. Network Load Balancer (NLB)

**OSI Layer 4 (Transport Layer)** — Built for ultra-low latency and high throughput, capable of handling **millions of requests per second** for **TCP, UDP, and TLS** traffic.

- **Static IP**: Provides a static IP per Availability Zone (and supports assigning Elastic IPs).
- **Target types**: Instance IDs, IP addresses, or an **Application Load Balancer** (combining static IPs with L7 routing).
- **Client IP preservation**: Preserves the original client source IP address natively (instance targets) or via **PROXY Protocol v2** (optional for IP/ALB targets).
- **TLS & SNI**: Supports **SNI** on TLS listeners and native **mTLS** verification against a trust store.
- **Security Groups**: Supports attaching **Security Groups** (must be associated at creation time).
- **Sticky sessions**: Supported at Layer 4 via **source IP affinity**.
- **Health checks**: Lightweight TCP, HTTP, or HTTPS health checks.
- **Cross-zone load balancing**: Supported, but **disabled by default**.
- **Global availability**: Can be paired with [AWS Global Accelerator](https://aws.amazon.com/global-accelerator/).

---

## 3. Gateway Load Balancer (GWLB)

**OSI Layer 3 (Network Layer) + Layer 4** — Designed to deploy, scale, and manage third-party **virtual network appliances** such as **firewalls**, **intrusion detection/prevention systems (IDS/IPS)**, and **deep packet inspection** tools using the **GENEVE** protocol (port `6081`).

---

## 4. Classic Load Balancer (CLB) *(Legacy)*

**OSI Layer 4 (TCP/SSL) & Layer 7 (HTTP/HTTPS)** — Previous-generation load balancer. AWS recommends using **ALB** or **NLB** for new workloads.

- Registers EC2 instances directly (no target groups).
- Supports HTTP/HTTPS and TCP/SSL listeners.
- **Sticky sessions**: Supported via **cookies** for HTTP/HTTPS listeners.

---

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

---

## Connection Draining / Deregistration Delay

Prevents dropping active in-flight requests when a target is deregistered or becomes unhealthy:

- **ALB & NLB**: Configured per target group as **Deregistration Delay** (default **300 seconds**; configurable from `0` to `3,600` seconds).
- **CLB**: Called **Connection Draining**.
- Setting a lower value speeds up deployments and scale-in; setting `0` disables draining immediately.
