# hardware commands

<pre class="language-bash"><code class="lang-bash">#Interactive process viewer
htop

#reports on virtual memory statistics, system processes, and CPU activity
vmstat 1 #for every second

#provides a real-time view of disk I/O usage by processes
sudo iotop

#reports the disk usage of directories and their contents
du -sh /path/to/directory

# Memory Usage. also swap
free -h

# Disk Usage
df -h

# Top processes by memory usage
ps aux --sort=-%mem | head -n 10
# Top processes by CPU usage
ps aux --sort=-%cpu | head -n 10

# System Load and Uptime
uptime
# Current system time , up time, number of users logged in
# Average CPU load for the past 1, 5, and 15 minutes.

# Kernel Version
uname -r

# (Input/Output Statistics) cpu and storage
iostat [options] [device...]
#%usr: The percentage of CPU time spent in user space (non-kernel code).
<strong>#%nice: The percentage of CPU time spent on user processes with a positive nice value (lower priority).
</strong>#%sys: The percentage of CPU time spent in the kernel space (system code).
#%iowait: The percentage of CPU time spent waiting for I/O operations to complete
#%steal: The percentage of CPU time spent in involuntary wait by the virtual CPU while the hypervisor is servicing another virtual processor (relevant in virtualized environments).
#%idle: The percentage of time the CPU is idle and not doing anything.
</code></pre>
