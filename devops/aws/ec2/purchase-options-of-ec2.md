# Purchase Options of EC2

Reference: [Amazon EC2 Instance Purchasing Options](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/instance-purchasing-options.html).

## Comparison Summary (Most Flexible → Most Committed / Isolated)

| Option | Discount | Commitment | Capacity Guarantee? | Best Use Case |
| --- | --- | --- | --- | --- |
| **On-Demand** | None (baseline) | None (per-second billing for Linux/Windows, 60s min) | No | Short-term, spiky, or unpredictable workloads that cannot be interrupted |
| **Spot Instances** | Up to **90%** | None | No (**2-min** interruption notice) | Fault-tolerant, stateless, batch, CI/CD, big data/EMR, image rendering |
| **Savings Plans** | Up to **72%** | 1- or 3-year `$/hour` spend commitment | No | Steady baseline compute with high flexibility across instance types/Regions/Fargate/Lambda |
| **Reserved Instances (RI)** | Up to **72%** (Standard) / **66%** (Convertible) | 1- or 3-year commitment (All, Partial, or No Upfront) | Zonal RI: **Yes**; Regional RI: No | Predictable, steady-state EC2 workloads (can sell unused Standard RIs on RI Marketplace) |
| **On-Demand Capacity Reservations** | None (full On-Demand rate) | No term (cancel anytime) | **Yes** (specific AZ) | Short-term guaranteed capacity for critical events or DR (combines with Regional RIs/Savings Plans for discounts) |
| **Dedicated Instances** | Up to 70% (with RI/SP) | Per-instance | Single-tenant hardware | Regulatory requirement for hardware isolation without needing socket/core visibility |
| **Dedicated Hosts** | Up to 70% (with RI/SP) | On-Demand or 1-/3-year reservation | **Yes** (entire physical host) | **BYOL** per-socket/per-core/per-VM licenses (Windows, SQL Server, Oracle) & strict compliance |

---

## Savings Plans: Compute vs. EC2 Instance

| Feature | Compute Savings Plans | EC2 Instance Savings Plans |
| --- | --- | --- |
| **Max Discount** | Up to **66%** | Up to **72%** |
| **Covered Services** | **EC2**, **AWS Fargate**, **AWS Lambda** | **EC2** only |
| **Flexibility** | Any instance family, size, OS, tenancy, and **Region** | Locked to **one instance family** in **one Region** (still flexible across sizes, OS, and tenancy) |

---

## Reserved Instances (RI): Scope & Offering Class

### Regional RI vs. Zonal RI (Scope)

| Feature | Regional RI | Zonal RI |
| --- | --- | --- |
| **Scope** | Applies discount across **all AZs** in the Region | Locked to a **single AZ** |
| **Capacity Reservation** | **No** | **Yes** |
| **Instance Size Flexibility** | **Yes** (for Linux) | **No** |

### Standard RI vs. Convertible RI (Offering Class)

| Feature | Standard RI | Convertible RI |
| --- | --- | --- |
| **Max Discount** | Up to **72%** (highest) | Up to **66%** |
| **Attribute Changes** | Fixed family, OS, and tenancy | **Exchangeable** for different families, OS, or tenancy during the term |
| **RI Marketplace** | **Sellable** on AWS RI Marketplace | **Cannot** be sold on the Marketplace |

---

## Spot Instances: Interruptions & Behavior

- AWS sends a **2-minute interruption notice** via **EC2 Instance Metadata** and **Amazon EventBridge** before reclaiming Spot capacity.

### Interruption Behaviors

| Behavior | Requirement | Result on Interruption |
| --- | --- | --- |
| **`terminate`** *(default)* | Any Spot request | Instance is terminated |
| **`stop`** | Persistent Spot request | Instance is stopped and restarted when capacity returns |
| **`hibernate`** | Persistent Spot request (plus Hibernation requirements) | RAM is saved to encrypted EBS root volume and resumed when capacity returns |

> **Warning:** Never use Spot Instances for databases or critical stateful single-instance jobs.

---

## Dedicated Hosts vs. Dedicated Instances

| Feature | Dedicated Hosts | Dedicated Instances |
| --- | --- | --- |
| **Hardware Isolation** | Physical server dedicated solely to your account | Single-tenant hardware isolated from *other* AWS accounts |
| **Socket / Core Visibility** | **Yes** (visibility into physical sockets and cores) | **No** |
| **Host Affinity on Stop/Start** | **Yes** — instance stays on the same physical server | **No** — instances in your *own* account can share the host and move to a different host on stop/start |
| **BYOL Licensing** | **Required** for server-bound per-socket/per-core/per-VM licenses (track with **AWS License Manager**) | Not suitable for server-bound BYOL |

---

## On-Demand Capacity Reservations

- Reserves EC2 compute capacity in a **specific Availability Zone** for any duration with **no long-term commitment** (cancel anytime).
- Billed at full **On-Demand** rates whether used or not, but automatically **combines with Regional RIs or Savings Plans** so you get both a capacity guarantee and a billing discount.
