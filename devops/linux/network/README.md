# Network

Common Linux commands for inspecting DNS, network interfaces, routing, sockets, firewalls, and packet traffic.

## Modern vs. Legacy Tools

Modern Linux distributions use **`iproute2`** (`ip`, `ss`) and **`nftables`** (`nft`) instead of the deprecated `net-tools` suite (`ifconfig`, `route`, `arp`, `netstat`) and legacy `iptables`.

| Task | Modern Tool | Legacy Tool |
| --- | --- | --- |
| Interfaces & IP addresses | `ip addr` / `ip link` | `ifconfig` |
| Routing table | `ip route` | `route` |
| ARP / neighbor cache | `ip neigh` | `arp -a` |
| Listening sockets & connections | `ss -tulnp` | `netstat -natulp` |
| Firewall rules | `nft list ruleset` | `iptables -L -n -v` |
| DNS queries | `dig` / `resolvectl` | `nslookup` |

## Hostname & DNS Configuration

```bash
# Show DNS resolver configuration
cat /etc/resolv.conf

# Show systemd-resolved DNS status (on systemd-resolved hosts)
resolvectl status

# Show local static hostname-to-IP mappings
cat /etc/hosts

# Show this machine's hostname
hostnamectl
cat /etc/hostname

# Show hostname lookup order (e.g., files vs. dns)
grep hosts /etc/nsswitch.conf
```

## Interfaces, Routing & Neighbors (`ip`)

```bash
# Show all network interfaces and IP addresses
ip addr

# Check IP address of a specific interface
ip -br addr show dev eth0

# Show all network devices and their link status
ip link

# Show packet statistics for a specific interface
ip -s link show eth0

# Show the MAC address of a network interface
ip link show eth0 | grep ether

# Display the routing table and default gateway
ip route
ip route | grep default

# Show the ARP / neighbor cache
ip neigh
```

## Sockets & Connections (`ss`)

```bash
# Display listening TCP/UDP sockets with numeric ports and owning processes
sudo ss -tulnp

# Show all established TCP connections
ss -tn state established

# Show socket summary statistics
ss -s
```

## Connectivity & DNS Diagnostics

```bash
# Ping a remote host (4 packets)
ping -c 4 8.8.8.8

# Trace the network route to a remote host
traceroute google.com

# Combined ping and traceroute diagnostic
mtr -c 5 --report google.com

# Simple DNS lookup
host github.com

# Detailed DNS query (short A-record output)
dig google.com A +short

# Domain registration lookup
whois openai.com
```

## Firewall, Scanning & Packet Capture

```bash
# Display active nftables ruleset (or legacy/compat iptables rules)
sudo nft list ruleset
sudo iptables -L -n -v

# Discover active hosts on a subnet (ping scan, no port scan)
nmap -sn 192.168.1.0/24

# Scan open ports on a target host
nmap 192.168.1.1

# Packet capture (requires root; captures 5 ICMP packets)
sudo tcpdump -c 5 icmp
```
