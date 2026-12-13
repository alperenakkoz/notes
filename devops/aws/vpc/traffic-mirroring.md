# Traffic Mirroring

**VPC Traffic Mirroring** copies network traffic from a source **ENI** (on a supported EC2 instance) and sends it to a target **ENI**, **UDP-enabled NLB**, or **Gateway Load Balancer** endpoint for out-of-band inspection and monitoring. See [Traffic Mirroring in Amazon VPC](https://docs.aws.amazon.com/vpc/latest/mirroring/what-is-traffic-mirroring.html).

- Encapsulates each mirrored packet with a **VXLAN** header.
- Each packet is mirrored only once.
- Supports **mirror filters** to capture only specific protocols, ports, or CIDR ranges.

**Required components:** Mirror Source, Mirror Target, and Mirror Filter (combined in a **Mirror Session**).
