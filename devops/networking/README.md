# Networking

**Packets and MTU (Maximum Transmission Unit)**

When data is transmitted over a network, it is broken down into smaller units called **packets**. The **Maximum Transmission Unit (MTU)** is the largest size of a packet that can be sent in a network. Different networks have different MTU sizes, and the packet size must be sliced accordingly to fit within the MTU limit. If a packet is too large for the MTU of the network, it will be fragmented, meaning it will be split into smaller parts, and then reassembled at the destination.

* **Example**: If the MTU is 1500 bytes (common for Ethernet), and a data packet is 2000 bytes, the packet will be divided into two smaller packets (e.g., 1500 bytes and 500 bytes).

***

#### **Network Topologies**

1. **Point-to-Point**:
   * **Description**: This topology connects exactly two devices, creating a direct link between them. It's simple and used for dedicated connections (e.g., serial links between two routers).
   * **Advantages**: Easy to manage, minimal collision.
   * **Disadvantages**: Limited scalability.
2. **Bus**:
   * **Description**: All devices are connected to a single central cable, or **backbone**. Data sent from one device is broadcast to all other devices, but only the intended recipient accepts it.
   * **Advantages**: Simple and cost-effective.
   * **Disadvantages**: If the backbone fails, the whole network goes down. Difficult to scale.
3. **Ring**:
   * **Description**: Devices are connected in a circular fashion. Each device has exactly two connections: one to the previous device and one to the next.
   * **Advantages**: Efficient for small networks, predictable traffic flow.
   * **Disadvantages**: A failure in any device or connection affects the entire network. Troubleshooting can be difficult.
4. **Star**:
   * **Description**: All devices are connected to a central hub or switch. Communication happens through the central device.
   * **Advantages**: Easy to manage and expand, failure of one device doesn’t affect others.
   * **Disadvantages**: The central hub becomes a single point of failure.
5. **Tree**:
   * **Description**: This topology is a hybrid of the bus and star topologies. It has a central "root" node connected to several other devices, which in turn can connect to additional devices.
   * **Advantages**: Scalable and hierarchical.
   * **Disadvantages**: Complex and more prone to failure as the size of the network increases.
6. **Mesh**:
   * **Description**: Every device is connected to every other device. There are two types of mesh: **Full Mesh** (each device is directly connected to all other devices) and **Partial Mesh** (only some devices are directly connected to others).
   * **Advantages**: High redundancy and fault tolerance.
   * **Disadvantages**: Expensive to implement and maintain due to many physical connections.
7.  **Hybrid**:

    * **Description**: A combination of two or more topologies. For example, a network might have a star topology with some devices using a bus or ring topology.
    * **Advantages**: Provides flexibility and scalability.
    * **Disadvantages**: More complex to design and manage.

    <figure><img src="../../.gitbook/assets/computer-network-topologies.png" alt=""><figcaption><p>Line is bus</p></figcaption></figure>

***

**OSI Model (Open Systems Interconnection)**

| **Layer**   | **Layer Name** | **Data Unit** | **Functions**                                                     |
| ----------- | -------------- | ------------- | ----------------------------------------------------------------- |
| **Layer 7** | Application    | Data          | User interaction, network services like HTTP, FTP, DNS            |
| **Layer 6** | Presentation   | Data          | Data encoding, encryption, compression                            |
| **Layer 5** | Session        | Data          | Session management, establishing, and maintaining connections     |
| **Layer 4** | Transport      | Segment       | End-to-end communication, reliability, flow control (TCP/UDP)     |
| **Layer 3** | Network        | Packet        | Routing, IP addressing, data forwarding                           |
| **Layer 2** | Data Link      | Frame         | Error detection, MAC addressing, access control to physical media |
| **Layer 1** | Physical       | Bit           | Physical transmission of data (cables, switches, etc.)            |

**TCP/IP Model**

| **Layer**   | **Layer Name** | **Data Unit** | **Functions**                                                                                                |
| ----------- | -------------- | ------------- | ------------------------------------------------------------------------------------------------------------ |
| **Layer 4** | Application    | Data          | Handles protocols like HTTP, FTP, DNS                                                                        |
| **Layer 3** | Transport      | TCP/UDP       | Provides end-to-end communication, ensures data integrity (TCP), or provides low-latency communication (UDP) |
| **Layer 2** | Internet       | IP Packet     | Routing, addressing, and path selection (IP)                                                                 |
| **Layer 1** | Network Access | Frame         | Physical data transfer, MAC addressing, and signaling                                                        |

***

**What is a Protocol?**

A **protocol** is a set of rules or standards that define how data is exchanged between devices over a network. These rules dictate how devices communicate, how data is formatted, and how error handling occurs.

Protocols ensure that data is properly transmitted and understood between devices, even when they are using different hardware or software. For example:

* **HTTP** (Hypertext Transfer Protocol) for web traffic.
* **FTP** (File Transfer Protocol) for transferring files.
* **TCP** (Transmission Control Protocol) for reliable data transmission.
* **UDP** (User Datagram Protocol) for faster, but less reliable, communication.

Protocols are often implemented at different layers of the OSI (Open Systems Interconnection) model. Each layer in the OSI model has its own set of protocols and corresponding **PDUs**.

***

**What is a Data Unit?**

A **data unit** refers to a chunk of data that is passed along a network at each layer of the OSI model. Each layer processes the data and adds its own **headers** and sometimes **footers** to the data as it is transmitted. A data unit is the piece of data being processed at that particular layer.

For instance, at the **Application Layer** (Layer 7), the data unit could be an HTTP request, while at the **Transport Layer** (Layer 4), the data unit could be a TCP segment.

The data unit is different at each layer, and the terminology for these units depends on the OSI model layer.

***

**PDU (Protocol Data Unit)**

A **PDU** is the term used to refer to the **data unit** that is used at a particular layer of the OSI model. As data moves down the layers (from Application to Physical) or up the layers (from Physical to Application), the structure and the content of the PDU change, as the data is encapsulated or de-encapsulated.
