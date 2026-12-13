# DHCP

**DHCP (Dynamic Host Configuration Protocol)** automatically assigns IP addresses and network settings (subnet mask, default gateway, DNS servers) to devices on a network.

## DORA Flow

1. **`DHCPDISCOVER`** *(Broadcast)*: A client without an IP address broadcasts a discovery message to locate available DHCP servers.
2. **`DHCPOFFER`** *(Unicast or Broadcast)*: One or more DHCP servers respond with an available IP address, lease duration, and network configuration.
3. **`DHCPREQUEST`** *(Broadcast for initial lease; Unicast for renewal)*: The client accepts one server's offer and notifies all servers which IP it selected.
4. **`DHCPACK`** *(Unicast or Broadcast)*: The chosen DHCP server confirms the lease, allowing the client to configure its network interface.
