# Placement Groups

It lets you choose the logical placement of your instance to optimize for communcation, performance, or durability. It's free.

1. Cluster
   1. packs instances close together inside an AZ
   2. cannot be multi-az
   3. Well suited for High performance applications
2. Partition
   1. spreads instances across logical partitions
   2. Each partition does not share the underlying hardware (rack per partition)
   3. cassandra, kafka etc. distributed
3. Spread
   1. Each instance is placed on a different rack
   2. when critical instances should be kept separate from each other

In AWS, **a “rack” refers to a physical grouping of servers and networking equipment inside an AWS data center**
