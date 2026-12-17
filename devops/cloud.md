# Cloud Computing

**Cloud computing** delivers on-demand compute, storage, networking, and managed software over a network—built on top of virtualization, pooled hardware resources, and automated orchestration.

## Deployment Models

| Model | Infrastructure Ownership | Examples | Pros | Cons |
| --- | --- | --- | --- | --- |
| **Public Cloud** | Owned and operated by third-party providers; shared across tenants over the internet. | AWS, Microsoft Azure, Google Cloud | Cost-effective, elastic scalability, minimal hardware maintenance. | Less control over underlying infrastructure; shared-responsibility compliance model. |
| **Private Cloud** | Dedicated exclusively to a single organization (on-premises or hosted). | VMware Cloud Foundation (VCF), OpenStack, AWS Outposts | Greater control, enhanced security, deep customization. | Higher cost, operational complexity, requires dedicated hardware. |
| **Hybrid Cloud** | Combines public and private clouds so data and workloads can span both. | AWS Outposts + AWS, Azure Arc / Azure Local *(formerly Azure Stack HCI)* | Flexibility, workload optimization, balanced cost and control. | Integration complexity and cross-environment management overhead. |

## Virtualization & Hypervisors

**Virtualization** allows multiple virtual machines (VMs) to run on a single physical host by abstracting hardware resources and allocating them as needed.

A **hypervisor** is the software layer that creates, isolates, and manages VMs on a physical host.

| Hypervisor Type | Where It Runs | Examples | Pros | Cons |
| --- | --- | --- | --- | --- |
| **Type 1 (Bare Metal)** | Directly on physical hardware without a general-purpose host OS. | VMware ESXi, Microsoft Hyper-V, Xen, KVM | Higher performance, stronger isolation and security. | More complex to install and manage. |
| **Type 2 (Hosted)** | As an application on top of an existing host operating system. | VMware Workstation, Oracle VirtualBox | Easy to set up; ideal for desktop testing and development. | Higher overhead and lower performance than Type 1. |

### Common Hypervisors

* **KVM (Kernel-based Virtual Machine)**: Open-source hypervisor built directly into the Linux kernel, turning Linux into a Type 1 hypervisor. Lightweight, scalable, and flexible, though it requires Linux administration skills.
* **VMware ESXi**: Proprietary Type 1 hypervisor widely used in enterprises for its reliability, mature ecosystem, and features such as vMotion, at the cost of commercial licensing.
* **FusionCompute**: Huawei's Type 1 hypervisor built for Huawei cloud infrastructure. Tightly integrated with Huawei hardware, with limited support outside its ecosystem.

## How VMs Share Hardware Resources

* **CPU**: The hypervisor assigns virtual CPUs (vCPUs) to each VM and handles scheduling and load balancing across physical cores.
* **RAM**: The hypervisor allocates physical memory to each VM and enforces isolation so VMs cannot access each other's memory.
* **Storage**: Each VM uses one or more virtual disks (e.g., VMDK, VHDX, QCOW2) stored as files or block volumes on physical storage.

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

| Service Model | What You Manage | What the Provider Manages | Examples |
| --- | --- | --- | --- |
| **IaaS** (Infrastructure as a Service) | OS, runtime, middleware, applications, data | Physical hardware, virtualization, networking | AWS EC2, Azure VMs, Compute Engine |
| **PaaS** (Platform as a Service) | Applications and data | Hardware, OS, runtime, scaling, patching | Azure App Service, Google App Engine, Heroku |
| **SaaS** (Software as a Service) | User access and configuration | Entire application and underlying stack | Microsoft 365, Google Workspace, Salesforce |

## Where OpenStack Fits

**OpenStack** is an open-source cloud computing platform that sits in the **Cloud Management Platform** layer. It provides modular services to build and manage private and public clouds, primarily delivering **IaaS** (with optional **PaaS** capabilities via add-on services).
