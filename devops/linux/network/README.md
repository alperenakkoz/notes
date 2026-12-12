# Network

```bash
# Show DNS configuration
cat /etc/resolv.conf

# Show hostnames cannot be resolve with dns
cat /etc/hosts
cat /etc/hostname #your device's hostname

# nsswitch.conf file controls the order in which your system looks up hostnames
grep hosts /etc/nsswitch.conf

# Show all network interfaces and their configurations (ip command)
ip addr

# Display routing table (ip command)
ip route

# Show all network devices and their status (ip command)
ip link

# Show the ARP cache (ip command)
ip neigh

# Display active network connections and ports listening (ss command)
ss -tuln

# Show network statistics (ss command)
ss -s

# Check IP address of the system (ip command)
ip a show dev eth0 | grep inet

# Show information about a specific interface (ip command)
ip -s link show eth0

# Show the MAC address of a network interface (ip command)
ip link show eth0 | grep ether

# Ping a remote host (ping command)
ping -c 4 8.8.8.8

# Perform a traceroute to a remote host (traceroute command)
traceroute google.com

# Display active firewall rules (iptables command)
sudo iptables -L

# Display the default gateway (ip command)
ip route | grep default

# Network diagnostic (like traceroute + ping)
mtr -c 5 --report google.com

#Get domain registration info
whois openai.com

# DNS lookup
host github.com

#DNS query tool
dig google.com A +short

#Display ARP table
arp -a

# Network scanner for open ports
nmap -sn 192.168.1.0/24

#Packet capture (Run as root)
sudo tcpdump -c 5 icmp #Capture 5 ICMP packets

netstat -natulp

```
