# DNS

**DNS (Domain Name System)** is a hierarchical, distributed naming system that translates human-readable domain names (e.g., `www.example.com`) into IP addresses (e.g., `192.0.2.1`).

## Key Components

1. **Root Nameservers**: Top of the DNS hierarchy; direct queries to the appropriate TLD nameservers. There are 13 logical root server identities (`A`–`M`), operated globally via anycast clusters for redundancy.
2. **TLD (Top-Level Domain) Nameservers**: Manage top-level extensions (e.g., `.com`, `.org`, `.net`) and direct queries to the domain's authoritative nameserver.
3. **Authoritative Nameserver**: Holds the definitive DNS records for a specific domain (e.g., `example.com`) and returns the final answer.
4. **Local Cache**: Your OS/browser caches recent DNS lookups to avoid repeated external queries.
5. **Recursive Resolver**: A DNS server (provided by your ISP or public services like `1.1.1.1` / `8.8.8.8`) that checks its own cache first and, on a cache miss, performs the full lookup chain (Root → TLD → Authoritative) on the client's behalf.

## Query Resolution Order

1. **Local cache**: Device checks its own DNS cache.
2. **Recursive resolver cache**: Query goes to the configured recursive resolver.
3. **Root nameserver**: On cache miss, the resolver asks a root server for the TLD server.
4. **TLD nameserver**: The TLD server points to the domain's authoritative nameserver.
5. **Authoritative nameserver**: Returns the requested DNS record.
6. **Cache & return**: The resolver and client cache the record (respecting its TTL) and complete the connection.

## Common DNS Records

| Record | Full Name | Purpose | Example |
| --- | --- | --- | --- |
| **`A`** | Address | Maps a domain name to an IPv4 address. | `example.com` → `192.0.2.1` |
| **`AAAA`** | Quad-A | Maps a domain name to an IPv6 address. | `example.com` → `2001:db8:85a3::8a2e:370:7334` |
| **`CNAME`** | Canonical Name | Aliases one domain name to another. | `www.example.com` → `example.com` |
| **`MX`** | Mail Exchange | Directs email for a domain to mail servers (with priority). | `example.com` → `10 mail.example.com` |
| **`TXT`** | Text | Stores arbitrary text, commonly used for domain verification and email security (`SPF`, `DKIM`, `DMARC`). | `v=spf1 include:_spf.example.com ~all` |
| **`NS`** | Name Server | Delegates a domain/zone to its authoritative nameservers. | `example.com` → `ns1.example.com` |
| **`PTR`** | Pointer | Reverse DNS lookup mapping an IP address back to a hostname. | `192.0.2.1` → `example.com` |
| **`SRV`** | Service | Specifies host and port for specific services. | `_sip._tcp.example.com` |

## DNS Security & Privacy

Traditional DNS queries travel in **plaintext** over UDP/TCP port `53`, exposing them to eavesdropping and spoofing. Modern deployments protect DNS with:

| Mechanism | Port / Transport | What It Protects |
| --- | --- | --- |
| **DNSSEC** | Uses standard DNS (`53`) | **Integrity & authenticity**: Cryptographically signs DNS records so resolvers can verify answers were not forged or tampered with (does **not** encrypt queries). |
| **DoT (DNS over TLS)** | TCP `853` | **Confidentiality**: Wraps DNS queries in a dedicated TLS tunnel between client and resolver. |
| **DoH (DNS over HTTPS)** | TCP/UDP `443` (HTTPS) | **Confidentiality**: Encapsulates DNS queries inside standard HTTPS traffic, blending in with normal web traffic (widely supported in browsers and OSes). |
| **DoQ (DNS over QUIC)** | UDP `853` | **Confidentiality & speed**: Runs DNS over QUIC (RFC 9250) for lower handshake latency and better resilience to packet loss. |

## DNS64

[DNS64 (RFC 6147)](https://tools.ietf.org/html/rfc6147) synthesizes `AAAA` records containing IPv6 addresses for IPv4-only destinations (domains with `A` records but no `AAAA` records), allowing IPv6-only clients to communicate with IPv4 servers through a **NAT64** gateway without extra client configuration.
