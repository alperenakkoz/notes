# VLAN

A **VLAN (Virtual Local Area Network)** logically segments a physical network into isolated Layer 2 broadcast domains (often mapped to separate subnets). Devices in the same VLAN communicate directly even across different physical switches, improving security, reducing broadcast traffic, and simplifying management.

## VLAN Assignment Methods

### 1. Static VLAN (Port-Based)

* Switch ports are manually assigned to specific VLANs by an administrator.
* **Pros**: Simple, predictable, easy to configure.
* **Cons**: Less flexible—moving a device to a different port requires reconfiguring the switch port.

### 2. Dynamic VLAN

Membership is assigned automatically based on device or user identity rather than the physical switch port:

* **VMPS (VLAN Management Policy Server)**: Legacy Cisco protocol where switches query a central MAC-to-VLAN database when a device connects. Automated, though complex to maintain and largely superseded by 802.1X.
* **802.1X Authentication (User- or MAC-Based)**: The switch authenticates connecting devices or users against a **RADIUS** server and dynamically assigns the appropriate VLAN (e.g., `VLAN 10` for Sales, `VLAN 20` for HR). Provides strong security and mobility, at the cost of requiring a RADIUS server and 802.1X-capable infrastructure.
