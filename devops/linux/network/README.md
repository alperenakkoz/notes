# Network

Common Linux commands for inspecting DNS, network interfaces, routing, sockets, and packet traffic.

```bash
# Show DNS resolver configuration
cat /etc/resolv.conf

# Show local static hostname-to-IP mappings
cat /etc/hosts

# Show this machine's hostname
cat /etc/hostname

# Show hostname lookup order (e.g., files vs. dns)
grep hosts /etc/nsswitch.conf

# Show all network interfaces and IP addresses
ip addr

# Display the routing table
ip route

# Show all network devices and their link status
ip link

# Show the ARP / neighbor cache
ip neigh

# Display listening TCP/UDP sockets with numeric ports
ss -tuln

# Show socket summary statistics
ss -s

# Check IP address of a specific interface
ip a show dev eth0 | grep inet

# Show packet statistics for a specific interface
ip -s link show eth0

# Show the MAC address of a network interface
ip link show eth0 | grep ether

# Ping a remote host (4 packets)
ping -c 4 8.8.8.8

# Trace the network route to a remote host
traceroute google.com

# Display active firewall rules
sudo iptables -L

# Display the default gateway
ip route | grep default

# Combined ping and traceroute diagnostic
mtr -c 5 --report google.com

# Domain registration lookup
whois openai.com

# Simple DNS lookup
host github.com

# Detailed DNS query (short A-record output)
dig google.com A +short

# Display ARP table (legacy; prefer `ip neigh`)
arp -a

# Discover active hosts on a subnet (ping scan, no port scan)
nmap -sn 192.168.1.0/24

# Scan open ports on a target host
nmap 192.168.1.1

# Packet capture (requires root; captures 5 ICMP packets)
sudo tcpdump -c 5 icmp

# Show active TCP/UDP connections and listening ports with PIDs (legacy; prefer `ss`)
netstat -natulp
```
