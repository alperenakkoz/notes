# Traffic Mirroring

**VPC Traffic Mirroring** copies network traffic from a source **ENI** (on a supported EC2 instance) and sends it to a target **ENI**, **UDP-enabled NLB**, or **Gateway Load Balancer** endpoint for out-of-band inspection and monitoring. See [Traffic Mirroring in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/mirroring/what-is-traffic-mirroring.html).

```text
Source EC2 ENI ──► Mirror Filter (protocols/ports/CIDRs)
                        │
                        ▼ (VXLAN encapsulation, copied once)
               Mirror Target (ENI / UDP NLB / GWLB Endpoint)
```

## Core Components

A **Mirror Session** binds three required components together:

| Component | Description |
| --- | --- |
| **Mirror Source** | The source **ENI** on a supported EC2 instance whose traffic is copied |
| **Mirror Target** | Destination receiving mirrored traffic: an **ENI**, a **UDP-enabled NLB**, or a **Gateway Load Balancer** endpoint |
| **Mirror Filter** | Rules defining which traffic to capture (specific protocols, ports, or CIDR ranges) |
| **Mirror Session** | Links the Mirror Source, Mirror Target, and Mirror Filter together |

## Key Characteristics

- **Encapsulation**: Encapsulates each mirrored packet with a **VXLAN** header.
- **Single-copy guarantee**: Each packet is mirrored **only once**.
- **Out-of-band inspection**: Copies traffic without interrupting or sitting inline with the production packet path.
