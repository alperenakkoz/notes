# NAT (Network Address Translation)

**NAT** translates IP addresses in packet headers as traffic passes through a router or firewall—most commonly allowing hosts with private IPv4 addresses (RFC 1918) to communicate with public networks.

## Types of NAT

1. **Static NAT**: Fixed one-to-one mapping between a private IP and a public IP (e.g., `192.168.1.10` ↔ `203.0.113.5`). Used for servers needing a consistent public IP.
2. **Dynamic NAT**: Maps private IP addresses dynamically to a pool of available public IP addresses as needed.
3. **PAT (Port Address Translation / NAT Overload)**: A many-to-one form of dynamic NAT where multiple private devices share a single public IP, distinguished by unique source port numbers (standard on home and corporate routers).
4. **Port Forwarding**: Maps a specific port on a public IP to an internal private IP and port (e.g., `203.0.113.5:80` → `192.168.1.10:80`) to expose an internal service externally.
5. **Source NAT (SNAT)**: Rewrites the **source** IP address of outgoing packets (e.g., translating internal private IPs to a shared public egress IP).
6. **Destination NAT (DNAT)**: Rewrites the **destination** IP address of incoming packets (used for port forwarding and load balancing).

## NAT64

**NAT64** translates between **IPv6 and IPv4** packets, enabling IPv6-only clients to communicate with IPv4-only servers (typically paired with [DNS64](dns.md#dns64)).
