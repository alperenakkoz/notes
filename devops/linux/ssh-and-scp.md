---
description: Secure Shell and secure copy
---

# SSH and SCP

* The `ssh-keygen` command will create two files by default:
  * `~/.ssh/id_rsa` (private key)
  * `~/.ssh/id_rsa.pub` (public key)

```bash
# SSH into a remote server (interactive session)
ssh user@remote-server.com #-p .... for port

# SSH using an identity file (private key) for authentication
ssh -i /path/to/private-key.pem user@remote-server.com

# SSH with a remote command (run a command on the remote server)
ssh user@remote-server.com 'ls -l /home/user'

# Generate SSH key pair (if not already generated)
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Copy SSH public key to remote server for key-based authentication
ssh-copy-id -i ~/.ssh/id_rsa.pub user@remote-server.com

# SSH agent forwarding 
#(if you're connecting to another server via an intermediate one)
ssh -A user@intermediate-server.com

# Exit from an SSH session
exit
```

```bash
# SCP is a network protocol that allows secure file transfer
# It uses SSH (Secure Shell) for data transfer, providing encryption and security.

# Basic SCP command structure:
scp [options] [source] [destination]

# Example 1: Copying a local file to a remote server
scp /path/to/local/file username@remote_host:/path/to/remote/directory/

# Example 2: Copying a file from a remote server to the local machine
scp username@remote_host:/path/to/remote/file /path/to/local/directory/

# Example 3: Copying a directory recursively from a local machine to a remote server
scp -r /path/to/local/directory username@remote_host:/path/to/remote/directory/

# Common options:
# -r: Recursively copy entire directories.
# -P: Specify a custom port for SSH connection.
# -i: Use a specific private key for authentication.
```
