# Virtualization

**Virtualization** is the process of creating multiple simulated environments or virtual machines (VMs) on a single physical hardware system. This allows efficient use of system resources, isolation of workloads, and improved flexibility for managing IT infrastructure.

***

#### **Key Virtualization Concepts:**

* **Hypervisor**: A hypervisor is software that creates, manages, and runs virtual machines by abstracting the underlying physical hardware. It sits between the hardware and the virtual machines, allocating resources to each VM.
* **Partitioning**: Partitioning is the division of physical hardware resources (CPU, memory, storage) into smaller, isolated sections, allowing multiple operating systems (OS) to run concurrently on the same physical machine.
* **Isolation**: Isolation refers to the separation of virtual machines, so they operate independently without affecting each other. This ensures that problems in one VM do not interfere with others.
* **Encapsulation**: Encapsulation is the process of packaging the entire virtual machine (VM), including the OS, applications, and virtual hardware configuration, into a single file or set of files. This allows for easy migration, backup, and replication of VMs.

***

&#x20;**Full Virtualization vs Paravirtualization**

| Feature                   | **Full Virtualization**                                                                                                                             | **Paravirtualization**                                                                                                      |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| **Definition**            | The guest OS is unaware that it's running in a virtualized environment. It interacts with virtual hardware as if it's running on physical hardware. | The guest OS is aware of virtualization and communicates with the hypervisor using special "hypercalls."                    |
| **Performance**           | Can be slower due to the overhead of full hardware abstraction and emulation.                                                                       | Typically better performance because the guest OS is aware of the virtualized environment and can optimize accordingly.     |
| **Guest OS Requirements** | Can run unmodified guest OSes without needing any changes.                                                                                          | Requires modified guest OSes that are aware of the virtualization layer (e.g., specific drivers or software modifications). |
| **Hypervisor Role**       | The hypervisor fully emulates hardware for the guest OS, translating instructions between the guest OS and the real hardware.                       | The hypervisor uses hypercalls to allow the guest OS to interact more directly with the hardware, reducing overhead.        |
| **Example**               | VMware ESXi, Microsoft Hyper-V (for most use cases).                                                                                                | Xen (with paravirtualization mode).                                                                                         |

***

#### **Type 1 vs Type 2 vs Hybrid Virtualization**

| **Feature**             | **Type 1 Hypervisor (Bare-metal)**                                                                               | **Type 2 Hypervisor (Hosted)**                                                                     | **Hybrid Hypervisor**                                                                  |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| **Definition**          | Runs directly on the physical hardware without needing a host OS. It provides better performance and efficiency. | Runs on top of an existing operating system (host OS), where the host OS manages the hardware.     | Combines aspects of both Type 1 and Type 2 hypervisors.                                |
| **Examples**            | VMware ESXi, Microsoft Hyper-V, Xen (in bare-metal mode), KVM.                                                   | VMware Workstation, Oracle VirtualBox, Parallels Desktop.                                          | VMware vSphere (with vCenter Server), Microsoft Hyper-V (with management tools).       |
| **Performance**         | Best performance, as there is no additional overhead of a host OS.                                               | Less efficient than Type 1 due to overhead of the host OS.                                         | Typically between Type 1 and Type 2 in performance.                                    |
| **Host OS Dependency**  | Does not require a host OS; runs directly on the hardware.                                                       | Depends on a host OS (e.g., Linux, Windows).                                                       | Can run on both a host OS and also be installed directly on hardware.                  |
| **Use Cases**           | Ideal for data centers, cloud environments, and enterprise servers where performance is critical.                | More suitable for desktop environments or non-production systems where ease of use is prioritized. | Suitable for environments where flexibility is needed, often in enterprise solutions.  |
| **Resource Allocation** | Has direct access to hardware resources, which allows more control and allocation.                               | Resource allocation is managed through the host OS, leading to potential inefficiencies.           | Offers a balance between the hardware control of Type 1 and the convenience of Type 2. |

***

Virtualbox : Network adapters; 4 from GUI, 8 (all) from CLI. NAT is the default one.

| **Mode**        | **VM to Host** | **Host to VM** | **VM to VM** | **VM to Net/LAN** | **Net/LAN to VM** |
| --------------- | -------------- | -------------- | ------------ | ----------------- | ----------------- |
| **Host-Only**   | Yes            | Yes            | Yes          | No                | No                |
| **Internal**    | No             | No             | Yes          | No                | No                |
| **Bridged**     | Yes            | Yes            | Yes          | Yes               | Yes               |
| **NAT**         | Yes            | port forward   | No           | Yes               | port forward      |
| **NAT Service** | Yes            | port forward   | Yes          | yes               | port forward      |
