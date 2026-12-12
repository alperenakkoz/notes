# AWS 7Rs

[https://builder.aws.com/content/2cKbgI3WsAYTiDM0J48uEMVqOVW/understanding-the-7-rs-cloud-migration-strategies](https://builder.aws.com/content/2cKbgI3WsAYTiDM0J48uEMVqOVW/understanding-the-7-rs-cloud-migration-strategies)

<figure><img src="../../.gitbook/assets/aws-.webp" alt=""><figcaption></figcaption></figure>

The **AWS 7Rs** is a framework designed to help businesses and organizations develop and implement a cloud migration strategy. It outlines seven possible approaches for moving applications and workloads from on-premises infrastructure to the cloud. The 7Rs give organizations flexibility in deciding how to transition their workloads, depending on their goals, budget, and existing infrastructure. Here's a breakdown of each of the 7Rs:

1. **Rehost** (also known as **Lift and Shift**):
   * This is the simplest migration strategy, where you move applications from on-premises infrastructure to the cloud with minimal changes.
   * It’s typically a good option when you want to quickly migrate workloads without redesigning or re-architecting them.
   * **Example**: Moving an existing virtual machine (VM) to a cloud VM.
2. **Replatform** (also called **Lift, Tinker, and Shift**):
   * Here, you make some optimizations or updates to the application during the migration, but the core architecture remains unchanged.
   * This might include migrating to a managed cloud service, optimizing the database, or using containerized versions.
   * **Example**: Moving an application to a cloud-managed database rather than self-hosted.
3. **Repurchase**:
   * This involves moving from a traditional software application to a cloud-native or Software-as-a-Service (SaaS) model.
   * Essentially, you replace an existing application with a new cloud-based version of the same service or a different one.
   * **Example**: Migrating from on-premises CRM software to a cloud-based CRM like Salesforce.
4. **Refactor** (also known as **Re-architect**):
   * In this approach, you rework or redesign parts of the application to take full advantage of cloud-native capabilities.
   * Refactoring is often done to optimize the application for scalability, performance, and cost in the cloud.
   * **Example**: Breaking a monolithic application into microservices to take full advantage of cloud capabilities.
5. **Retire**:
   * This strategy involves decommissioning certain applications that are no longer necessary or valuable.
   * These could be legacy systems that are no longer needed in the cloud environment, or they may be redundant due to new solutions.
   * **Example**: Discontinuing the use of an outdated legacy system or application that’s not cost-effective or necessary anymore.
6. **Retain**:
   * In some cases, organizations may decide to keep certain workloads on-premises or in a hybrid environment rather than migrating them to the cloud.
   * This is often done for compliance, security, or performance reasons, or if the application doesn’t benefit from cloud migration.
   * **Example**: Keeping highly sensitive data on-premises while migrating other less critical workloads to the cloud.
7. **Revisit**:
   * This approach involves reevaluating the application’s suitability for the cloud at a later time, meaning you don’t migrate immediately but plan to reassess.
   * This is more of a "wait-and-see" approach, where the decision to move an application to the cloud is postponed for further consideration.
