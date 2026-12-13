# AWS 7Rs

Source: [Understanding the 7 Rs Cloud Migration Strategies](https://builder.aws.com/content/2cKbgI3WsAYTiDM0J48uEMVqOVW/understanding-the-7-rs-cloud-migration-strategies)

<figure><img src="../../.gitbook/assets/aws-.webp" alt=""><figcaption></figcaption></figure>

The **AWS 7Rs** is a framework for planning cloud migration strategies. It outlines seven approaches for moving applications and workloads from on-premises infrastructure to the cloud based on business goals, budget, timeline, and existing architecture.

1. **Rehost** (*Lift and Shift*):
   * Move applications to the cloud with minimal or no changes.
   * Best for fast migrations without redesigning or re-architecting workloads.
   * **Example**: Moving an existing virtual machine (VM) to an Amazon EC2 instance.
2. **Replatform** (*Lift, Tinker, and Shift*):
   * Make targeted cloud optimizations during migration without changing the core application architecture.
   * **Example**: Migrating a self-hosted database to a managed service like Amazon RDS.
3. **Repurchase** (*Drop and Shop*):
   * Replace an existing application with a different product, typically moving from a traditional license to a SaaS model.
   * **Example**: Migrating from an on-premises CRM to Salesforce.
4. **Refactor** (*Re-architect*):
   * Redesign and rewrite the application to take full advantage of cloud-native features for scalability, agility, and performance.
   * **Example**: Breaking a monolithic application into serverless microservices.
5. **Relocate** (*Hypervisor-Level Lift and Shift*):
   * Move infrastructure to the cloud without purchasing new hardware, rewriting applications, or modifying existing operations.
   * **Example**: Migrating existing VMware workloads to a VMware cloud environment (note: AWS stopped reselling VMware Cloud on AWS in April 2024; Broadcom manages it directly) or moving Kubernetes workloads to Amazon EKS.
6. **Retain** (*Revisit*):
   * Keep certain workloads on-premises or in their current environment for now, and revisit migrating them later.
   * Common when workloads have strict compliance requirements, low ROI for migration, or depend on other systems not yet ready to move.
   * **Example**: Keeping latency-sensitive or heavily regulated legacy workloads on-premises.
7. **Retire**:
   * Decommission applications that are no longer needed, redundant, or not cost-effective to maintain.
   * **Example**: Shutting down an obsolete legacy system after consolidating its functionality elsewhere.
