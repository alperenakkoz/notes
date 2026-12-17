# Linux

Core Linux administration concepts and commands covering the file system, storage, boot targets, shells, `systemd`, logging, and task scheduling.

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
swapon --show
cat /proc/swaps

# View RAM and swap usage (human-readable)
free -h

# Disable swap
sudo swapoff /path/to/swapfile

# Format a file or partition as swap
sudo mkswap /path/to/swapfile

# Enable swap
sudo swapon /path/to/swapfile
```

> **Note:** Ideal swap size depends on system RAM and whether hibernation is used. Many modern distributions (such as Fedora and Ubuntu) also use **zram** (compressed swap in RAM) by default or alongside a swap file.

## Disk Quotas

<figure><img src="https://miro.medium.com/v2/resize:fit:549/1*jWeHNr_p6N_0X29p61dwMQ.png" alt="" height="279" width="499"><figcaption><p><a href="https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disk-quotas">Chapter 17. Disk Quotas | Red Hat Product Documentation</a></p></figcaption></figure>

Disk quotas prevent individual users or groups from monopolizing disk space and ensure fair resource allocation on shared systems.

## Booting Process

<figure><img src="https://miro.medium.com/v2/resize:fit:699/1*JQ87J-ezIWHe9P01lu6eEw.png" alt="" height="506" width="635"><figcaption><p><a href="https://www.enablegeek.com/tutorial/linux-understanding-the-boot-process/">Linux: Understanding the boot process — EnableGeek</a></p></figcaption></figure>

## Runlevels & `systemd` Targets

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*ZAHWWUiqqBWXdWcKgbJ5QQ.png" alt="" height="399" width="700"><figcaption><p><a href="https://www.geeksforgeeks.org/run-levels-linux/">Run Levels in Linux — GeeksforGeeks</a></p></figcaption></figure>

Modern Linux distributions use `systemd` **targets** instead of legacy SysVinit runlevels.

| SysV Runlevel | `systemd` Target | Description |
| --- | --- | --- |
| `0` | `poweroff.target` | Halt / shut down the system |
| `1` | `rescue.target` | Single-user rescue mode |
| `3` | `multi-user.target` | Multi-user CLI mode (no GUI) |
| `5` | `graphical.target` | Multi-user mode with GUI |
| `6` | `reboot.target` | Reboot the system |

```bash
# Check the current default target
systemctl get-default

# Switch to CLI-only mode at runtime (legacy equivalent: sudo init 3)
sudo systemctl isolate multi-user.target

# Set CLI-only mode permanently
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

### Shell Configuration Files

| File | When It Runs |
| --- | --- |
| `~/.bashrc` | Interactive non-login Bash shells (e.g., opening a new terminal tab). |
| `~/.bash_profile` | Bash login shells (e.g., SSH or TTY login); typically sources `~/.bashrc`. |
| `~/.profile` | Generic login shell configuration read by POSIX-compatible shells when `~/.bash_profile` is absent. |

- [Difference Between .bashrc, .bash_profile, and .profile — TutorialsPoint](https://www.tutorialspoint.com/difference-between-bashrc-bash-profile-and-profile)

## Logical Volume Manager (LVM)

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*UN7pqiTMfQzgD2GRbkSBag.png" alt="" height="394" width="700"><figcaption><p><a href="https://www.xmodulo.com/use-lvm-linux.html">How to use LVM in Linux</a></p></figcaption></figure>

```bash
# Physical Volumes (PV)
sudo pvcreate /dev/sdb1
sudo pvdisplay
sudo pvscan
sudo pvremove /dev/sdb1

# Volume Groups (VG)
sudo vgcreate VG_NAME /dev/sdb1
sudo vgdisplay
sudo vgremove VG_NAME

# Logical Volumes (LV)
sudo lvcreate -L 100M -n LV_NAME VG_NAME
sudo lvcreate --name LV_NAME -l 50%FREE VG_NAME
sudo lvdisplay
sudo lvremove /dev/VG_NAME/LV_NAME

# Create a file system
sudo mkfs.ext4 /dev/VG_NAME/LV_NAME

# Mount the logical volume
sudo mount /dev/VG_NAME/LV_NAME /mnt/lvm-mount/
```

## Archives (`tar`)

| Flag | Meaning |
| --- | --- |
| `-c` | Create a new archive |
| `-x` | Extract an archive |
| `-t` | List archive contents |
| `-v` | Verbose output |
| `-f` | Archive filename |
| `-z` / `-J` / `--zstd` | Compress with gzip (`.gz`), xz (`.xz`), or zstd (`.zst`) |

```bash
# Create an uncompressed archive
tar -cvf archive.tar file1 directory1

# Create a gzip- or zstd-compressed archive
tar -czvf archive.tar.gz file1 directory1
tar --zstd -cvf archive.tar.zst file1 directory1

# Extract an archive (modern tar auto-detects compression)
tar -xvf archive.tar.gz

# List archive contents without extracting
tar -tvf archive.tar.gz
```

## Systemctl

`systemctl` is the command-line tool used to manage `systemd` services and units. Services are background processes that provide system and application functionality.

- [How To Use Systemctl to Manage Systemd Services and Units — DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units)

```bash
sudo systemctl start <name>
sudo systemctl stop <name>
sudo systemctl restart <name>
sudo systemctl reload <name>

# Enable on boot (add --now to also start immediately)
sudo systemctl enable --now <name>
sudo systemctl disable --now <name>

sudo systemctl status <name>
sudo systemctl list-units --type=service --state=inactive

# Reload unit files after editing them
sudo systemctl daemon-reload

sudo systemctl mask <name>
sudo systemctl unmask <name>
```

## Journald (Logging)

<figure><img src="https://miro.medium.com/v2/resize:fit:649/1*FNv5qAdbDIESJlxE75I7eg.jpeg" alt="" height="425" width="590"><figcaption></figcaption></figure>

Centralized logging collected by `systemd-journald` and queried with `journalctl`.

- [How To Use Journalctl to View and Manipulate Systemd Logs — DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)

<figure><img src="https://miro.medium.com/v2/resize:fit:716/1*VKKI0MINDA1fuvkslh8kyw.jpeg" alt="" height="283" width="651"><figcaption></figcaption></figure>

```bash
# Filter logs by unit (-u) and time range
journalctl -u nginx.service --since yesterday --until now

# Follow logs in real time (-f) showing the last 50 lines (-n)
journalctl -u nginx.service -n 50 -f

# Show logs from the current boot only
journalctl -b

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

> **Tip:** On `systemd`-based systems, **systemd timers** (`systemctl list-timers`) are a modern alternative to `cron` with built-in `journald` logging, dependency ordering, and missed-run catch-up (`Persistent=true`).

## Alternatives

The `alternatives` (or `update-alternatives` on Debian/Ubuntu) command manages symbolic links that determine the default version of a command when multiple versions are installed (e.g., Java, Python, or text editors).

- [alternatives Command in Linux — TutorialsPoint](https://www.tutorialspoint.com/unix_commands/alternatives.htm)
