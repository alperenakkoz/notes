# Spot Fleet

**EC2 Spot Fleet** manages a collection of **Spot Instances** (and optionally **On-Demand Instances**) to meet a defined target capacity automatically across multiple instance types and Availability Zones within a **single AWS Region**.

> **Info:** For new workloads, AWS recommends using **EC2 Fleet** or **EC2 Auto Scaling groups** (with mixed instances policies) instead of Spot Fleet.

## Key Features

- **Automated Provisioning & Replacement**: Maintains target capacity across multiple **Availability Zones** (within one Region) and replaces interrupted Spot Instances when capacity is available.
- **Diverse Instance Pools**: Combines multiple instance types, families, and AZs to optimize cost and reduce interruption risk.
- **Maximum Price Control**: Optionally set a maximum Spot price cap.
- **Allocation Strategies**:
  - **`priceCapacityOptimized`** *(recommended)*: Balances low interruption risk with competitive pricing.
  - **`capacityOptimized`**: Selects Spot pools with the highest available capacity to minimize interruptions.
  - **`lowestPrice`**: Picks the cheapest Spot pools (higher interruption risk).
  - **`diversified`**: Distributes Spot Instances evenly across all specified pools.

## Request Types

- **`request`**: One-time request to launch target capacity without automatic replacement if instances are interrupted.
- **`maintain`**: Continuously maintains target capacity by launching replacement instances (Spot or On-Demand) whenever instances are terminated or interrupted.

## [Instance Weighting](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-fleet-instance-weighting.html)

Assigns a **capacity unit weight** to each instance type so a single fleet can fulfill a target capacity using different instance sizes.

- For example, if target capacity is `8`, you might weight `m5.large` as `2` and `m5.xlarge` as `4`—the fleet can satisfy the target with four `m5.large` instances, two `m5.xlarge` instances, or a mix of both.
