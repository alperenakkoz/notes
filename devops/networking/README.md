# Networking

## Packets and MTU (Maximum Transmission Unit)

Data transmitted over a network is split into units called **packets**. The **Maximum Transmission Unit (MTU)** is the largest packet size a network link can carry without fragmentation. Packets exceeding the MTU are fragmented into smaller pieces and reassembled at the destination.

* **Example**: With a standard Ethernet MTU of `1500` bytes, a `2000`-byte payload is split across two packets.

## Network Topologies

1. **Point-to-Point**: Direct link between exactly two devices (e.g., a serial link between two routers). Simple with minimal collisions, but not scalable.
2. **Bus**: All devices share a single central cable (**backbone**). Simple and inexpensive, but a backbone failure takes down the whole network and scaling is poor.
3. **Ring**: Devices connect in a closed loop, each linked to two neighbors. Predictable traffic flow for small networks, but a single break or node failure can disrupt the ring.
4. **Star**: All devices connect to a central switch or hub. Easy to manage and isolate single-device failures, though the central switch is a single point of failure.
5. **Tree**: Hierarchical combination of star networks connected to a root backbone. Scalable, though upper-level failures affect entire subtrees.
6. **Mesh**: Devices interconnect directly—either **Full Mesh** (every node connected to every other) or **Partial Mesh**. High redundancy and fault tolerance, at higher cabling and management cost.
7. **Hybrid**: Combines two or more topologies (e.g., star + bus/ring) for flexibility and scalability, with added design complexity.

<figure><img src="../../.gitbook/assets/computer-network-topologies.png" alt="Computer network topologies"><figcaption><p>Line is bus</p></figcaption></figure>

## OSI Model (Open Systems Interconnection)

| Layer | Layer Name | Data Unit (PDU) | Functions |
| --- | --- | --- | --- |
| **Layer 7** | Application | Data | End-user network services (HTTP, FTP, DNS) |
| **Layer 6** | Presentation | Data | Encoding, encryption, compression |
| **Layer 5** | Session | Data | Establishing, managing, and terminating sessions |
| **Layer 4** | Transport | Segment (TCP) / Datagram (UDP) | End-to-end communication, reliability, flow control |
| **Layer 3** | Network | Packet | Logical addressing (IP) and routing |
| **Layer 2** | Data Link | Frame | MAC addressing, framing, error detection (switches) |
| **Layer 1** | Physical | Bit | Physical transmission over cables, radio, hubs |

## TCP/IP Model

| Layer | Layer Name | Data Unit (PDU) | Functions |
| --- | --- | --- | --- |
| **Layer 4** | Application | Data | Application protocols (HTTP, FTP, DNS, SSH) |
| **Layer 3** | Transport | Segment / Datagram | Reliable delivery (TCP) or low-latency delivery (UDP) |
| **Layer 2** | Internet | IP Packet | IP addressing, routing, and path selection |
| **Layer 1** | Network Access | Frame / Bit | Physical signaling, MAC addressing, local link delivery |

## Protocols and PDUs

* **Protocol**: A set of rules defining how data is formatted, transmitted, and handled for errors between devices (e.g., **HTTP**, **FTP**, **TCP**, **UDP**).
* **PDU (Protocol Data Unit)**: The layer-specific data unit produced as each OSI layer encapsulates data with its own headers (and sometimes footers) going down the stack, and de-encapsulates it going back up. For example, an HTTP message at Layer 7 becomes a TCP **segment** at Layer 4, an IP **packet** at Layer 3, and an Ethernet **frame** at Layer 2.
