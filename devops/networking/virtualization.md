# Virtualization

**Virtualization** runs multiple isolated virtual machines (VMs) on a single physical host, improving hardware utilization, workload isolation, and operational flexibility.

## Key Concepts

* **Hypervisor**: Software layer that abstracts physical hardware and creates, schedules, and manages VMs.
* **Partitioning**: Divides physical CPU, memory, and storage so multiple operating systems can run concurrently on one host.
* **Isolation**: Keeps VMs independent so faults or security issues in one VM do not impact others.
* **Encapsulation**: Packages an entire VM (OS, apps, virtual hardware config) into files/images, making backups, cloning, and migration straightforward.

## Full Virtualization vs. Paravirtualization

| Feature | Full Virtualization | Paravirtualization |
| --- | --- | --- |
| **Definition** | Guest OS is unaware it is virtualized and interacts with emulated/virtualized hardware. | Guest OS is virtualization-aware and communicates with the hypervisor via **hypercalls**. |
| **Guest OS** | Runs unmodified guest OSes. | Requires a modified guest OS or paravirtualized drivers (e.g., VirtIO). |
| **Performance** | Slightly more overhead (mitigated by hardware-assisted virtualization: Intel VT-x / AMD-V). | Lower overhead and higher I/O efficiency. |
| **Examples** | VMware ESXi, Microsoft Hyper-V, KVM (HVM). | Xen (PV mode), VirtIO paravirtualized drivers. |

## Type 1 vs. Type 2 Hypervisors

| Feature | Type 1 (Bare-Metal) | Type 2 (Hosted) |
| --- | --- | --- |
| **Architecture** | Runs directly on physical hardware (or integrated into the kernel). | Runs as an application on top of a host OS. |
| **Examples** | VMware ESXi, Microsoft Hyper-V, Xen, KVM. | VMware Workstation, Oracle VirtualBox, Parallels Desktop. |
| **Performance** | Highest—direct hardware scheduling without host OS overhead. | Lower—subject to host OS scheduling and overhead. |
| **Use Cases** | Data centers, cloud platforms, production servers. | Desktop development, testing, and labs. |

> **Info:** Kernel-integrated hypervisors like **KVM** and **Hyper-V** are classified as Type 1 because they run with bare-metal hardware privileges alongside a management OS/host kernel.

## VirtualBox Network Modes

VirtualBox supports up to **4** network adapters via the GUI and **8** via CLI (`VBoxManage`). **NAT** is the default mode.

| Mode | VM → Host | Host → VM | VM → VM | VM → LAN/Internet | LAN/Internet → VM |
| --- | --- | --- | --- | --- | --- |
| **Host-Only** | Yes | Yes | Yes | No | No |
| **Internal** | No | No | Yes | No | No |
| **Bridged** | Yes | Yes | Yes | Yes | Yes |
| **NAT** | Yes | Port forward | No | Yes | Port forward |
| **NAT Network** | Yes | Port forward | Yes | Yes | Port forward |
