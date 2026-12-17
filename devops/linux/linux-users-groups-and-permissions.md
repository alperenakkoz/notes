# Linux Users, Groups and Permissions

Managing local user accounts, groups, privilege escalation (`sudo`), file permissions, special bits, attributes, `umask`, and Mandatory Access Control (SELinux / AppArmor).

## Account Databases

<figure><img src="https://miro.medium.com/v2/resize:fit:677/1*6iriM3c5_D66NteEE8IFgA.png" alt="" height="456" width="677"><figcaption><p><a href="https://www.geeksforgeeks.org/understanding-the-etc-passwd-file/">Understanding the /etc/passwd File — GeeksforGeeks</a></p></figcaption></figure>

```bash
cat /etc/passwd
```

<figure><img src="https://miro.medium.com/v2/resize:fit:367/1*tIFUw5TcZ6sElMb_jJv0bw.jpeg" alt="" height="191" width="367"><figcaption><p><a href="https://www.cyberciti.biz/faq/understanding-etcgroup-file/">Understanding /etc/group File in Linux — nixCraft</a></p></figcaption></figure>

```bash
cat /etc/group
```

## User Commands

```bash
# Create a user (-m creates the home directory; -p expects an encrypted password hash)
sudo useradd -g MainGROUP -G GROUPs -p ENCRYPTED_PASSWORD -s SHELL -m USERNAME

# View default useradd settings
useradd -D

# Delete a user (-r also removes the home directory and mail spool)
sudo userdel -r USERNAME

# Modify an existing user (append to supplementary group; omit -a overwrites existing groups)
sudo usermod -aG GROUPNAME USERNAME

# Change password
sudo passwd [USERNAME]
```

## Group Commands

```bash
sudo groupadd -U USERS GROUPNAME
sudo groupdel GROUPNAME

# Append users (-U) to the group without removing existing members
sudo groupmod -a -U USERS GROUPNAME

# Show groups the current user belongs to
groups

# Show UID, GID, and all group memberships for a user
id <username>
# uid=1002(username) gid=1002(a) groups=1002(a),1003(b),1004(c)
```

## Switching Users & `sudo`

```bash
# Start a login shell as another user
su - USERNAME

# Preferred on modern systems (works even when root password login is disabled)
sudo -i                 # Root login shell
sudo -u USERNAME -i     # Login shell as USERNAME
```

### `visudo`

`visudo` safely edits `/etc/sudoers` (validating syntax before saving), which controls which users and groups can run commands with `sudo`.

