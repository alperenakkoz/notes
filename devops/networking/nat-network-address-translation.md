# NAT (Network Address Translation)

**NAT** translates IP addresses (and often port numbers) in packet headers as traffic passes through a router or firewall—most commonly allowing hosts with private IPv4 addresses (RFC 1918) to communicate with public networks.

## Types of NAT

| Type | Mapping | How It Works | Common Use Case |
| --- | --- | --- | --- |
| **Static NAT** | 1-to-1 | Fixed mapping between a private IP and a public IP (e.g., `192.168.1.10` ↔ `203.0.113.5`). | Servers requiring a consistent public IP. |
| **Dynamic NAT** | Many-to-many | Dynamically maps private IPs to a pool of available public IPs. | Enterprise networks with a pool of public IPs. |
| **PAT (NAT Overload)** | Many-to-1 | Multiple private devices share one public IP, differentiated by unique source ports. | Standard home and corporate routers. |
| **Port Forwarding** | Public port → Private IP:port | Maps a specific port on a public IP to an internal host (e.g., `203.0.113.5:80` → `192.168.1.10:80`). | Exposing an internal service externally. |
| **SNAT (Source NAT)** | Rewrites source IP | Changes the **source** IP of outgoing packets. | Translating internal private IPs to a shared egress IP. |
| **DNAT (Destination NAT)** | Rewrites destination IP | Changes the **destination** IP of incoming packets. | Port forwarding and load balancing. |

## CGNAT (Carrier-Grade NAT)

Because public IPv4 addresses are exhausted, many ISPs and mobile carriers use **CGNAT** (also called Large-Scale NAT) to place thousands of subscribers behind shared public IPv4 addresses.

* **Address Range**: Uses the dedicated **RFC 6598** shared address space **`100.64.0.0/10`** between the ISP and the customer's router (avoiding collisions with RFC 1918 home LAN ranges).
* **Trade-Offs**: Creates **double NAT** (customer router NAT + ISP CGNAT), which prevents traditional inbound port forwarding and can interfere with peer-to-peer apps, self-hosting, or incoming VPN servers. Common workarounds include **IPv6**, reverse tunnels/relays (e.g., Cloudflare Tunnel, Tailscale), or requesting a dedicated public IPv4 from the ISP.

## NAT64

**NAT64** translates between **IPv6 and IPv4** packets, enabling IPv6-only clients to communicate with IPv4-only servers (typically paired with [DNS64](dns.md#dns64)).
