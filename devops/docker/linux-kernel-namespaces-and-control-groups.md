# Linux Kernel Namespaces and Control Groups

Source: [Docker Docs — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)

## Control Groups (`cgroups`)

Docker uses **cgroups** to allocate and limit how much of each host resource a container can use.

- **Memory cgroup**: Manages memory accounting, limits, and OOM notifications.
- **HugeTLB cgroup**: Accounts for and limits huge page usage per process group.
- **CPU cgroup**: Manages user/system CPU time and scheduling weight.
- **CPUset cgroup**: Binds a group to specific CPUs and memory nodes; recommended for real-time workloads and NUMA systems.
- **BlkIO cgroup**: Measures and limits block I/O throughput and IOPS.
- **`net_cls` and `net_prio` cgroups**: Tag network packets for traffic control (`tc`) and priority.
- **Devices cgroup**: Controls read/write/mknod access to device nodes.
- **Freezer cgroup**: Suspends and resumes processes in a group; useful for batch scheduling, migration, and debugging without interfering with `ptrace`.

### Memory Limit Example

```bash
docker run -m 500M nginx
```

### CPU Limit Flags

- `--cpus=<value>`: Limits total CPU resources a container can use (e.g., `--cpus="1.5"` allows up to 1.5 CPUs).
- `--cpu-period=<value>`: Sets the CFS scheduler period in microseconds (default `100000` / 100ms), used with `--cpu-quota`. Prefer `--cpus` for most use cases.
- `--cpu-quota=<value>`: Sets the CFS CPU quota in microseconds per `--cpu-period` before throttling. Prefer `--cpus` for most use cases.
- `--cpuset-cpus=<value>`: Pins a container to specific CPUs (0-indexed) using a comma-separated list (`1,3`) or hyphen-separated range (`0-3`).
- `--cpu-shares=<value>`: Relative CPU weight (default `1024`). Acts as a **soft limit** enforced only when CPU cycles are contended.

## Namespaces

**Namespaces** isolate what a container can see (and therefore access):

- **PID**: Isolates the process ID number space.
- **NET**: Isolates network interfaces, routing tables, and ports.
- **MNT**: Isolates filesystem mount points.
- **UTS**: Isolates hostnames and domain names.
- **IPC**: Isolates shared memory segments, message queues, and semaphores.

```bash
# Share the host's PID namespace
docker run --pid=host <image>

# Share another container's PID namespace
docker run --pid=container:<container_name> <image>
```
