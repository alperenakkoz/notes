# Linux

#### Distros <a href="#id-589e" id="id-589e"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*1D1L1Gll8x3NfLfI3hMd1g.png" alt="" height="481" width="700"><figcaption><p><a href="https://en.wikipedia.org/wiki/List_of_Linux_distributions">List of Linux distributions — Wikipedia</a></p></figcaption></figure>

There are many different distributions for all kinds of needs. Selecting the most suitable one for you is up to you.

#### Linux File System <a href="#id-25a2" id="id-25a2"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*zmrrY2JgL-rMhvNF342c9w.png" alt="" height="386" width="700"><figcaption><p><a href="https://www.linuxfoundation.org/blog/blog/classic-sysadmin-the-linux-filesystem-explained">Classic SysAdmin: The Linux Filesystem Explained — Linux Foundation</a></p></figcaption></figure>

Unlike Windows, which uses letters to designate drives, Linux uses a hierarchical file system rooted at the root directory. In Linux, file extensions are optional.

```bash
#to determine a file's type use this
file a.txt
```

[Inodes and the Linux filesystem](https://www.redhat.com/en/blog/inodes-linux-filesystem)

Inodes act as unique identifiers for files and directories within a file system. Each file or directory has a corresponding inode, which contains crucial information about the file or directory.

[unix — What is the difference between a symbolic link and a hard link? — Stack Overflow](https://stackoverflow.com/questions/185899/what-is-the-difference-between-a-symbolic-link-and-a-hard-link)

#### Swap Space <a href="#d9a8" id="d9a8"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*EDlImlszkNhRWH2d2g3dcw.png" alt="" height="367" width="700"><figcaption><p><a href="https://phoenixnap.com/kb/swap-space">Swap Space in Linux: What It Is &#x26; How It Works</a></p></figcaption></figure>

```bash
#show the details about an existing swap space
swapon -s
cat /proc/swaps

#command to see RAM and swap space usage in Linux
free -m

#turn off a swap
sudo swapoff /[swap_path]

#create a swap
sudo mkswap /[swap_path]

#Enable the swap space
sudo swapon /[swap_path]
```

Check ideal sizes based on your system.

#### Disk Quotas <a href="#id-625d" id="id-625d"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:549/1*jWeHNr_p6N_0X29p61dwMQ.png" alt="" height="279" width="499"><figcaption><p><a href="https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/7/html/storage_administration_guide/ch-disk-quotas">Chapter 17. Disk Quotas | Red Hat Product Documentation</a></p></figcaption></figure>

This helps prevent individual users from monopolizing disk space and ensures fair resource allocation for all users on a shared system.

#### Booting Process <a href="#d2f4" id="d2f4"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:699/1*JQ87J-ezIWHe9P01lu6eEw.png" alt="" height="506" width="635"><figcaption><p><a href="https://www.enablegeek.com/tutorial/linux-understanding-the-boot-process/">Linux: Understanding the boot process — EnableGeek</a></p></figcaption></figure>

#### Runlevels <a href="#c8d7" id="c8d7"></a>

Press enter or click to view image in full size

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*ZAHWWUiqqBWXdWcKgbJ5QQ.png" alt="" height="399" width="700"><figcaption><p><a href="https://www.geeksforgeeks.org/run-levels-linux/">Run Levels in Linux — GeeksforGeeks</a></p></figcaption></figure>

Runlevel 5 and 3 very similar but 5 support GUI. If you want just a CLI then use Runlevel 3 with;

```bash
#for runtime
sudo init 3

#permanent change
sudo systemctl set-default multi-user.target
```

#### Shells <a href="#id-8ac3" id="id-8ac3"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*ew168a3FhObqYlUh4L8IRA.png" alt="" height="350" width="700"><figcaption><p><a href="https://phoenixnap.com/kb/linux-shells">8 Types of Linux Shells</a></p></figcaption></figure>

Most popular one is bash. Different shells gives different functionality.

```bash
#find your default shell
grep `whoami` /etc/passwd
echo $SHELL

#current shell
echo $0

#list all shells
cat /etc/shells

#change shell
sh
bash

#change default shell
sudo usermod --shell /bin/bash $USER
chsh -s /bin/bash $USER
#or edit passwd file directly
nano /etc/passwd
```

#### Logical Volume Manager — LVM <a href="#id-2632" id="id-2632"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*UN7pqiTMfQzgD2GRbkSBag.png" alt="" height="394" width="700"><figcaption><p><a href="https://www.xmodulo.com/use-lvm-linux.html">How to use LVM in Linux</a></p></figcaption></figure>

```bash
#Physical Volumes
pvcreate /PartitonPath
pvdisplay
pvscan
pvremove /PartitonPath

#Volume Group
vgcreate VOLUME-NAME /PartitonPaths
vgdisplay
vgremove VOLUME-NAME

#Logical Volume
lvcreate -L 100M -n LV-NAME VOLUME-NAME
lvcreate --name LV-NAME -l 50%FREE VOLUME-NAME
lvdisplay
lvremove /dev/VOLUME-NAME/LV-NAME

#Determine file system
mkfs.ext4 /dev/VOLUME-NAME/LV-NAME

#mount
mount /dev/VOLUME-NAME/LV-NAME /lvm-mount/
```

#### [Difference Between .bashrc, .bash-profile, and .profile](https://www.tutorialspoint.com/difference-between-bashrc-bash-profile-and-profile) <a href="#id-99d2" id="id-99d2"></a>

#### Archives <a href="#e6ba" id="e6ba"></a>

```bash
#Create new archive (create, verbose, filename)
tar -cvf NAME.tar file1 directory1

#Extract (extract, verbose, filename)
tar -xvf NAME.tar

#Look inside(list, verbose, filename)
tar -tvf NAME.tar

#Compress(create, gzip, verbose, filename)
tar -czvf NAME.tar.gz file1 directory1
```

#### [How To Use Systemctl to Manage Systemd Services and Units | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-and-units) <a href="#id-6f76" id="id-6f76"></a>

systemctl is a command-line tool used to manage system services in Linux. Services are essential background processes that provide various functionalities on a Linux system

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

#### Journald (logging) <a href="#id-2dd0" id="id-2dd0"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:649/1*FNv5qAdbDIESJlxE75I7eg.jpeg" alt="" height="425" width="590"><figcaption></figcaption></figure>

Centralized logging. Logging gathered in Systemd-journald and queried by journalctl.

[How To Use Journalctl to View and Manipulate Systemd Logs | DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs)

<figure><img src="https://miro.medium.com/v2/resize:fit:716/1*VKKI0MINDA1fuvkslh8kyw.jpeg" alt="" height="283" width="651"><figcaption></figcaption></figure>

```bash
# u for unit
journalctl -u nginx.service --since yesterday --until now 

# p log level. shows err to emerg
journalctl -p err
journalctl -p 3
```

#### Crontab (scheduling) <a href="#id-1023" id="id-1023"></a>

[Automate your Linux system tasks with cron](https://www.redhat.com/en/blog/automate-linux-tasks-cron)

[A good site for creating cronjob](https://crontab.guru/)

```bash
# show cronjobs
crontab -l

# to add cronjob. opens cronfile
crontab -e
```

#### [alternatives Command in Linux](https://www.tutorialspoint.com/unix_commands/alternatives.htm)[<br>](https://medium.com/tag/linux?source=post_page-----e1542b4eed11---------------------------------------) <a href="#id-00b6" id="id-00b6"></a>
