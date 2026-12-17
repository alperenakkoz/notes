# VLAN

A **VLAN (Virtual Local Area Network)** logically segments a physical network into isolated Layer 2 broadcast domains (typically mapped 1-to-1 to separate IP subnets). Devices in the same VLAN communicate directly even across different physical switches, improving security, reducing broadcast traffic, and simplifying management.

## 802.1Q Tagging & Port Types

**IEEE 802.1Q** is the standard for VLAN tagging. It inserts a **4-byte tag** into the Ethernet frame header containing a 12-bit **VLAN ID** (`1`–`4094`; `0` and `4095` are reserved).

| Port Type | Traffic Carried | Typical Connection |
| --- | --- | --- |
| **Access Port** | Single VLAN (untagged frames). | End devices (PCs, printers, servers, IP cameras). |
| **Trunk Port** | Multiple VLANs (802.1Q tagged frames, plus one optional untagged **Native VLAN**). | Switch-to-switch, switch-to-router, or switch-to-hypervisor links. |

## Inter-VLAN Routing

Because VLANs are isolated Layer 2 broadcast domains, traffic between different VLANs requires a **Layer 3** device:

* **Router-on-a-Stick**: A single trunk link connects a switch to a router configured with 802.1Q subinterfaces (one per VLAN).
* **Layer 3 Switch (SVI)**: A multilayer switch routes directly between VLANs in hardware using **Switched Virtual Interfaces (SVIs)**—faster and standard in enterprise networks.

## VLAN Assignment Methods

| Method | How It Works | Pros | Cons |
| --- | --- | --- | --- |
| **Static VLAN (Port-Based)** | Switch ports are manually assigned to specific VLANs by an administrator. | Simple, predictable, easy to troubleshoot. | Moving a device to another port requires reconfiguring the port. |
| **Dynamic VLAN (802.1X + RADIUS)** | The switch authenticates users or devices (via MAC/certificates/credentials) against a **RADIUS** server and dynamically assigns the VLAN (e.g., `VLAN 10` for Sales, `VLAN 20` for HR). | Strong security and seamless device mobility. | Requires a RADIUS server and 802.1X-capable infrastructure. |
| **Dynamic VLAN (VMPS — Legacy)** | Legacy Cisco protocol querying a central MAC-to-VLAN database. | Automated MAC-based assignment. | Complex to maintain; largely superseded by **802.1X**. |
