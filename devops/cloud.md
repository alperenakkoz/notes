# Cloud Computing

## Deployment Models

1. **Public Cloud:**
   * Resources are owned and operated by third-party cloud providers and shared across customers over the internet.
   * Examples: AWS, Microsoft Azure, Google Cloud.
   * **Pros**: Cost-effective, elastic scalability, minimal hardware maintenance.
   * **Cons**: Less control over underlying infrastructure; shared-responsibility compliance considerations.
2. **Private Cloud:**
   * Infrastructure dedicated exclusively to a single organization, hosted either on-premises or by a third-party provider.
   * Examples: VMware Private Cloud, AWS Outposts.
   * **Pros**: Greater control, enhanced security, deep customization.
   * **Cons**: Higher cost, more complex to manage, requires dedicated infrastructure.
3. **Hybrid Cloud:**
   * Combines public and private clouds so data and applications can move between them.
   * Examples: AWS Outposts + AWS Cloud, Azure Arc / Azure Stack.
   * **Pros**: Flexibility, workload optimization, balanced cost and control.
   * **Cons**: Integration complexity and cross-environment management overhead.

## Virtualization & Hypervisors

**Virtualization** allows multiple virtual machines (VMs) to run on a single physical host by abstracting hardware resources and allocating them as needed.

A **hypervisor** is the software layer that creates, isolates, and manages VMs on a physical host.

1. **Type 1 Hypervisor (Bare Metal):**
   * Runs directly on physical hardware without an underlying host OS.
   * Examples: VMware ESXi, Microsoft Hyper-V, Xen, KVM.
   * **Pros**: Higher performance, stronger isolation and security.
   * **Cons**: More complex to install and manage.
2. **Type 2 Hypervisor (Hosted):**
   * Runs as an application on top of an existing host operating system.
   * Examples: VMware Workstation, Oracle VirtualBox.
   * **Pros**: Easy to set up; well suited for desktop testing and development.
   * **Cons**: Higher overhead and lower performance than Type 1.

### Common Hypervisors

* **KVM (Kernel-based Virtual Machine)**: Open-source hypervisor built directly into the Linux kernel, turning Linux into a Type 1 hypervisor. Lightweight, scalable, and flexible, though it requires Linux administration skills.
* **VMware ESXi**: Proprietary Type 1 hypervisor widely used in enterprises for its reliability, mature ecosystem, and features such as vMotion, at the cost of commercial licensing.
* **FusionCompute**: Huawei's Type 1 hypervisor built for Huawei cloud infrastructure. Tightly integrated with Huawei hardware, with limited support outside its ecosystem.

## How VMs Share Hardware Resources

* **CPU**: The hypervisor assigns virtual CPUs (vCPUs) to each VM and handles scheduling and load balancing across physical cores.
* **RAM**: The hypervisor allocates physical memory to each VM and enforces isolation so VMs cannot access each other's memory.
* **Storage**: Each VM uses one or more virtual disks (e.g., VMDK, VHD, QCOW2) stored as files or block volumes on physical storage.

## Resource Pools

Grouping physical and virtual infrastructure into pools simplifies provisioning, load balancing, and scaling:

* **Compute Pool**: Aggregated CPU and RAM capacity across hosts.
* **Network Pool**: Grouped virtual networks, switches, and routers for traffic management and policy enforcement.
* **Storage Pool**: Combined physical or virtual storage devices providing flexible, scalable capacity to VMs.

## Cloud Stack Layers

1. **Physical Layer**: Servers, storage arrays, and networking hardware forming the physical foundation.
2. **Virtualization Layer**: Hypervisors abstracting physical hardware into isolated VMs and virtual resources.
3. **Cloud Management Platform**: Software that automates provisioning, scaling, monitoring, and billing (e.g., OpenStack, VMware vSphere, Huawei Cloud Stack).
4. **Services**: User-facing cloud models—**IaaS**, **PaaS**, and **SaaS**—delivering compute, platforms, and applications.

## Where OpenStack Fits

**OpenStack** is an open-source cloud computing platform that sits in the **Cloud Management Platform** layer. It provides modular services to build and manage private and public clouds, primarily delivering **IaaS** (with optional **PaaS** capabilities via add-on services).
