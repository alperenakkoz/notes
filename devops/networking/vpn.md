# VPN

A **VPN (Virtual Private Network)** extends a private network over a public network (such as the internet) through an encrypted tunnel, protecting data in transit, hiding the client's IP address, and enabling secure remote access to internal resources.

## Common VPN Protocols

* **PPTP (Point-to-Point Tunneling Protocol)**: Legacy tunneling protocol. Easy to configure, but **deprecated and insecure** due to well-known cryptographic weaknesses.
* **IPsec (Internet Protocol Security)**: Protocol suite that authenticates and encrypts IP packets at Layer 3. Widely used for site-to-site and enterprise VPNs (often paired with IKEv2).
* **SSL/TLS VPN**: Uses TLS (historically called SSL) to provide encrypted remote access to internal resources, often via a web browser or lightweight client (e.g., OpenVPN).
* **WireGuard**: Modern, lightweight open-source VPN protocol known for high performance and a small, auditable cryptographic design.

## VPN vs. Proxy Server

A **proxy server** acts as an intermediary that forwards requests on behalf of a client (hiding the client's IP or bypassing geo-restrictions), typically at the application level without encrypting all OS-level traffic. A **VPN** operates at the network/OS level, routing and encrypting all device traffic through a secure tunnel.
