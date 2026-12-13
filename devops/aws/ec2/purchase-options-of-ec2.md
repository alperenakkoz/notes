# Purchase Options of EC2

Reference: [Amazon EC2 Instance Purchasing Options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html).

## Comparison Summary

| Option | Discount | Commitment | Capacity Guarantee? | Best Use Case |
| --- | --- | --- | --- | --- |
| **On-Demand** | None (baseline) | None (per-second billing for Linux/Windows, 60s min) | No | Short-term, spiky, or unpredictable workloads that cannot be interrupted |
| **Savings Plans** | Up to **72%** | 1- or 3-year `$/hour` spend commitment | No | Steady baseline compute with high flexibility across instance types/Regions/Fargate/Lambda |
| **Reserved Instances (RI)** | Up to **72%** (Standard) / **66%** (Convertible) | 1- or 3-year commitment (All, Partial, or No Upfront) | Zonal RI: **Yes**; Regional RI: No | Predictable, steady-state EC2 workloads (can sell unused Standard RIs on RI Marketplace) |
| **Spot Instances** | Up to **90%** | None | No (2-min interruption notice) | Fault-tolerant, stateless, batch, CI/CD, big data/EMR, image rendering |
| **Dedicated Hosts** | Up to 70% (with RI/SP) | On-Demand or 1-/3-year reservation | Yes (entire physical host) | **BYOL** per-socket/per-core/per-VM licenses (Windows, SQL Server, Oracle) & strict compliance |
| **Dedicated Instances** | Up to 70% (with RI/SP) | Per-instance | Single-tenant hardware | Regulatory requirement for hardware isolation without needing socket/core visibility |
| **On-Demand Capacity Reservations** | None (full On-Demand rate) | No term (cancel anytime) | **Yes** (specific AZ) | Short-term guaranteed capacity for critical events or DR (combines with Regional RIs/Savings Plans for discounts) |

## Exam Details & Traps (SAA-C03)

- **Savings Plans Types**:
  - **Compute Savings Plans** (up to 66% off): Most flexible—applies automatically across **EC2** (any family, size, OS, tenancy, Region), **AWS Fargate**, and **AWS Lambda**.
  - **EC2 Instance Savings Plans** (up to 72% off): Locked to one EC2 instance family in one Region (still flexible across sizes, OS, and tenancy).
- **Reserved Instances (Regional vs. Zonal & Standard vs. Convertible)**:
  - **Regional RI**: Applies discount across all AZs in the Region and gives **instance size flexibility** (Linux), but provides **no capacity reservation**.
  - **Zonal RI**: Locked to a single AZ and provides a **capacity reservation**, with no instance size flexibility.
  - **Standard RI**: Highest discount; fixed family/OS/tenancy; sellable on the **AWS RI Marketplace**.
  - **Convertible RI**: Exchangeable for different families, OS, or tenancy during the term; cannot be sold on the Marketplace.
- **Spot Instances**:
  - AWS gives a **2-minute interruption notice** via **EC2 Instance Metadata** and **Amazon EventBridge** before reclaiming capacity.
  - Interruption behaviors: **`terminate`** *(default)*, **`stop`**, or **`hibernate`** (must be configured on persistent requests).
  - Never use Spot for databases or critical stateful single-instance jobs.
- **Dedicated Hosts vs. Dedicated Instances**:
  - **Dedicated Hosts** give visibility into **physical sockets and cores** and keep an instance on the same physical server across stop/start—required for server-bound **BYOL** licensing (track with **AWS License Manager**).
  - **Dedicated Instances** isolate hardware from *other AWS accounts*, but instances in your *own* account can share the host and move hosts on stop/start.
