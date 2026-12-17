# DHCP

**DHCP (Dynamic Host Configuration Protocol)** automatically assigns IP addresses and network configuration (subnet mask, default gateway, DNS servers) to devices on a network. DHCP uses **UDP port `67`** (server) and **UDP port `68`** (client).

## DORA Flow

| Step | Message | Direction / Scope | Purpose |
| --- | --- | --- | --- |
| **1** | `DHCPDISCOVER` | Client → Broadcast | Client without an IP broadcasts to locate available DHCP servers. |
| **2** | `DHCPOFFER` | Server → Unicast or Broadcast | One or more DHCP servers offer an available IP address, lease duration, and network settings. |
| **3** | `DHCPREQUEST` | Client → Broadcast (initial) / Unicast (renewal) | Client accepts one server's offer and notifies all servers which IP it selected. |
| **4** | `DHCPACK` | Server → Unicast or Broadcast | Chosen server confirms the lease, allowing the client to configure its interface. |

## Lease Renewal & Key Concepts

* **Lease Timers (T1 / T2)**: At **50% (`T1`)** of the lease duration, the client sends a unicast `DHCPREQUEST` to renew with the original server. If unreachable, at **87.5% (`T2`)**, it broadcasts a `DHCPREQUEST` to any available DHCP server.
* **DHCP Relay**: Because `DHCPDISCOVER` is a Layer 2 broadcast that does not cross routers, a **DHCP relay agent** (e.g., `ip helper-address` on a router) forwards requests via unicast to a centralized DHCP server on another subnet.
* **Reservations**: Binds a specific IP address to a device's MAC address so it consistently receives the same IP.

> **Note:** In IPv6 networks, hosts can self-configure addresses without a DHCP server using **SLAAC (Stateless Address Autoconfiguration)** via Router Advertisements, or use **DHCPv6** (UDP ports `546`/`547`) when centralized address tracking or extra options are needed.
