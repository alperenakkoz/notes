# Spot Fleet

**EC2 Spot Fleet** manages a collection of **Spot Instances** (and optionally **On-Demand Instances**) to automatically meet a defined target capacity across multiple instance types and Availability Zones within a **single AWS Region**.

> **Note:** For new workloads, AWS recommends using **EC2 Fleet** or **EC2 Auto Scaling groups** (with mixed instances policies) instead of Spot Fleet.

---

## Core Capabilities

- **Automated Provisioning & Replacement**: Maintains target capacity across multiple **Availability Zones** (within one Region) and replaces interrupted Spot Instances when capacity is available.
- **Diverse Instance Pools**: Combines multiple instance types, families, and AZs to optimize cost and reduce interruption risk.
- **Maximum Price Control**: Optionally set a maximum Spot price cap.

---

## Allocation Strategies

| Strategy | Selection Criteria | Interruption Risk vs. Cost |
| --- | --- | --- |
| **`priceCapacityOptimized`** *(recommended)* | Balances available capacity with competitive pricing | Low interruption risk and strong cost efficiency |
| **`capacityOptimized`** | Selects Spot pools with the highest available capacity | Lowest interruption risk |
| **`lowestPrice`** | Picks the cheapest Spot pools | Lowest upfront price, **higher interruption risk** |
| **`diversified`** | Distributes Spot Instances evenly across all specified pools | Spreads interruption impact across pools |

---

## Request Types

| Request Type | Behavior |
| --- | --- |
| **`request`** | One-time request to launch target capacity; **no automatic replacement** if instances are interrupted |
| **`maintain`** | Continuously maintains target capacity by launching replacement instances (Spot or On-Demand) whenever instances are terminated or interrupted |

---

## [Instance Weighting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-instance-weighting.html)

Assigns a **capacity unit weight** to each instance type so a single fleet can fulfill a target capacity using different instance sizes.

**Example (Target Capacity = `8`):**

| Instance Type | Assigned Weight | Fulfillment Options |
| --- | --- | --- |
| `m5.large` | `2` | 4 × `m5.large` = 8 units |
| `m5.xlarge` | `4` | 2 × `m5.xlarge` = 8 units |
| **Mixed** | `2` & `4` | 2 × `m5.large` + 1 × `m5.xlarge` = 8 units |
