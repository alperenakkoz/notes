# Linux Kernel Namespaces and Control Groups

Docker uses **cgroups** to allocate and isolate resources. **Cgroups,** limits how much you can use.

[Resource constraints | Docker Docs](https://docs.docker.com/engine/containers/resource_constraints/)

* **Memory cgroup** is used to manage accounting, limits, and notifications.

```
docker run -m 500M nginx
```

* **HugeTBL cgroup** is utilized to account for the usage of huge pages by process group.
* **CPU group** is used to manage user/system CPU time and usage.
* **CPUSet cgroup** is used to bind a group to a specific CPU; recommended for real-time applications and NUMA systems with localized memory per CPU.
* **BlkIO cgroup** is used to measure & limit the amount of blckIO by a group.
* **net\_cls and net\_prio cgroup** is used to tag the traffic control.
* **Devices cgroup** is used to read/write access devices.
* **Freezer cgroup** is used to freeze a group; recommended for cluster batch scheduling, process migration, and debugging without affecting prtrace.

For cpu limit in docker;

* `--cpus=<value>` Specify how much of the available CPU resources a container can use. For instance, if the host machine has two CPUs and you set `--cpus="1.5"`, the container is guaranteed at most one and a half of the CPUs.
* `--cpu-period=<value>` Specify the CPU CFS scheduler period, which is used alongside `--cpu-quota`. Defaults to 100000 microseconds (100 milliseconds). **Most users don't change this from the default. For most use-cases, `--cpus` is a more convenient alternative.**
* `--cpu-quota=<value>` Impose a CPU CFS quota on the container. The number of microseconds per `--cpu-period` that the container is limited to before throttled. As such acting as the effective ceiling. **For most use-cases, `--cpus` is a more convenient alternative.**
* `--cpuset-cpus`Limit the specific CPUs or cores a container can use. A **comma-separated&#x20;**_**list**_ or **hyphen-separated** _**range**_ of CPUs a container can use, if you have more than one CPU. The first CPU is numbered 0. A valid value might be `0-3` (to use the first, second, third, and fourth CPU) or `1,3` (to use the second and fourth CPU).
* `--cpu-shares` Set this flag to a value greater or less than the default of 1024 to increase or reduce the container’s weight, and give it access to a greater or lesser proportion of the host machine’s CPU cycles. This is only enforced when CPU cycles are constrained. When plenty of CPU cycles are available, all containers use as much CPU as they need. In that way, this is a **soft limit**.

**Namespace**, limits what you can see (and therefore use)

* **PID** — isolates the process ID number space
* **NET** — manages network devices
* **MNT** — is used to see distinct single-directory hierarchies
* **UTS** — isolates hostnames
* **IPC** — manages shared memory areas, message queues, and semaphores

```bash
#run as working at host
docker run --pid=host imageName

# PID space of another container
docker run --pid=container:containerName
```

<br>
