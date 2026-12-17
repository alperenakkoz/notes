---
description: 'Instance type: family + size'
---

# EC2 Instance Types

## Naming Convention

```text
c  7  g  n  .  xlarge
│  │  │  │     └── Instance size (each step up generally doubles vCPU, memory, and price)
│  │  │  └──────── Additional capability (n = enhanced networking)
│  │  └─────────── Processor family (g = AWS Graviton)
│  └────────────── Instance generation (7th generation)
└───────────────── Instance family (c = Compute optimized)
```

### Common Capability & Processor Suffixes

| Suffix | Meaning |
| --- | --- |
| `g` | AWS Graviton (ARM64) |
| `a` | AMD EPYC (x86) |
| `i` | Intel Xeon (x86) |
| `d` | Local NVMe instance store |
| `n` | Enhanced networking (higher bandwidth) |

---

## Instance Families

| Family | Resource Profile | Key Examples | Best Use Cases |
| --- | --- | --- | --- |
| **General Purpose** | Balanced compute, memory, and networking (`M`: even balance; `T`: lowest-cost burstable) | `t3`, `t3a`, `t4g`, `m5`, `m6i`, `mac`, `a1` | Web servers, small-to-medium databases, dev/test environments |
| **Compute Optimized** | High CPU-to-memory ratio | `c5`, `c6i`, `c7g`, `c7gn` | Batch processing, media encoding, gaming servers, scientific modeling |
| **Memory Optimized** | High memory-to-CPU ratio | `r5`, `r6i`, `x2idn`, `u-6tb1.metal` | In-memory caches, relational/NoSQL databases, real-time big data analytics |
| **Storage Optimized** | High sequential read/write and local NVMe IOPS | `i3`, `i4i`, `d2`, `h1` | Data warehousing, high-IOPS NoSQL databases, distributed file systems |
| **Accelerated Computing** | Hardware accelerators / co-processors for ML, graphics, and floating-point workloads | `p4`, `p5`, `g5`, `inf2`, `trn1` | ML training/inference, 3D rendering, video transcoding |
| **High Performance Computing (HPC)** | Purpose-built for tightly coupled, compute-intensive HPC at scale | `hpc6a`, `hpc7a`, `hpc7g` | Weather modeling, CFD simulations, genomics |

---

## Supported Processors & Accelerators

| Category | Processor / Accelerator | Architecture / Purpose |
| --- | --- | --- |
| **CPUs** | **Intel Xeon** | x86 general and high-performance compute |
| **CPUs** | **AMD EPYC** | x86 cost-optimized and high-core compute |
| **CPUs** | **AWS Graviton** | ARM64 price/performance-optimized compute |
| **GPUs** | **NVIDIA GPUs** | Graphics rendering and ML training/inference |
| **ML Chips** | **AWS Inferentia** & **AWS Trainium** | Purpose-built AWS chips for ML inference and training |
| **ML Chips** | **Intel Habana Gaudi** | ML training acceleration |
| **FPGAs** | **AMD Xilinx / Intel FPGAs** | Custom hardware acceleration |

---

## Burstable Instances (T Series)

Burstable instances are designed for variable workloads that run at a **baseline CPU level** most of the time and **burst** above baseline using **CPU credits**.

### How CPU Credits Work

- **Accumulation**: Earned when CPU utilization is below baseline (up to a credit cap).
- **Consumption**: Spent when bursting above baseline CPU utilization.
- **Monitoring**: Track `CPUCreditBalance` in CloudWatch to detect throttling or unexpected surplus charges.

### Standard Mode vs. Unlimited Mode

| Mode | Default On | Behavior When Credits Deplete | Extra Cost Risk |
| --- | --- | --- | --- |
| **Standard Mode** | `t2` | Throttles CPU back down to baseline until credits accumulate again. | None (predictable cost) |
| **Unlimited Mode** | `t3`, `t3a`, `t4g` | Sustains high CPU as long as needed by spending surplus credits. | Billed for surplus credits if average utilization exceeds baseline over **24 hours** |

### T-Series Family Comparison

| Instance Type | Processor | Key Characteristics |
| --- | --- | --- |
| **`t4g`** | AWS Graviton2 (ARM64) | Lowest cost and best price/performance for ARM-compatible workloads |
| **`t3a`** | AMD EPYC (x86) | Lower cost x86 alternative to `t3` |
| **`t3`** | Intel Xeon (x86) | Strong peak x86 price/performance |
| **`t2`** | Older-generation Intel (x86) | Previous generation; eligible for AWS Free Tier |
