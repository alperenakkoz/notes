# AWS 7Rs (Cloud Migration Strategies)

The **AWS 7Rs** is a framework for planning cloud migration strategies. It outlines seven approaches for moving applications and workloads from on-premises infrastructure to the cloud based on business goals, budget, timeline, and existing architecture.

Source: [Understanding the 7 Rs Cloud Migration Strategies](https://builder.aws.com/content/2cKbgI3WsAYTiDM0J48uEMVqOVW/understanding-the-7-rs-cloud-migration-strategies)

<figure><img src="../../.gitbook/assets/aws-.webp" alt=""><figcaption></figcaption></figure>

---

## Migration Spectrum (Least Change → Most Change)

```text
Do Not Migrate              Minimal Change (Fastest)                 High Change (Most Cloud-Native)
[ Retire ] [ Retain ]  -->  [ Relocate ] [ Rehost ]  -->  [ Replatform ] [ Repurchase ] [ Refactor ]
```

### At-a-Glance Comparison

| Strategy | Nickname | Change to App | Migration Effort | Cloud-Native Benefit | Typical Example |
| --- | --- | --- | --- | --- | --- |
| **1. Retire** | Decommission | None (shut down) | Minimal | Cost savings | Shutting down obsolete or redundant legacy systems |
| **2. Retain** | *Revisit* | None (keep as-is) | None (deferred) | None | Keeping regulated or latency-sensitive legacy workloads on-premises |
| **3. Relocate** | *Hypervisor-Level Lift & Shift* | None | Very low | Low | Moving VMware VMs to VMware cloud or Kubernetes workloads to Amazon EKS |
| **4. Rehost** | *Lift & Shift* | Minimal / none | Low | Low–Moderate | Moving an existing VM to an Amazon EC2 instance |
| **5. Replatform** | *Lift, Tinker, & Shift* | Targeted optimizations | Moderate | Moderate–High | Migrating a self-hosted DB to Amazon RDS |
| **6. Repurchase** | *Drop & Shop* | Replace product | Moderate | High (SaaS) | Replacing an on-premises CRM with Salesforce |
| **7. Refactor** | *Re-architect* | Full redesign/rewrite | Highest | Highest | Breaking a monolith into serverless microservices |

---

## Group 1: Do Not Migrate

### 1. Retire
* Decommission applications that are no longer needed, redundant, or not cost-effective to maintain.
* **Example**: Shutting down an obsolete legacy system after consolidating its functionality elsewhere.

### 2. Retain (*Revisit*)
* Keep certain workloads on-premises or in their current environment for now, and revisit migrating them later.
* Common when workloads have strict compliance requirements, low migration ROI, or dependencies on other systems not yet ready to move.
* **Example**: Keeping latency-sensitive or heavily regulated legacy workloads on-premises.

---

## Group 2: Lift & Shift (Minimal or No Code Changes)

### 3. Relocate (*Hypervisor-Level Lift and Shift*)
* Move infrastructure to the cloud without purchasing new hardware, rewriting applications, or modifying existing operations.
* **Example**: Migrating existing VMware workloads to a VMware cloud environment or moving Kubernetes workloads to **Amazon EKS**.

> **Note:** AWS stopped reselling **VMware Cloud on AWS** in April 2024; Broadcom now manages it directly.

### 4. Rehost (*Lift and Shift*)
* Move applications to the cloud with minimal or no changes.
* Best for fast migrations under tight deadlines without redesigning or re-architecting workloads.
* **Example**: Moving an existing virtual machine (VM) to an **Amazon EC2** instance.

---

## Group 3: Optimize, Replace, or Re-Architect

### 5. Replatform (*Lift, Tinker, and Shift*)
* Make targeted cloud optimizations during migration without changing the core application architecture.
* **Example**: Migrating a self-hosted database to a managed service like **Amazon RDS**.

### 6. Repurchase (*Drop and Shop*)
* Replace an existing application with a different product, typically moving from a traditional license to a **SaaS** model.
* **Example**: Migrating from an on-premises CRM to **Salesforce**.

### 7. Refactor (*Re-architect*)
* Redesign and rewrite the application to take full advantage of cloud-native features for scalability, agility, and performance.
* **Example**: Breaking a monolithic application into serverless microservices.
