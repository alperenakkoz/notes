# VPN

A **VPN (Virtual Private Network)** extends a private network over a public network (such as the internet) through an encrypted tunnel, protecting data in transit, masking the client's public IP address, and enabling secure remote access to internal resources.

## Common VPN Protocols

| Protocol | Transport / Typical Port | Performance | Security Status | Best Use Case |
| --- | --- | --- | --- | --- |
| **WireGuard** | UDP (`51820`) | Very high (kernel-space, minimal overhead) | Modern, strong, small auditable codebase | Modern site-to-site, remote access, and mesh VPNs (e.g., Tailscale, NetBird). |
| **IPsec (with IKEv2)** | UDP (`500`, `4500`) + ESP | High (often hardware-accelerated) | Strong (when configured with modern ciphers) | Enterprise site-to-site VPNs, native OS/mobile VPN clients. |
| **OpenVPN (SSL/TLS)** | UDP or TCP (`1194` or `443`) | Moderate | Strong, mature, widely audited | Firewall-friendly remote access (can run over TCP `443`). |
| **PPTP** | TCP (`1723`) + GRE | Fast | **Deprecated / insecure** | Avoid—known cryptographic weaknesses make it trivial to break. |

> **Warning:** Avoid **PPTP** and unencrypted **L2TP** (without IPsec). For new deployments, prefer **WireGuard** or **IPsec/IKEv2**.

> **Tip:** Modern **overlay / mesh VPNs** (such as Tailscale, Headscale, and NetBird) build on top of **WireGuard** to add automated key distribution, NAT traversal, and identity-based access control without manual firewall port forwarding.

## VPN vs. Proxy Server

| Aspect | VPN | Proxy Server |
| --- | --- | --- |
| **Scope** | OS / network level—routes all device traffic (or configured subnets via split tunneling). | Application level—typically configured per browser or app (HTTP/SOCKS5). |
| **Encryption** | Encrypts all traffic inside the tunnel. | Usually does **not** add an extra tunnel encryption layer (relies on HTTPS/TLS of the underlying request). |
| **Primary Use** | Privacy, secure remote access to private networks, site-to-site connectivity. | Caching, content filtering, IP masking for a single application or scraper. |
