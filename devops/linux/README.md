# Linux

## Distros

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*1D1L1Gll8x3NfLfI3hMd1g.png" alt="" height="481" width="700"><figcaption><p><a href="https://en.wikipedia.org/wiki/List_of_Linux_distributions">List of Linux distributions — Wikipedia</a></p></figcaption></figure>

Linux comes in many distributions tailored to different needs (servers, desktops, containers, security, etc.).

## Linux File System

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*zmrrY2JgL-rMhvNF342c9w.png" alt="" height="386" width="700"><figcaption><p><a href="https://www.linuxfoundation.org/blog/blog/classic-sysadmin-the-linux-filesystem-explained">Classic SysAdmin: The Linux Filesystem Explained — Linux Foundation</a></p></figcaption></figure>

Unlike Windows, which uses drive letters, Linux uses a single hierarchical file system rooted at `/`. File extensions are optional.

```bash
# Determine a file's type
file a.txt
```

**Inodes** act as unique identifiers for files and directories within a file system, storing metadata such as permissions, ownership, timestamps, and pointers to data blocks.

- [Inodes and the Linux filesystem — Red Hat](https://www.redhat.com/en/blog/inodes-linux-filesystem)
- [What is the difference between a symbolic link and a hard link? — Stack Overflow](https://stackoverflow.com/questions/185899/what-is-the-difference-between-a-symbolic-link-and-a-hard-link)

## Swap Space

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*EDlImlszkNhRWH2d2g3dcw.png" alt="" height="367" width="700"><figcaption><p><a href="https://phoenixnap.com/kb/swap-space">Swap Space in Linux: What It Is &amp; How It Works</a></p></figcaption></figure>

```bash
# Show details about existing swap space
swapon -s
cat /proc/swaps

# View RAM and swap usage (in MB)
free -m

# Disable swap
sudo swapoff /path/to/swapfile

# Format a file or partition as swap
sudo mkswap /path/to/swapfile

# Enable swap
sudo swapon /path/to/swapfile
```

> **Info:** Ideal swap size depends on system RAM and whether hibernation is used.

## Disk Quotas

<figure><img src="https://miro.medium.com/v2/resize:fit:549/1*jWeHNr_p6N_0X29p61dwMQ.png" alt="" height="279" width="499"><figcaption><p><a href="https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disk-quotas">Chapter 17. Disk Quotas | Red Hat Product Documentation</a></p></figcaption></figure>

Disk quotas prevent individual users or groups from monopolizing disk space and ensure fair resource allocation on shared systems.

## Booting Process

<figure><img src="https://miro.medium.com/v2/resize:fit:699/1*JQ87J-ezIWHe9P01lu6eEw.png" alt="" height="506" width="635"><figcaption><p><a href="https://www.enablegeek.com/tutorial/linux-understanding-the-boot-process/">Linux: Understanding the boot process — EnableGeek</a></p></figcaption></figure>

## Runlevels

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*ZAHWWUiqqBWXdWcKgbJ5QQ.png" alt="" height="399" width="700"><figcaption><p><a href="https://www.geeksforgeeks.org/run-levels-linux/">Run Levels in Linux — GeeksforGeeks</a></p></figcaption></figure>

Runlevels 3 and 5 are both multi-user modes, with runlevel 5 adding a graphical interface (GUI). To boot into CLI-only mode (runlevel 3 / `multi-user.target`):

```bash
# Switch at runtime
sudo init 3

# Set permanently (systemd)
sudo systemctl set-default multi-user.target
```

## Shells

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*ew168a3FhObqYlUh4L8IRA.png" alt="" height="350" width="700"><figcaption><p><a href="https://phoenixnap.com/kb/linux-shells">8 Types of Linux Shells</a></p></figcaption></figure>

Bash is the most widely used shell; other shells (such as `zsh`, `sh`, or `fish`) offer different features.

```bash
# Find your default login shell
grep "^$(whoami):" /etc/passwd
echo "$SHELL"

# Show the currently running shell
echo "$0"

# List available login shells
cat /etc/shells

# Start a different shell in the current session
sh
bash

# Change your default login shell
sudo usermod --shell /bin/bash "$USER"
chsh -s /bin/bash "$USER"
```

## Shell Configuration Files

- `~/.bashrc` — Executed for interactive non-login Bash shells (e.g., opening a new terminal tab).
- `~/.bash_profile` — Executed for Bash login shells (e.g., SSH or TTY login); typically sources `~/.bashrc`.
- `~/.profile` — Generic login shell configuration read by POSIX-compatible shells when `~/.bash_profile` is absent.

[Difference Between .bashrc, .bash_profile, and .profile — TutorialsPoint](https://www.tutorialspoint.com/difference-between-bashrc-bash-profile-and-profile)

## Logical Volume Manager (LVM)

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*UN7pqiTMfQzgD2GRbkSBag.png" alt="" height="394" width="700"><figcaption><p><a href="https://www.xmodulo.com/use-lvm-linux.html">How to use LVM in Linux</a></p></figcaption></figure>

```bash
# Physical Volumes (PV)
pvcreate /dev/sdb1
pvdisplay
pvscan
pvremove /dev/sdb1

# Volume Groups (VG)
vgcreate VG_NAME /dev/sdb1
vgdisplay
vgremove VG_NAME

# Logical Volumes (LV)
lvcreate -L 100M -n LV_NAME VG_NAME
lvcreate --name LV_NAME -l 50%FREE VG_NAME
lvdisplay
lvremove /dev/VG_NAME/LV_NAME

# Create a file system
mkfs.ext4 /dev/VG_NAME/LV_NAME

# Mount the logical volume
mount /dev/VG_NAME/LV_NAME /mnt/lvm-mount/
```

## Archives

```bash
# Create a new archive (create, verbose, filename)
tar -cvf archive.tar file1 directory1

# Extract an archive (extract, verbose, filename)
tar -xvf archive.tar

# List archive contents (list, verbose, filename)
tar -tvf archive.tar

# Create a gzip-compressed archive (create, gzip, verbose, filename)
tar -czvf archive.tar.gz file1 directory1
```

## Systemctl

`systemctl` is the command-line tool used to manage `systemd` services and units. Services are background processes that provide system and application functionality.

[How To Use Systemctl to Manage Systemd Services and Units — DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)

```bash
sudo systemctl start <name>
sudo systemctl stop <name>
sudo systemctl restart <name>
sudo systemctl reload <name>

sudo systemctl enable <name>
sudo systemctl disable <name>

sudo systemctl status <name>
sudo systemctl list-units --type=service --state=inactive

sudo systemctl mask <name>
sudo systemctl unmask <name>
```

## Journald (Logging)

<figure><img src="https://miro.medium.com/v2/resize:fit:649/1*FNv5qAdbDIESJlxE75I7eg.jpeg" alt="" height="425" width="590"><figcaption></figcaption></figure>

Centralized logging collected by `systemd-journald` and queried with `journalctl`.

[How To Use Journalctl to View and Manipulate Systemd Logs — DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)

<figure><img src="https://miro.medium.com/v2/resize:fit:716/1*VKKI0MINDA1fuvkslh8kyw.jpeg" alt="" height="283" width="651"><figcaption></figcaption></figure>

```bash
# Filter logs by unit (-u) and time range
journalctl -u nginx.service --since yesterday --until now

# Filter by priority level (-p): shows err (3) through emerg (0)
journalctl -p err
journalctl -p 3
```

## Crontab (Scheduling)

- [Automate your Linux system tasks with cron — Red Hat](https://www.redhat.com/en/blog/automate-linux-tasks-cron)
- [Crontab.guru — Cron Schedule Expression Editor](https://crontab.guru/)

```bash
# List current user's cron jobs
crontab -l

# Edit the current user's crontab file
crontab -e
```

## Alternatives

The `alternatives` (or `update-alternatives` on Debian/Ubuntu) command manages symbolic links that determine the default version of a command when multiple versions are installed (e.g., Java, Python, or text editors).

[alternatives Command in Linux — TutorialsPoint](https://www.tutorialspoint.com/unix_commands/alternatives.htm)
