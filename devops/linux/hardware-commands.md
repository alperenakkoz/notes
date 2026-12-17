# Hardware Commands

Common Linux commands for inspecting hardware and monitoring CPU, memory, disk I/O, and system load.

## Quick Reference

| Command | Purpose |
| --- | --- |
| `htop` / `btop` | Interactive real-time process and resource monitor |
| `vmstat 1` | Virtual memory, process, and CPU stats updated every second |
| `iostat` | CPU utilization and storage device I/O statistics |
| `iotop` | Real-time disk I/O usage per process |
| `free -h` | Memory and swap usage (human-readable) |
| `df -h` | Mounted file system disk space usage |
| `du -sh <dir>` | Total disk usage of a directory |
| `lsblk` | List block devices, partitions, and mount points |
| `lscpu` | Display CPU architecture and core/thread details |
| `uptime` | Current time, uptime, users, and 1/5/15-minute load averages |
| `uname -r` | Running Linux kernel release version |

## CPU & Processes

```bash
# Interactive process viewer
htop

# Top 10 processes by CPU usage
ps aux --sort=-%cpu | head -n 10

# Top 10 processes by memory usage
ps aux --sort=-%mem | head -n 10

# Current time, uptime, logged-in users, and 1/5/15-minute load averages
uptime

# CPU architecture, cores, and threads
lscpu
```

## Memory & Storage

```bash
# Memory and swap usage (human-readable)
free -h

# Virtual memory, process, and CPU statistics (updated every 1 second)
vmstat 1

# File system disk space usage
df -h

# Disk usage of a directory and its contents
du -sh /path/to/directory

# Block devices, partitions, and mount points
lsblk

# Real-time disk I/O usage by process
sudo iotop

# CPU and storage I/O statistics (part of the sysstat package)
iostat -xz 1
```

## System & Kernel Info

```bash
# Kernel release version (use -a for full system info)
uname -r

# PCI devices (GPUs, NICs, NVMe controllers)
lspci

# Kernel ring buffer messages (hardware/driver logs)
sudo journalctl -k -n 50
```

## `iostat` CPU Metrics

| Metric | Meaning |
| --- | --- |
| `%user` | CPU time spent executing user-space (non-kernel) code. |
| `%nice` | CPU time spent on user-space processes with a positive nice value (lower priority). |
| `%system` | CPU time spent executing kernel-space (system) code. |
| `%iowait` | CPU time spent idle while waiting for outstanding disk I/O operations. |
| `%steal` | CPU time spent in involuntary wait while the hypervisor services another virtual CPU. |
| `%idle` | CPU time spent idle with no pending disk I/O requests. |
