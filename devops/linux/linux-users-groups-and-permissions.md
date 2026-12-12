# Linux Users, Groups and Permissions

<figure><img src="https://miro.medium.com/v2/resize:fit:677/1*6iriM3c5_D66NteEE8IFgA.png" alt="" height="456" width="677"><figcaption><p><a href="https://www.geeksforgeeks.org/understanding-the-etc-passwd-file/">Understanding the /etc/passwd File — GeeksforGeeks</a></p></figcaption></figure>

```bash
cat /etc/passwd
```

<figure><img src="https://miro.medium.com/v2/resize:fit:367/1*tIFUw5TcZ6sElMb_jJv0bw.jpeg" alt="" height="191" width="367"><figcaption><p><a href="https://www.cyberciti.biz/faq/understanding-etcgroup-file/">Understanding /etc/group File in Linux — nixCraft</a></p></figcaption></figure>

```bash
cat /etc/group
```

#### User Commands <a href="#id-3173" id="id-3173"></a>

```bash
#m for creating home directory
useradd -g MainGROUP -G GROUPs -p PASSWORD -s SHELL -m USERNAME

#look defaults
useradd -D

#r for deleting home directory
userdel -r USERNAME

#modify user
usermod USERNAME

#managing passwords
passwd
```

#### Group Commands <a href="#bfdc" id="bfdc"></a>

```bash
groupadd -U USERS GROUPNAME
groupdel GROUPNAME

# append the users mentioned by -U option to the group 
# without removing existing user members
groupmod -a -U USERS GROUPNAME

groups
```

#### Id <a href="#id-5140" id="id-5140"></a>

```bash
id <username>
#uid=1002(username) gid=1002(a) groups=1002(a),1003(b),1004(c)
```

#### Switch User <a href="#id-5140" id="id-5140"></a>

```bash
#  su [options] [-] [user [argument...]]
su USERNAME
```

#### Visudo <a href="#id-4285" id="id-4285"></a>

`visudo` is a command-line utility in Linux and other Unix-like operating systems that safely edits the `/etc/sudoers` file, which controls the permissions and privileges for users executing commands with `sudo`.

[Guide to Linux visudo Command | Baeldung on Linux](https://www.baeldung.com/linux/visudo-command-tutorial)

### Permissions <a href="#dd62" id="dd62"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:533/1*bJRHn0wWDnXZmNJ31Oc7Rg.png" alt="" height="279" width="533"><figcaption><p><a href="https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions">An Introduction to Linux Permissions | DigitalOcean</a></p></figcaption></figure>

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*bVk13dhE2r0p5S43_WQGyA.png" alt="" height="299" width="700"><figcaption><p><a href="https://www.digitalocean.com/community/tutorials/an-introduction-to-linux-permissions">An Introduction to Linux Permissions | DigitalOcean</a></p></figcaption></figure>

```bash
ls -l
```

[What is the number between file permission and owner in ls -l command output? — Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/43046/what-is-the-number-between-file-permission-and-owner-in-ls-l-command-output)

<figure><img src="https://miro.medium.com/v2/resize:fit:506/1*aPefs-uJoJk298Dh4-aESw.png" alt="" height="291" width="506"><figcaption><p><a href="https://www.geeksforgeeks.org/set-file-permissions-linux/">How to Set File Permissions in Linux — GeeksforGeeks</a></p></figcaption></figure>

```bash
#u - user, g - group, o - other, a - all
#+ add, - remove, = set only the specified make other 0
chmod a+x file
chmod 111 file
```

#### Special Bits <a href="#id-4229" id="id-4229"></a>

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*QIFHXljA_BaFf_tsfpxMlg.png" alt="" height="263" width="700"><figcaption><p><a href="https://imzye.com/Linux/linux-setuid-setgid/">What is SetUID SetGID &#x26; Sticky bit in Linux — Yi’s wiki</a></p></figcaption></figure>

[permissions — Why does “chmod 1777” and “chmod 3777” both set the sticky bit? — Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/64126/why-does-chmod-1777-and-chmod-3777-both-set-the-sticky-bit)

```bash
chmod u+s xxx # set setuid permission
chmod g+s xxx # set setgid permission
chmod o+t xxx # set sticky bit permission
chmod 4775 xxx # set setuid permission
chmod 2775 xxx # set setgid permission
chmod 1775 xxx # set sticky bit permission
chmod 3775 xxx # set sticky bit and setgid permission
chmod 5775 xxx # set sticky bit and setuid permission
chmod 7775 xxx # set sticky bit, setuid, setgid permission
```

#### Change Owner/Group <a href="#id-1f63" id="id-1f63"></a>

```bash
# change user recursively
chown -hR USERNAME:GROUPNAME directoryName
chgrp -hR GROUPNAME directoryName
```

#### Attributes <a href="#id-6815" id="id-6815"></a>

[chattr and the Meaning of the lsattr Command Output | Baeldung on Linux](https://www.baeldung.com/linux/lsattr-chattr-attributes)

```bash
lsattr
# + for add, - for delete
chattr +i filename
# i immutable, a append only, s secure delete, u undeletable
```

#### Umask <a href="#id-7ab2" id="id-7ab2"></a>

[Umask command in Linux with examples — GeeksforGeeks](https://www.geeksforgeeks.org/umask-command-in-linux-with-examples/)

Created files have the permission based on umask. Calculated with subtraction. 777–0022 (mask value) for directories. 666–0022 (mask value) for files.

```bash
# shows set value. 0022
umask

touch z
ls -l z
# -rw-r--r--
# if umask was 0000 -rw-rw-rw-

mkdir folder
ls -l folder
# drwxr-xr-x
# if umask was 0000 drwxrwxrwx
```

#### SELinux (Secure Linux) <a href="#b66e" id="b66e"></a>

Press enter or click to view image in full size

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*sang2fLyX0sA2dSlRIGLvg.png" alt="" height="350" width="700"><figcaption><p><a href="https://www.geeksforgeeks.org/what-is-selinux/">What is SELinux? — GeeksforGeeks</a></p></figcaption></figure>

1- Enforcing : Deny and log.\
2- Permissive: log\
3- Disabled
