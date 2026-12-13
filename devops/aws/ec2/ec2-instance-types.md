---
description: 'Instance type: family + size'
---

# EC2 Instance Types

## Naming Convention

Example: `c7gn.xlarge`

- **Instance family**: `c` (Compute optimized)
- **Instance generation**: `7`
- **Processor family**: `g` (AWS Graviton)
- **Additional capabilities**: `n` (enhanced networking), `d` (local NVMe), `a` (AMD), `i` (Intel)
- **Instance size**: `xlarge` (each step up generally doubles vCPU, memory, and price)

## Supported Processors & Accelerators

- **Intel Xeon** (x86)
- **AMD EPYC** (x86)
- **AWS Graviton** (ARM64)
- **NVIDIA GPUs** (graphics & ML)
- **AWS Inferentia** & **AWS Trainium** (ML inference/training)
- **Intel Habana Gaudi** (ML training)
- **AMD Xilinx / Intel FPGAs** (custom hardware acceleration)

## Instance Families

1. **General Purpose**
   - Balanced compute, memory, and networking.
   - `M` family: even balance for general workloads; `T` family: lowest-cost burstable instances for variable workloads.
   - **Examples**: `t3`, `t3a`, `t4g`, `m5`, `m6i`, `mac`, `a1`
   - **Use cases**: Web servers, small-to-medium databases, dev/test environments.
2. **Compute Optimized**
   - High CPU-to-memory ratio.
   - **Examples**: `c5`, `c6i`, `c7g`, `c7gn`
   - **Use cases**: Batch processing, media encoding, gaming servers, scientific modeling.
3. **Memory Optimized**
   - High memory-to-CPU ratio.
   - **Examples**: `r5`, `r6i`, `x2idn`, `u-6tb1.metal`
   - **Use cases**: In-memory caches, relational/NoSQL databases, real-time big data analytics.
4. **Storage Optimized**
   - High sequential read/write and local NVMe IOPS.
   - **Examples**: `i3`, `i4i`, `d2`, `h1`
   - **Use cases**: Data warehousing, high-IOPS NoSQL databases, distributed file systems.
5. **Accelerated Computing**
   - Hardware accelerators/co-processors for ML, graphics, and floating-point workloads.
   - **Examples**: `p4`, `p5`, `g5`, `inf2`, `trn1`
   - **Use cases**: ML training/inference, 3D rendering, video transcoding.
6. **High Performance Computing (HPC)**
   - Purpose-built for tightly coupled, compute-intensive HPC workloads at scale.
   - **Examples**: `hpc6a`, `hpc7a`, `hpc7g`
   - **Use cases**: Weather modeling, CFD simulations, genomics.

## Burstable Instances (T Series)

Designed for variable workloads with a **baseline CPU level** and the ability to **burst** above baseline using **CPU credits**.

### CPU Credits

- **Accumulation**: Earned when CPU usage is below baseline (up to a cap).
- **Usage**: Consumed when bursting above baseline.
- **Monitoring**: Track `CPUCreditBalance` in CloudWatch to avoid throttling or unexpected surplus charges.

### Modes

- **Standard Mode** *(default on `t2`)*: Bursts only while CPU credits remain; throttles back to baseline when depleted.
- **Unlimited Mode** *(default on `t3`, `t3a`, `t4g`)*: Sustains high CPU as long as needed, billing surplus CPU credits if average utilization exceeds baseline over 24 hours.

### Common T-Series Types

- **`t4g`**: AWS Graviton2 (ARM64) — lowest cost and best price/performance for ARM-compatible workloads.
- **`t3a`**: AMD EPYC (x86) — lower cost than `t3`.
- **`t3`**: Intel Xeon (x86) — strong peak x86 price/performance.
- **`t2`**: Older-generation Intel (eligible for Free Tier).
