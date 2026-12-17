# Networking

Core computer networking fundamentals covering packets, topologies, layered models (OSI and TCP/IP), and Protocol Data Units (PDUs).

## Packets and MTU (Maximum Transmission Unit)

Data transmitted over a network is split into units called **packets**. The **Maximum Transmission Unit (MTU)** is the largest packet size a network link can carry without fragmentation. Packets exceeding the MTU are fragmented into smaller pieces (in IPv4) or trigger Path MTU Discovery (PMTUD) to reduce packet size.

* **Example**: Standard Ethernet uses an MTU of `1500` bytes (so a `2000`-byte payload is split across two packets). Data-center networks sometimes enable **Jumbo Frames** (typically `9000` bytes) to reduce per-packet overhead.

## Network Topologies

| Topology | Structure | Strengths | Trade-Offs |
| --- | --- | --- | --- |
| **Point-to-Point** | Direct link between two devices. | Simple, minimal latency and collisions. | Does not scale to many nodes. |
| **Bus** | All devices share a single central cable (backbone). | Simple and inexpensive (legacy). | Backbone failure downs the network; poor scaling. |
| **Ring** | Devices connect in a closed loop to two neighbors. | Predictable traffic flow on small networks. | A single link or node failure can disrupt the ring. |
| **Star** | All devices connect to a central switch or hub. | Easy to manage and isolate single-device faults. | Central switch is a single point of failure. |
| **Tree** | Hierarchical combination of star networks on a backbone. | Scales well across floors or buildings. | Upper-level failures affect entire subtrees. |
| **Mesh** | Nodes interconnect directly (**Full** or **Partial Mesh**). | High redundancy and fault tolerance. | Higher cabling, hardware, and management cost. |
| **Hybrid** | Combines two or more topologies (e.g., star + mesh). | Flexible and tailored to real-world networks. | Greater design and operational complexity. |

<figure><img src="../../.gitbook/assets/computer-network-topologies.png" alt="Computer network topologies"><figcaption><p>Line is bus</p></figcaption></figure>

## OSI Model (Open Systems Interconnection)

| Layer | Layer Name | Data Unit (PDU) | Functions |
| --- | --- | --- | --- |
| **Layer 7** | Application | Data | End-user network services (HTTP/HTTPS, DNS, SSH, SMTP) |
| **Layer 6** | Presentation | Data | Encoding, encryption, compression |
| **Layer 5** | Session | Data | Establishing, managing, and terminating sessions |
| **Layer 4** | Transport | Segment (TCP) / Datagram (UDP) | End-to-end communication, reliability, flow control (TCP, UDP, QUIC) |
| **Layer 3** | Network | Packet | Logical addressing (IPv4/IPv6) and routing |
| **Layer 2** | Data Link | Frame | MAC addressing, framing, error detection (switches, VLANs) |
| **Layer 1** | Physical | Bit | Physical transmission over cables, fiber, radio |

## TCP/IP Model

| Layer | Layer Name | Data Unit (PDU) | Functions |
| --- | --- | --- | --- |
| **Layer 4** | Application | Data | Application protocols (HTTP/HTTPS, DNS, SSH, TLS) |
| **Layer 3** | Transport | Segment / Datagram | Reliable delivery (TCP) or low-latency delivery (UDP/QUIC) |
| **Layer 2** | Internet | IP Packet | IP addressing, routing, and path selection |
| **Layer 1** | Network Access | Frame / Bit | Physical signaling, MAC addressing, local link delivery |

## Protocols and PDUs

* **Protocol**: A set of rules defining how data is formatted, transmitted, and checked for errors between devices (e.g., **HTTP/HTTPS**, **DNS**, **TCP**, **UDP**).
* **PDU (Protocol Data Unit)**: The layer-specific data unit produced as each OSI layer encapsulates data with its own headers (and sometimes footers) going down the stack, and de-encapsulates it going back up. For example, an HTTP message at Layer 7 becomes a TCP **segment** at Layer 4, an IP **packet** at Layer 3, and an Ethernet **frame** at Layer 2.
