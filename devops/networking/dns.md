# dns

#### **DNS (Domain Name System)**

**DNS** stands for **Domain Name System**. It is a hierarchical and distributed naming system that translates human-readable domain names (like _www.example.com_) into machine-readable IP addresses (like _192.168.1.1_).&#x20;

**1. Root Nameserver:**\
The DNS root nameservers are the highest level of DNS servers in the DNS hierarchy. They are responsible for directing queries to the appropriate **Top-Level Domain (TLD) nameservers**. There are 13 root nameservers globally, named from **A** to **M**. Each root nameserver is a cluster of servers located in different places to ensure reliability and redundancy.

**2. TLD Nameservers:**\
The **TLD (Top-Level Domain) nameservers** are responsible for directing traffic to the **authoritative nameservers** for a specific domain. For example, if you query `www.example.com`, the root nameserver will direct the query to the `.com` TLD nameserver. The TLD nameserver then sends the query to the authoritative nameserver for the domain `example.com`.

**3. Authoritative Nameserver:**\
An **authoritative nameserver** holds the definitive records for a domain. If you query `www.example.com`, the authoritative nameserver for `example.com` provides the IP address that corresponds to that domain. These servers contain DNS records that tell the client where to find specific resources on the internet.

**4. Local Cache:**\
When a device (such as your computer) queries DNS, it first checks its **local cache** to see if it already knows the IP address of the domain. This cache is populated with previously resolved domain names, so if you've visited a website recently, your device can avoid querying DNS servers again.

**5. Resolver's Cache:**\
A **resolver** is a server (often part of your ISP's infrastructure) that helps resolve domain names by querying DNS servers. Like your device’s local cache, the resolver also caches results of domain name resolutions for a short period of time to speed up future lookups. This reduces the load on authoritative nameservers and speeds up resolution.

**6. Recursive Resolver:**\
A **recursive resolver** is a DNS server responsible for fully resolving a DNS query. If it doesn’t have the answer in its cache, it starts a process to find the correct information, first querying the root nameservers, then TLD nameservers, and finally authoritative nameservers. Once it gets the result, it caches it and sends it back to the client.

#### **DNS Query Resolution Process (Order)**

1. **Local Cache Check**: Your computer first checks its local DNS cache.
2. **Recursive Resolver Cache**: If not found, the query is sent to your ISP's recursive resolver, which checks its cache.
3. **Recursive Query**: If not cached, the resolver queries the root nameserver.
4. **TLD Nameserver**: The root server directs the resolver to the TLD nameserver (e.g., `.com`).
5. **Authoritative Nameserver**: The TLD nameserver directs the resolver to the authoritative nameserver.
6. **Final Resolution**: The authoritative nameserver sends back the DNS record (IP address), which is then cached by the resolver and your device.

#### **DNS Records**

* **A Record**: Maps a domain name to an IPv4 address (e.g., `example.com` → `192.0.2.1`).
* **AAAA Record**: Maps a domain name to an IPv6 address (e.g., `example.com` → `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
* **CNAME Record**: Stands for Canonical Name. It alias one domain to another (e.g., `www.example.com` → `example.com`).
* **MX Record**: Mail Exchange record. It directs email traffic to a mail server (e.g., `example.com` mail goes to `mail.example.com`).
* **PTR Record**: Pointer record, used for reverse DNS lookup, mapping an IP address to a domain name (e.g., `192.0.2.1` → `example.com`).

***

[DNS64](https://tools.ietf.org/html/rfc6147) is a DNS service that returns AAAA records with these synthetic IPv6 addresses for IPv4-only destinations (with A but not AAAA records in the DNS). This lets IPv6-only clients use NAT64 gateways without any other configuration.
