---
description: 'Instance type: size + famil'
---

# EC2 Instance Types

#### Naming convention

* Instance family
* Instance generation
* processer family
* additional capability
* Instance size : Generally double in price and key attributes.

c7gn.xlarge

#### CPUs

* Intel Xeon
* Intel Habana Gaudi : for machine learning
* Intel FPGAs : for custom hardware accelerations
* AMD EPYC
* AMD Xilinx : for custom hardware accelerations
* NVIDIA GPUs
* AWS Graviton : ARM architecture
* AWS Inferentia : for Machine learning

#### EC2 Instance Family

AWS EC2 offers a variety of instance types optimized for different use cases. They are divided into families based on performance characteristics, and each family includes multiple instance sizes.

1. **General Purpose**
   * Balanced CPU, memory, and network performance.
   * M family offers even balance of compute, memory and networking
   * T family is the cheapest family. Great for variable workloads
   * **Examples**: `t3`, `t3a`, `m5`, `m5a,t4g,Mac,A1`   \
     &#x20;&#x20;
   * Use cases: Web servers, small to medium databases, and development environments.
   * Burstable instances
     * T4g : lowest cost. ARM based AWS Graviton
     * T3a : lowest cost in x86. AMD
     * T3 : best peak price/performance. Intel
     * T2 : previous generation. Intel
2. **Compute Optimized**
   * High CPU-to-memory ratio.
   * **Examples**: `c5`, `c5a`, `c5n`
   * Use cases: Compute-intensive applications like batch processing, media encoding, or scientific modeling.
3. **Memory Optimized**
   * High memory-to-CPU ratio.
   * **Examples**: `r5`, `r5a`, `x1e`, `u-6tb1.metal`
   * Use cases: Memory-intensive applications like databases, in-memory caches, and real-time big data analytics.
4. **Storage Optimized**
   * High I/O performance with local storage.
   * **Examples**: `i3`, `d2`, `h1`
   * Use cases: Data warehousing, high-performance databases, and large-scale distributed storage.
5. **Accelerated**
   * Accelerated computing instances use hardware accelerators, or co-processors, to perform functions, such as floating point number calculations, graphics processing, or data pattern matching, more efficiently than is possible in software running on CPUs.
   * **Examples**: `p4`, `g4dn`, `inf1`
   * Use cases: Machine learning training, deep learning and video rendering.
6. **High Performance Computing (HPC)**
   * High-performance computing instances are purpose built to offer the best price performance for running HPC workloads at scale on AWS. These instances are ideal for applications that benefit from high-performance processors, such as large, complex simulations and deep learning workloads.
   * **Examples**: Hpc6a, Hpc7a
   * Use cases: Complex simulations, modeling, and high-performance workloads.

#### **Burstable Instances in Detail**

**Burstable instances** are designed for workloads that have variable or unpredictable CPU requirements. They offer a **baseline performance level** for CPU usage, but they can **burst** beyond that baseline when there is an increase in demand. This allows applications that don’t require continuous high CPU performance to save costs, while still being able to scale up temporarily when needed.

**Key Features of Burstable Instances:**

**CPU Credits**:

* **Credit Accumulation**: Burstable instances accumulate CPU credits when they are idle or not using their full baseline CPU capacity. These credits accumulate over time (up to a maximum limit), and they are used for bursts.
* **Credit Usage**: When an instance exceeds its baseline, it consumes these accumulated credits. If the credits run out, the instance’s CPU performance will throttle back to its baseline level until more credits are accumulated.
* **Credit Balance**: You can monitor the credit balance of your burstable instance in the **AWS Management Console** or via **CloudWatch metrics**. If credits run low, you may experience performance degradation until more credits are accumulated.

Modes:

* **Standart mode (default):** Baseline + burstable with accumulated CPU credits
* **Unlimited Mode**: Hight CPU any period whenever required. With additional charges beyond the CPU credit.

**Common Burstable Instance Types:**

* **T Series**: These are the most common burstable instances and are designed to handle workloads that require **occasional bursts in CPU** performance.
  * **Examples**: `t2`, `t3`, `t3a`, `t4g` (Graviton2-based)
  * **T2 Instances** (older generation): Based on Intel processors. Free tier.
  * **T3 and T3a Instances**: These are the newer generation burstable instances, and they offer **improved performance** over `t2` instances, with better **cost-to-performance ratios**.
    * **T3a**: Powered by **AMD** EPYC processor&#x73;**. Cheaper than t3**
  * **T4g Instances**: Powered by AWS's custom-built **Graviton2** ARM processors, these instances provide cost-effective performance with lower pricing and better energy efficiency for workloads that can run on ARM architecture.
    * **Key Feature**: Graviton2 processors offer **better price/performance** for applications that can run on ARM, compared to x86-based instances.
