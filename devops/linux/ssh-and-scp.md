---
description: Secure Shell and secure copy
---

# SSH and SCP

## SSH

`ssh-keygen` generates a key pair (two files):
- **Private key**: `~/.ssh/id_ed25519` (default on modern OpenSSH) or `~/.ssh/id_rsa` (with `-t rsa`)
- **Public key**: `~/.ssh/id_ed25519.pub` or `~/.ssh/id_rsa.pub`

```bash
# Connect to a remote server (use -p <port> for a custom port)
ssh user@remote-server.com

# Connect using a specific private key (identity file)
ssh -i /path/to/private-key.pem user@remote-server.com

# Run a single command on a remote server
ssh user@remote-server.com 'ls -l /home/user'

# Generate an SSH key pair
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

# Copy your public key to a remote server for key-based authentication
ssh-copy-id -i ~/.ssh/id_rsa.pub user@remote-server.com

# Enable SSH agent forwarding (e.g., jumping via an intermediate server)
ssh -A user@intermediate-server.com

# Close an SSH session
exit
```

## SCP

**SCP** (Secure Copy Protocol) transfers files securely over SSH.

```bash
# Basic syntax
scp [options] [source] [destination]

# Copy a local file to a remote server
scp /path/to/local/file username@remote_host:/path/to/remote/directory/

# Copy a file from a remote server to the local machine
scp username@remote_host:/path/to/remote/file /path/to/local/directory/

# Copy a directory recursively from local to remote
scp -r /path/to/local/directory username@remote_host:/path/to/remote/directory/

# Common options:
# -r : Recursively copy entire directories
# -P : Specify a custom SSH port (uppercase P)
# -i : Use a specific private key for authentication
```
