# NAT (Network Address Translation)

**NAT** is a technique used in networking where the IP address of a host (or group of hosts) is translated to a different IP address. This is commonly used in scenarios where private IP addresses (RFC 1918) need to communicate with public IP addresses.

**Types of NAT:**

1. **Static NAT**:
   * **Definition**: **Static NAT** involves a one-to-one mapping between private and public IP addresses. The same private IP address is always mapped to the same public IP address.
   * **Use Case**: Typically used for servers that need a consistent, publicly accessible IP (e.g., a web server).
   * **Example**: `192.168.1.10` mapped to `203.0.113.5`.
2. **Dynamic NAT**:
   * **Definition**: **Dynamic NAT** involves mapping private IP addresses to a pool of public IP addresses. When a device requires external access, it is assigned a public IP from the pool.
   * **Use Case**: Used when there are multiple devices in a private network that need to access the internet but do not require a static IP.
   * **Example**: A private IP `192.168.1.10` is assigned a public IP from the pool, like `203.0.113.5`.
3. **PAT (Port Address Translation)**:
   * **Definition**: **PAT** is a form of **dynamic NAT** where multiple devices share a single public IP address, differentiated by their port numbers.
   * **Use Case**: Commonly used in home routers, where many devices (e.g., phones, laptops) share a single public IP to access the internet.
   * **Example**: All devices on the private network share the public IP `203.0.113.5`, but their connections are distinguished by unique source port numbers.
4. **Port Forwarding**:
   * **Definition**: **Port forwarding** allows external devices to access specific services within a private network (behind a NAT gateway) by forwarding traffic on specific ports to internal IP addresses.
   * **Use Case**: Common for hosting web servers, gaming servers, or any service that needs to be accessible from the outside world.
   * **Example**: Port `80` (HTTP) requests from the public IP `203.0.113.5` are forwarded to a private IP `192.168.1.10` (a web server).
5. **Source NAT (SNAT)**:
   * **Definition**: **Source NAT** modifies the source IP address of outgoing packets. It’s often used when multiple private IP addresses are translated to a single public IP address for outbound traffic.
   * **Use Case**: Common in corporate networks where employees' devices (with private IPs) need internet access using a single public IP.
6. **Destination NAT (DNAT)**:
   * **Definition**: **Destination NAT** modifies the destination IP address of incoming packets. It is often used for port forwarding or load balancing.
   * **Use Case**: Common in cases where you need to redirect incoming traffic on certain ports to different servers in a private network.
   * **Example**: Incoming traffic on port `80` to the public IP `203.0.113.5` is forwarded to an internal server with IP `192.168.1.10`.

***

#### NAT64

NAT64 : IPv6 to IPv4
