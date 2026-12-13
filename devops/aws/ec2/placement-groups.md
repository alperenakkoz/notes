# Placement Groups

**Placement Groups** let you influence the physical placement of interdependent EC2 instances to optimize for low-latency networking, high throughput, or fault isolation—at **no additional charge**. See [EC2 Placement Groups](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/placement-groups.html).

In AWS, a **rack** is a physical grouping of servers and networking equipment inside an Availability Zone data center.

## Placement Strategies

1. **Cluster**
   - Packs instances close together inside a **single Availability Zone** (cannot span multiple AZs).
   - Delivers lowest network latency and highest packet-per-second throughput.
   - Best for tightly coupled HPC and big data workloads.
2. **Partition**
   - Spreads instances across logical **partitions** (up to 7 partitions per AZ) so no two partitions share the same underlying rack/hardware.
   - Can span multiple AZs.
   - Best for large distributed workloads (e.g., **Cassandra**, **Kafka**, **HDFS**, **HBase**).
3. **Spread**
   - Places each instance on **distinct underlying hardware (separate racks)** to minimize correlated failures.
   - Can span multiple AZs (limit of **7 running instances per AZ** per group).
   - Best for a small number of critical instances that must stay isolated from each other.