- [Guide to Linux visudo Command — Baeldung on Linux](https://www.baeldung.com/linux/visudo-command-tutorial)

> **Tip:** Prefer placing custom rules in drop-in files under `/etc/sudoers.d/` (edited via `sudo visudo -f /etc/sudoers.d/custom`) rather than modifying `/etc/sudoers` directly.

## Permissions

<figure><img src="https://miro.medium.com/v2/resize:fit:533/1*bJRHn0wWDnXZmNJ31Oc7Rg.png" alt="" height="279" width="533"><figcaption><p><a href="https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions">An Introduction to Linux Permissions | DigitalOcean</a></p></figcaption></figure>

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*bVk13dhE2r0p5S43_WQGyA.png" alt="" height="299" width="700"><figcaption><p><a href="https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions">An Introduction to Linux Permissions | DigitalOcean</a></p></figcaption></figure>

```bash
ls -l
```

- [What is the number between file permission and owner in `ls -l` output? — Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/43046/what-is-the-number-between-file-permission-and-owner-in-ls-l-command-output)

<figure><img src="https://miro.medium.com/v2/resize:fit:506/1*aPefs-uJoJk298Dh4-aESw.png" alt="" height="291" width="506"><figcaption><p><a href="https://www.geeksforgeeks.org/set-file-permissions-linux/">How to Set File Permissions in Linux — GeeksforGeeks</a></p></figcaption></figure>

### Numeric & Symbolic Modes

| Permission | Symbol | Octal | Common Modes |
| --- | --- | --- | --- |
| Read | `r` | `4` | `644` (`rw-r--r--`) — standard files |
| Write | `w` | `2` | `755` (`rwxr-xr-x`) — directories & executables |
| Execute | `x` | `1` | `600` (`rw-------`) — private keys & secrets |
| None | `-` | `0` | `700` (`rwx------`) — private directories (e.g., `~/.ssh`) |

```bash
# Symbolic: u = user, g = group, o = other, a = all
# Operators: + = add, - = remove, = = set exact permissions
chmod a+x script.sh
chmod 644 file.txt
chmod 755 directory/
```

### Special Bits

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*QIFHXljA_BaFf_tsfpxMlg.png" alt="" height="263" width="700"><figcaption><p><a href="https://imzye.com/Linux/linux-setuid-setgid/">What is SetUID SetGID &amp; Sticky bit in Linux — Yi's wiki</a></p></figcaption></figure>

| Special Bit | Octal | Symbolic | Effect |
| --- | --- | --- | --- |
| **SUID** | `4` | `u+s` | Executable runs with the file owner's privileges |
| **SGID** | `2` | `g+s` | Executable runs with group privileges; new files in a directory inherit the directory's group |
| **Sticky Bit** | `1` | `o+t` | On a directory (e.g., `/tmp`), only the file owner or root can delete/rename files inside |

- [Why do `chmod 1777` and `chmod 3777` both set the sticky bit? — Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/64126/why-does-chmod-1777-and-chmod-3777-both-set-the-sticky-bit)

```bash
chmod u+s xxx   # Set SUID
chmod g+s xxx   # Set SGID
chmod o+t xxx   # Set sticky bit
chmod 4775 xxx  # Set SUID (4)
chmod 2775 xxx  # Set SGID (2)
chmod 1775 xxx  # Set sticky bit (1)
chmod 3775 xxx  # Set SGID + sticky bit (2 + 1)
chmod 5775 xxx  # Set SUID + sticky bit (4 + 1)
chmod 7775 xxx  # Set SUID + SGID + sticky bit (4 + 2 + 1)
```

### Change Owner / Group

```bash
# Change owner and group recursively (-h affects symlinks themselves)
sudo chown -hR USERNAME:GROUPNAME directoryName
sudo chgrp -hR GROUPNAME directoryName
```

### File Attributes

- [chattr and the Meaning of the lsattr Command Output — Baeldung on Linux](https://www.baeldung.com/linux/lsattr-chattr-attributes)

```bash
lsattr
# + adds an attribute, - removes it
sudo chattr +i filename
# Common attributes: i = immutable, a = append-only, s = secure delete, u = undeletable
```

### Umask

- [Umask command in Linux with examples — GeeksforGeeks](https://www.geeksforgeeks.org/umask-command-in-linux-with-examples/)

Default permissions for newly created files and directories are determined by masking bits from the base permissions (`666` for files, `777` for directories) using `base & ~umask`. With the default umask `0022`, directories get `755` and files get `644`.

```bash
# Show current umask (e.g., 0022)
umask

touch z
ls -l z
# -rw-r--r--  (with umask 0000: -rw-rw-rw-)

mkdir folder
ls -ld folder
# drwxr-xr-x  (with umask 0000: drwxrwxrwx)
```

### SELinux (Security-Enhanced Linux)

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*sang2fLyX0sA2dSlRIGLvg.png" alt="" height="350" width="700"><figcaption><p><a href="https://www.geeksforgeeks.org/what-is-selinux/">What is SELinux? — GeeksforGeeks</a></p></figcaption></figure>

SELinux (default on RHEL, Fedora, Rocky, AlmaLinux) operates in one of three modes:

1. **Enforcing** — Denies unauthorized actions and logs violations.
2. **Permissive** — Allows actions but logs what would have been denied.
3. **Disabled** — SELinux policy enforcement is turned off.

```bash
# Check current SELinux mode
getenforce

# Temporarily switch to permissive mode until reboot
sudo setenforce 0
```

> **Note:** Ubuntu and Debian ship with **AppArmor** (`aa-status`) as their default Mandatory Access Control framework instead of SELinux.
