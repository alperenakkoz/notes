# Hardware Commands

Common commands for monitoring CPU, memory, disk I/O, and system load.

```bash
# Interactive process viewer
htop

# Virtual memory, process, and CPU statistics (updated every 1 second)
vmstat 1

# Real-time disk I/O usage by process
sudo iotop

# Disk usage of a directory and its contents
du -sh /path/to/directory

# Memory and swap usage (human-readable)
free -h

# File system disk space usage
df -h

# Top 10 processes by memory usage
ps aux --sort=-%mem | head -n 10

# Top 10 processes by CPU usage
ps aux --sort=-%cpu | head -n 10

# Current time, uptime, logged-in users, and 1/5/15-minute load averages
uptime

# Kernel release version
uname -r

# CPU and storage I/O statistics
iostat [options] [device...]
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
