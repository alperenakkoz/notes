# VLAN

A **VLAN** allows network administrators to segment a physical network into logical subnets. This logical separation improves security, traffic management, and network performance.

1. **Logical Subnetworking**:
   * **Definition**: A VLAN creates a logical separation of devices within the same physical network. Devices within the same VLAN can communicate with each other directly, even if they are located on different physical switches.
   * **Benefits**: Reduces broadcast traffic, improves security by segmenting network traffic, and makes network management more flexible.
2. **Static VLAN (Port-Based VLAN)**:
   * **Definition**: In a **static VLAN**, ports on a switch are manually configured to be part of a specific VLAN. The association between the port and VLAN is fixed and determined by the administrator.
   * **Advantages**: Easy to configure, simple for small networks.
   * **Disadvantages**: Less flexible, as it requires physical access to the switch to modify the VLAN settings.
3. **Dynamic VLAN (Software or Protocol-Based VLAN)**:
   * **Definition**: In a **dynamic VLAN**, membership is determined by the device itself, using protocols like **VMPS (VLAN Management Policy Server)** or **802.1X** authentication, rather than by the physical port.
   * **How it Works**: The switch dynamically assigns a VLAN to a device based on its MAC address, username, or other factors.
   * **Advantages**: Highly flexible, especially in large, dynamic environments.
   * **Disadvantages**: More complex to set up and manage.
4. **VMPS (VLAN Management Policy Server)**:
   * **Definition**: VMPS is a protocol that allows switches to dynamically assign VLANs based on the MAC address of a device.
   * **How it Works**: A VMPS server holds a database mapping MAC addresses to VLANs. When a device connects to a switch, the switch queries the VMPS server to get the appropriate VLAN for that device.
   * **Advantages**: Provides dynamic and automated VLAN assignment based on MAC addresses.
   * **Disadvantages**: Requires a VMPS server and additional configuration, making it more complex to manage.
5. **User-Based or MAC-Based (802.1X Authentication)**:
   * **Definition**: This method uses **802.1X** authentication to dynamically assign VLANs to devices based on their MAC addresses or user credentials.
   * **How it Works**: When a device attempts to connect to the network, the switch checks the user or device credentials. Depending on the authentication outcome, the device is placed in a predefined VLAN.
   * **Example**: A laptop using **802.1X** authentication could be placed into **VLAN 10** if it's a member of the "Sales" group, and **VLAN 20** if it's a member of the "HR" group.
   * **Advantages**: Offers higher security and flexibility, as VLAN assignment can be based on user credentials or device types.
   * **Disadvantages**: Requires a RADIUS server and 802.1X-capable devices.
