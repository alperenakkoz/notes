# IP

1. **MAC Address**:
   * **Length**: 48 bits (6 bytes)
   * **Format**: Usually written as 6 hexadecimal pairs separated by colons (e.g., `00:1A:2B:3C:4D:5E`). The first 3 bytes **(24 bits)** represent the manufacturer of the card, and the last 3 bytes (24 bits) identify the particular card from that manufacturer.
   * **Purpose**: MAC addresses are unique identifiers assigned to network interfaces for communication at the **Data Link Layer (Layer 2)** of the OSI model.
2. **IPv4 Address**:
   * **Length**: 32 bits (4 bytes)
   * **Format**: Written as four decimal numbers (octets) separated by dots (e.g., `192.168.1.1`).
   * **Purpose**: IPv4 is the most commonly used IP addressing scheme for devices on a network. The 32-bit address allows for approximately **4.3 billion** unique IP addresses.
3. **IPv6 Address**:
   * **Length**: 128 bits (16 bytes)
   * **Format**: Written as eight 16-bit hexadecimal blocks separated by colons (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
   * **Purpose**: IPv6 was designed to replace IPv4 and provide a vastly larger address space (approximately **340 undecillion** addresses).

***

**CIDR (Classless Inter-Domain Routing) and Private IPv4 Addresses**

CIDR allows IP addresses to be allocated more flexibly by specifying the network prefix and the number of bits used for the network part of the address.

1. **Private IPv4 Address Ranges**:
   * **10.0.0.0/8**: Class A private address (Supports up to 16,777,216 addresses)
   * **172.16.0.0/12**: Class B private address (Supports up to 1,048,576 addresses)
   * **192.168.0.0/16**: Class C private address (Supports up to 65,536 addresses)
2. **IPv4 Classes**:
   * **Class A**:
     * **Range**: `0.0.0.0 to 127.255.255.255`
     * **Number of Networks**: 128 networks (since the first bit is `0`)
     * **Number of Hosts per Network**: 16,777,214 hosts (32-bit total, minus the network and broadcast addresses)
   * **Class B**:
     * **Range**: `128.0.0.0 to 191.255.255.255`
     * **Number of Networks**: 16,384 networks (since the first two bits are `10`)
     * **Number of Hosts per Network**: 65,534 hosts
   * **Class C**:
     * **Range**: `192.0.0.0 to 223.255.255.255`
     * **Number of Networks**: 2,097,152 networks (since the first three bits are `110`)
     * **Number of Hosts per Network**: 254 hosts

***

#### **IPv6 Example Breakdown**

Example IPv6 address:\
`2001:0db8:85a3:0000:0000:8a2e:0370:7334/64`

* **Routing Prefix (Global Routing Prefix)**:
  * **`2001:0db8:85a3`**
  * This represents the global routing prefix. It is used by routers to route traffic to the right destination network. Typically assigned by the Internet registry.
* **Subnet ID**:
  * **`0000:0000`**
  * This is the subnet identifier. It allows for the further subdivision of the network. In this case, it's not used yet, but it could be used for creating subnets within the `2001:0db8:85a3` block.
* **Interface Identifier**:
  * **`8a2e:0370:7334`**
  * This represents the identifier for a specific interface (device) on the network. It is similar to a MAC address in IPv6, used to uniquely identify devices within a subnet.
* **Prefix `/64`**:
  * This indicates that the first **64 bits** are used for the network portion, and the remaining **64 bits** are used for host addresses.

***

#### **Subnetworking: Calculations for Network Information**

Given the **IP address**, **CIDR prefix**, and **subnet mask**, here’s how you can calculate:

1. **Network ID**: The network portion of the IP address (determined by the subnet mask).
2. **CIDR/Mask**: Represents the length of the network prefix (`/24` for example), and the subnet mask.
3. **Next Network**: The next available network (increment by 1 in the subnet portion).
4. **Broadcast IP**: The address used to broadcast to all hosts in the subnet.
5. **First Host IP**: The first usable IP address in the range.
6. **Last Host IP**: The last usable IP address in the range.
7. **Number of Addresses**: Total number of usable addresses in the subnet.

| **Network Information** | **Value**                             |
| ----------------------- | ------------------------------------- |
| **IP Address**          | 192.168.1.0                           |
| **CIDR/Mask**           | /24 or 255.255.255.0                  |
| **Network ID**          | 192.168.1.0                           |
| **Next Network**        | 192.168.2.0                           |
| **Broadcast IP**        | 192.168.1.255                         |
| **First Host IP**       | 192.168.1.1                           |
| **Last Host IP**        | 192.168.1.254                         |
| **Number of Addresses** | 256 (including network and broadcast) |
| **Usable IP Range**     | 192.168.1.1 to 192.168.1.254          |

**Steps to Calculate:**

1. **Network ID**: The network address is the starting point, determined by applying the subnet mask to the IP address. For `192.168.1.0/24`, the network ID is `192.168.1.0`. AND operation
2. **Next Network**: Add `1` to the last octet of the network address to get the next network address. Here, the next network is `192.168.2.0`.
3. **Broadcast IP**: The broadcast address is obtained by setting all host bits to `1`. For `/24`, the broadcast address is `192.168.1.255`.
4. **First Host IP**: The first usable address is the network ID + 1, i.e., `192.168.1.1`.
5. **Last Host IP**: The last usable address is the broadcast address - 1, i.e., `192.168.1.254`.
6. **Number of Addresses**: The total number of addresses in a `/24` subnet is `256` (from `0` to `255`), but **254** are usable for hosts. Broadcast and network id excluded, that why it's 254.
