# Placement Groups

**Placement Groups** let you influence the physical placement of interdependent EC2 instances to optimize for low-latency networking, high throughput, or fault isolation—at **no additional charge**. See [EC2 Placement Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html).

> **Note:** In AWS, a **rack** is a physical grouping of servers and networking equipment inside an Availability Zone data center.

---

## Placement Strategies Comparison

| Strategy | Scope | Physical Placement | Instance / Partition Limits | Primary Goal | Best Use Cases |
| --- | --- | --- | --- | --- | --- |
| **Cluster** | **Single AZ** only | Packed closely together on the same underlying hardware/rack | No fixed instance limit (subject to AZ capacity) | Lowest network latency & highest PPS throughput | Tightly coupled **HPC**, big data workloads |
| **Partition** | Single or **Multiple AZs** | Grouped into logical partitions; no two partitions share the same rack | Up to **7 partitions per AZ** | Isolate large distributed node groups from correlated rack failures | **Cassandra**, **Kafka**, **HDFS**, **HBase** |
| **Spread** | Single or **Multiple AZs** | Each instance placed on **distinct underlying hardware** (separate racks) | Max **7 running instances per AZ** per group | Minimize correlated hardware failures for critical instances | Small number of critical instances requiring strict hardware isolation |

```text
Cluster (Single AZ)         Partition (Multi-AZ)              Spread (Multi-AZ)
┌───────────────────┐       ┌─────────┐ ┌─────────┐           ┌──────┐ ┌──────┐ ┌──────┐
│ [EC2][EC2][EC2]   │       │ Part. 1 │ │ Part. 2 │ ... (≤7)  │[EC2] │ │[EC2] │ │[EC2] │ (≤7/AZ)
│  Same rack/fabric │       │[EC2][EC2│ │[EC2][EC2│           │Rack 1│ │Rack 2│ │Rack 3│
└───────────────────┘       └─────────┘ └─────────┘           └──────┘ └──────┘ └──────┘
Low latency, high PPS       Separate racks per partition      Separate rack per instance
```

---

## Strategy Details

### Cluster

- Packs instances close together inside a **single Availability Zone** (cannot span multiple AZs).
- Delivers the **lowest network latency** and **highest packet-per-second (PPS) throughput**.
- **Trade-off**: Higher risk of simultaneous failure if the underlying rack fails.

### Partition

- Spreads instances across logical **partitions** (up to **7 partitions per AZ**) so no two partitions share the same underlying rack/hardware.
- Can span **multiple AZs** and scale to hundreds of instances.
- Ideal for partition-aware distributed systems (**Cassandra**, **Kafka**, **HDFS**, **HBase**).

### Spread

- Places each individual instance on **distinct underlying hardware (separate racks)** to minimize correlated failures.
- Can span **multiple AZs**, with a limit of **7 running instances per AZ** per placement group.
- Best for a small number of critical instances that must stay physically isolated from one another.
