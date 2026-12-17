# IP Addressing & Subnetting

Reference for Layer 2 MAC addresses, IPv4/IPv6 addressing, CIDR notation, private ranges, and subnet calculations.

## Address Types

1. **MAC Address**:
   * **Length**: 48 bits (6 bytes), written as 6 hex pairs (e.g., `00:1A:2B:3C:4D:5E`). The first 24 bits (OUI) identify the vendor; the last 24 bits identify the network interface.
   * **Purpose**: Hardware identifier for communication at the **Data Link Layer (Layer 2)**.
2. **IPv4 Address**:
   * **Length**: 32 bits (4 bytes), written as four decimal octets (e.g., `192.168.1.1`).
   * **Purpose**: Logical Layer 3 address (~4.3 billion total addresses).
3. **IPv6 Address**:
   * **Length**: 128 bits (16 bytes), written as eight 16-bit hex blocks (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
   * **Purpose**: Successor to IPv4 providing a vastly larger address space (~3.4 × 10³⁸ addresses).

## CIDR & Private IPv4 Ranges

**CIDR (Classless Inter-Domain Routing)** replaces legacy fixed address classes by specifying the network prefix length directly (e.g., `/24`).

### Private & Special IPv4 Ranges

| Range (CIDR) | Standard | Addresses | Purpose |
| --- | --- | --- | --- |
| `10.0.0.0/8` | RFC 1918 | 16,777,216 | Private networks (enterprise/cloud VPCs) |
| `172.16.0.0/12` | RFC 1918 | 1,048,576 | Private networks (medium networks, Docker default bridges) |
| `192.168.0.0/16` | RFC 1918 | 65,536 | Private networks (home and small office LANs) |
| `100.64.0.0/10` | RFC 6598 | 4,194,304 | Shared Address Space for Carrier-Grade NAT (CGNAT) |
| `127.0.0.0/8` | RFC 1122 | 16,777,216 | Loopback (`127.0.0.1` = `localhost`) |
| `169.254.0.0/16` | RFC 3927 | 65,536 | Link-Local / APIPA (auto-assigned when DHCP fails) |

### Common CIDR Subnet Sizes

| Prefix | Subnet Mask | Total IPs | Usable Hosts |
| --- | --- | --- | --- |
| `/32` | `255.255.255.255` | 1 | 1 (single host route) |
| `/30` | `255.255.255.252` | 4 | 2 (point-to-point links; `/31` also used per RFC 3021) |
| `/28` | `255.255.255.240` | 16 | 14 |
| `/24` | `255.255.255.0` | 256 | 254 |
| `/16` | `255.255.0.0` | 65,536 | 65,534 |
| `/8` | `255.0.0.0` | 16,777,216 | 16,777,214 |

### Legacy IPv4 Classes (Historical)

| Class | Address Range | Leading Bits | Networks | Usable Hosts / Network |
| --- | --- | --- | --- | --- |
| **A** | `0.0.0.0` – `127.255.255.255` | `0` | 128 | 16,777,214 |
| **B** | `128.0.0.0` – `191.255.255.255` | `10` | 16,384 | 65,534 |
| **C** | `192.0.0.0` – `223.255.255.255` | `110` | 2,097,152 | 254 |

## IPv6 Address Breakdown

Example: `2001:0db8:85a3:0000:0000:8a2e:0370:7334/64`

* **Global Routing Prefix (48 bits)**: `2001:0db8:85a3` — assigned by an internet registry/ISP for routing.
* **Subnet ID (16 bits)**: `0000` — used to subdivide networks within the site.
* **Interface Identifier (64 bits)**: `0000:8a2e:0370:7334` — uniquely identifies a host interface on the subnet.
* **Prefix `/64`**: First 64 bits are the network portion (`48 + 16`); remaining 64 bits are the host/interface portion.

> **Note:** Key special IPv6 addresses include `::1/128` (loopback), `fe80::/10` (link-local, required on every IPv6 interface), and `fc00::/7` (Unique Local Addresses / ULA, analogous to RFC 1918 private ranges).

## Subnetting Calculations

Example for `192.168.1.0/24`:

| Field | Value |
| --- | --- |
| **IP / CIDR** | `192.168.1.0/24` |
| **Subnet Mask** | `255.255.255.0` |
| **Network ID** | `192.168.1.0` |
| **First Usable Host** | `192.168.1.1` |
| **Last Usable Host** | `192.168.1.254` |
| **Broadcast Address** | `192.168.1.255` |
| **Next Network** | `192.168.2.0` |
| **Total / Usable Addresses** | 256 total / 254 usable |

**Calculation Steps:**
1. **Network ID**: Bitwise `AND` of the IP address and subnet mask (`192.168.1.0`).
2. **Broadcast IP**: Set all host bits to `1` (`192.168.1.255`).
3. **Next Network**: `Broadcast IP + 1` (or increment the last network bit: `192.168.2.0`).
4. **First Usable Host**: `Network ID + 1` (`192.168.1.1`).
5. **Last Usable Host**: `Broadcast IP - 1` (`192.168.1.254`).
6. **Usable Host Count**: $2^{h} - 2$ (where $h$ is the number of host bits; excludes network and broadcast addresses). For `/24`: $2^8 - 2 = 254$.
