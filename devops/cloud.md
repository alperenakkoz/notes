# Cloud

#### **Deployment Models in Cloud Computing**

1. **Public Cloud:**
   * Cloud resources are owned and operated by third-party cloud service providers and are available to the general public.
   * Example: AWS, Microsoft Azure, Google Cloud.
   * **Pros**: Cost-effective, scalability, no maintenance for end-users.
   * **Cons**: Limited control over security, compliance risks in some cases.
2. **Private Cloud:**
   * Cloud infrastructure is used exclusively by one organization, either hosted on-premises or by a third-party provider.
   * Example: VMware Private Cloud, AWS Outposts.
   * **Pros**: Higher control, enhanced security, customization options.
   * **Cons**: More expensive, complex to manage, requires specialized infrastructure.
3.  **Hybrid Cloud:**

    * A combination of public and private cloud systems, allowing data and applications to be shared between them.
    * Example: AWS Hybrid Cloud, Microsoft Azure Hybrid.
    * **Pros**: Flexibility, cost savings, optimized performance.
    * **Cons**: More complex to manage, integration challenges.



**Virtualization** allows multiple virtual instances (virtual machines or VMs) to run on a single physical machine by abstracting the hardware resources and allocating them to each virtual instance as needed. This helps in optimizing hardware resources and improving efficiency.

***

#### **What is a Hypervisor? (Type 1 vs Type 2)**

A **hypervisor** is a layer of software that creates and manages virtual machines on a physical host. It controls the hardware and allocates resources to the VMs.

1. **Type 1 Hypervisor (Bare Metal):**
   * Runs directly on the physical hardware without a host operating system.
   * Example: VMware ESXi, Microsoft Hyper-V, Xen.
   * **Pros**: Higher performance, more secure.
   * **Cons**: More complex to install and configure.
2. **Type 2 Hypervisor (Hosted):**
   * Runs on top of an existing operating system.
   * Example: VMware Workstation, Oracle VirtualBox.
   * **Pros**: Easier to set up, suitable for desktop environments.
   * **Cons**: Less efficient and potentially slower than Type 1.

***

#### **Hypervisors: KVM, VMware ESXi, and FusionCompute**

1. **KVM (Kernel-based Virtual Machine):**
   * An open-source hypervisor integrated into Linux. It turns the Linux kernel into a bare-metal hypervisor.
   * **Pros**: Lightweight, highly scalable, flexible, supported by a variety of Linux distributions.
   * **Cons**: Requires a Linux environment and more hands-on management.
2. **VMware ESXi:**
   * A Type 1 hypervisor known for its reliability, scalability, and broad enterprise use.
   * **Pros**: Excellent performance, mature ecosystem, strong enterprise features (like vMotion).
   * **Cons**: Proprietary (costly licenses), less flexible than open-source solutions.
3. **FusionCompute (Huawei’s Hypervisor):**
   * A Type 1 hypervisor by Huawei for its cloud infrastructure, designed to enable virtualization on Huawei's servers.
   * **Pros**: Integrated into Huawei's cloud ecosystem, optimized for Huawei hardware.
   * **Cons**: Limited support outside Huawei's ecosystem.

***

#### **How Virtual Machines Share CPU, RAM, and Storage**

* **CPU**: The hypervisor allocates CPU resources to each VM. Each VM is assigned a portion of the CPU (or cores), and the hypervisor manages scheduling and load balancing.
* **RAM**: Similar to CPU, RAM is allocated by the hypervisor. It assigns a specific amount of physical memory to each VM, ensuring that VMs don't exceed their allocated resources.
* **Storage**: Each VM has its own virtual hard disk (VHD), which is mapped to a file or disk image on the physical storage. The hypervisor manages this virtual storage and allocates physical resources as needed.

***

#### **Concept of Resource Pools (Compute, Network, Storage)**

* **Compute Pool**: A collection of virtual machines or compute resources (like CPU, RAM) grouped together for easier management, load balancing, and optimization.
* **Network Pool**: A set of virtual networks, switches, and routers that are grouped for efficient traffic management and policy enforcement.
* **Storage Pool**: A group of physical or virtual storage devices combined to provide scalable and efficient storage allocation to VMs.

Resource pools simplify the management and provisioning of resources, improving both flexibility and scalability.

***

#### **Cloud Stack Layers**

1. **Physical Layer:**
   * This is the hardware layer consisting of physical servers, storage devices, networking hardware, etc. It's the foundation of the cloud infrastructure.
2. **Virtualization Layer:**
   * Here, the hypervisor abstracts the physical hardware to create virtual machines. The virtualization layer is responsible for managing resource allocation and isolation of VMs.
3. **Cloud Management Platform:**
   * This is the software layer that enables management, monitoring, and automation of cloud resources. It provides features like provisioning, scaling, monitoring, and billing.
   * Examples: OpenStack, VMware vSphere, Huawei Cloud Stack.
4. **Services:**
   * These are the user-facing services (like IaaS, PaaS, and SaaS) provided by the cloud platform, enabling users to run applications, store data, and utilize computing resources.

***

#### **How OpenStack Fits into This Model**

**OpenStack** is an open-source cloud computing platform that can be used to manage the deployment of cloud infrastructure. It provides a collection of software tools for building and managing public and private clouds. OpenStack fits into the **Cloud Management Platform** layer, enabling organizations to create, deploy, and manage both IaaS and PaaS services.

***
