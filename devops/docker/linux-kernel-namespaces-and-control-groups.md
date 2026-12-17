# Linux Kernel Namespaces and Control Groups

Linux containers are isolated processes built on two core kernel primitives: **namespaces** (which control what a process can *see*) and **control groups (`cgroups`)** (which control how much of each resource a process can *use*).

Source: [Docker Docs — Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)

## Control Groups (`cgroups`)

> **Note:** **cgroups v2** (unified hierarchy) is the standard across modern Linux distributions (Ubuntu 22.04+, Debian 11+, RHEL 9+, Fedora), Docker Engine, Docker Desktop, and Kubernetes. **cgroups v1** is deprecated/obsolete—legacy v1-only controllers such as `net_cls` and `net_prio` are no longer used on modern systems.

| Controller | Purpose |
| --- | --- |
| `memory` | Accounts for and limits RAM/swap usage, handles OOM events, and exposes Pressure Stall Information (PSI). |
| `cpu` | Controls CPU time quotas, periods, and relative scheduling weights. |
| `cpuset` | Pins a container to specific CPU cores and NUMA memory nodes. |
| `io` *(v2)* / `blkio` *(v1)* | Measures and throttles block I/O throughput and IOPS. |
| `pids` | Limits the maximum number of processes/threads a container can spawn (mitigates fork bombs). |
| `hugetlb` | Accounts for and limits huge page usage. |
| `freezer` | Suspends and resumes processes in a cgroup (used by `docker pause` / `docker unpause`). |

### Resource Limit Flags

| Flag | Description | Example |
| --- | --- | --- |
| `-m`, `--memory` | Hard memory limit for the container. | `docker run -m 512m nginx` |
| `--cpus` | Total CPU cores the container can use (preferred over `--cpu-period`/`--cpu-quota`). | `docker run --cpus="1.5" nginx` |
| `--cpu-period` / `--cpu-quota` | Low-level CFS scheduler period (default `100000` µs) and quota per period. | `--cpu-period=100000 --cpu-quota=50000` |
| `--cpuset-cpus` | Pin container to specific 0-indexed CPUs (list or range). | `--cpuset-cpus="0-3"` or `--cpuset-cpus="1,3"` |
| `--cpu-shares` | Relative CPU weight (default `1024`); soft limit enforced only under CPU contention. | `--cpu-shares=512` |
| `--pids-limit` | Maximum number of PIDs allowed inside the container. | `--pids-limit=200` |

## Namespaces

Namespaces partition kernel resources so each container has its own isolated view of the system:

| Namespace | What It Isolates |
| --- | --- |
| **PID** | Process ID number space (container's main process runs as PID `1`). |
| **NET** | Network interfaces, IP addresses, routing tables, and port spaces. |
| **MNT** | Filesystem mount points and root filesystem view. |
| **UTS** | Hostname and NIS domain name. |
| **IPC** | System V IPC and POSIX message queues / shared memory segments. |
| **USER** | User and group ID mappings (enables rootless containers and user namespace remapping). |
| **CGROUP** | View of the cgroup filesystem hierarchy. |

### Sharing Namespaces

```bash
# Share the host's PID namespace (container can see host processes)
docker run --pid=host <image>

# Share another container's PID namespace (useful for debugging sidecars)
docker run --pid=container:<container_name> <image>
```
