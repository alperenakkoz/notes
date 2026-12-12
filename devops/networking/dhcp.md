# DHCP

**DHCP** is used to automatically assign IP addresses to devices on a network, simplifying IP address management.

**DHCP Flow:**

1. **DHCPDISCOVER** (Broadcast):
   * The **DHCP client** sends a **broadcast** message (DHCPDISCOVER) to the network to locate available DHCP servers. It does this because the client does not have an IP address at this point.
2. **DHCPOFFER** (Unicast):
   * A **DHCP server** responds with a **DHCPOFFER** message. The offer includes an IP address, lease time, and other network configuration information (subnet mask, gateway, DNS servers).
3. **DHCPREQUEST** (Unicast or Broadcast):
   * The **client** sends a **DHCPREQUEST** message, requesting the offered IP address. If the client is receiving offers from multiple servers, it selects one and sends the request back to that server.
4. **DHCPACK** (Unicast):
   * The **DHCP server** confirms the assignment by sending a **DHCPACK** message. The client can now configure its network interface with the assigned IP address and other details provided by the server.
