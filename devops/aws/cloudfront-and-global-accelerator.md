# CloudFront & Global Accelerator

Both services improve global performance using the AWS Edge Network, but they operate at different OSI layers and solve different problems.

## 1. Amazon CloudFront

**Amazon CloudFront** is a global **Content Delivery Network (CDN)** that caches static and dynamic content at **Edge Locations** (and Regional Edge Caches) worldwide to reduce latency and offload origin servers.

```text
Viewer ──► Edge Location ──► Regional Edge Cache ──► [Origin Shield] ──► Origin (S3 / ALB / Custom)
```

### Origins

| Origin Type | Details |
| --- | --- |
| **Amazon S3** | Serve static assets/websites globally. Use **Origin Access Control (OAC)** *(modern replacement for legacy OAI)* with an S3 bucket policy so users cannot bypass CloudFront to access the bucket directly |
| **Custom Origin (HTTP/HTTPS)** | **ALB**, **NLB**, **EC2**, **API Gateway**, or any external HTTP server |
| **Origin Groups** | Configure primary and secondary origins for **Origin Failover** on specified HTTP 4xx/5xx status codes |

### Caching & Performance

- **Cache Behaviors & Policies**: Route different URL paths (e.g., `/images/*` vs. `/api/*`) to different origins with custom TTLs, headers, cookies, and query string caching keys.
- **Origin Shield**: Optional centralized caching layer in front of your origin that collapses requests from all Regional Edge Caches to maximize cache hit ratio and reduce origin load.
- **Cache Invalidation**: Force-remove cached objects before TTL expires (or version filenames like `app.v2.js` to avoid invalidation charges).

### Access Control & Security

- **HTTPS & Certificates**: Enforces HTTPS between viewers and CloudFront (and CloudFront to origins) using **AWS Certificate Manager (ACM)** certificates provisioned in **`us-east-1`**.
- **Geo-Restriction**: Allowlist or blocklist viewers by country at the distribution level.
- **WAF & Shield**: Native integration with **AWS WAF** and **AWS Shield**.
- **Field-Level Encryption**: Encrypts sensitive POST form fields (e.g., credit cards) at the edge using an asymmetric public key so only authorized backend services with the private key can decrypt them.

#### Private Content: Signed URLs vs. Signed Cookies

Managed using **CloudFront Key Groups** (public keys uploaded via IAM/CloudFront API, replacing legacy root-only CloudFront key pairs).

| Feature | Signed URL | Signed Cookies |
| --- | --- | --- |
| **Scope** | Grants access to a **single file** | Grants access to **multiple files** without changing URLs |
| **Client Compatibility** | Works across any client | Requires clients that support HTTP cookies |
| **Typical Use Case** | Single paid download or private media file | HLS video segments or subscriber portal assets |

### Edge Compute: CloudFront Functions vs. Lambda@Edge

| Feature | CloudFront Functions | Lambda@Edge |
| --- | --- | --- |
| **Runtime** | JavaScript (ECMAScript 5.1 compliant) | Node.js, Python |
| **Execution Location** | CloudFront Edge Locations | Regional Edge Caches |
| **Triggers** | Viewer Request, Viewer Response | Viewer Request/Response, Origin Request/Response |
| **Max Execution Time** | < 1 ms | 5s (viewer) / 30s (origin) |
| **Network / Filesystem Access** | No | Yes (can call external APIs/AWS services) |
| **Use Cases** | Header manipulation, URL rewrites/redirects, JWT verification, cache key normalization | Complex auth, dynamic image resizing, A/B testing with external lookups |

### Logging

| Log Type | Delivery Destination | Latency |
| --- | --- | --- |
| **Standard Access Logs** | Amazon S3 | Batch delivery |
| **Real-Time Logs** | Amazon Kinesis Data Streams | Within seconds |

---

## 2. AWS Global Accelerator

**AWS Global Accelerator** improves global application availability and performance by routing user traffic over the **AWS global network backbone** instead of the congested public internet.

```text
User ──► Nearest AWS Edge (2 Static Anycast IPs) ──► AWS Global Backbone ──► Endpoint Group (ALB / NLB / EC2 / EIP)
```

### Key Features

- **Anycast Static IPs**: Provides **2 static Anycast IPv4 addresses** (or dual-stack) announced from AWS edge locations—traffic enters the nearest edge location and travels over the AWS backbone to your optimal Region.
- **Endpoint Groups & Health Checks**: Routes to **ALB**, **NLB**, **EC2 instances**, or **Elastic IPs** across one or more Regions, with continuous health checks and fast regional failover (typically **< 30 seconds**, no DNS TTL caching delay).
- **Traffic Dials & Weights**: Gradually shift traffic between Regions (**traffic dials**) or individual endpoints (**weights**) for blue/green deployments and disaster recovery.
- **Supported Protocols**: Any **TCP** or **UDP** workload (HTTP/HTTPS, gaming, IoT, VoIP), preserving client source IP on supported endpoints.

---

## 3. CloudFront vs. Global Accelerator

| Feature | Amazon CloudFront | AWS Global Accelerator |
| --- | --- | --- |
| **Layer / Protocols** | Layer 7 (HTTP / HTTPS / WebSocket) | Layer 4 (TCP / UDP) |
| **Caching** | Caches static & dynamic content at Edge Locations | **No caching** — proxies packets directly to origin |
| **IP Addresses** | Dynamic edge IPs (use DNS CNAME/Alias) | **2 static Anycast IP addresses** |
| **Failover** | Origin Groups (HTTP 4xx/5xx) | Continuous health checks across Regions (< 30s, no DNS TTL delay) |
| **Best For** | Websites, media streaming, static assets, cacheable APIs | Non-HTTP workloads (gaming, IoT, VoIP), apps requiring static IPs, instant multi-Region failover |
