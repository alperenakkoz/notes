---
description: Secure Shell and secure copy
---

# SSH and SCP

Secure remote shell access (`ssh`) and encrypted file transfer (`scp`) over SSH.

## SSH

`ssh-keygen` generates a key pair (two files):
- **Private key**: `~/.ssh/id_ed25519` (default on modern OpenSSH; keep permissions `600`)
- **Public key**: `~/.ssh/id_ed25519.pub` (copied to `~/.ssh/authorized_keys` on the remote host)

> **Note:** **Ed25519** (`-t ed25519`) is the recommended key type — it is faster, shorter, and more secure than RSA. Legacy **DSA** keys were completely removed in OpenSSH 9.8+. Only use RSA (`-t rsa -b 4096`) when connecting to legacy systems that lack Ed25519 support.

### Common SSH Commands

```bash
# Generate an Ed25519 SSH key pair (recommended)
ssh-keygen -t ed25519 -C "your_email@example.com"

# Copy your public key to a remote server for key-based authentication
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@remote-server.com

# Connect to a remote server (use -p <port> for a custom port)
ssh user@remote-server.com

# Connect using a specific private key (identity file)
ssh -i /path/to/private-key user@remote-server.com

# Run a single command on a remote server
ssh user@remote-server.com 'ls -l /home/user'

# Connect through a bastion / jump host (safer than agent forwarding -A)
ssh -J user@bastion.example.com user@internal-server

# Local port forwarding (forward local 8080 to remote 127.0.0.1:80)
ssh -L 8080:127.0.0.1:80 user@remote-server.com

# Close an SSH session
exit
```

> **Warning:** Avoid `ssh -A` (agent forwarding) through untrusted jump hosts, since root on the intermediate host can access your forwarded agent socket. Prefer `ssh -J` (`ProxyJump`) instead.

### SSH Config (`~/.ssh/config`)

Define host aliases to avoid repeating flags:

```text
Host prod-app
  HostName 10.0.1.25
  User deploy
  IdentityFile ~/.ssh/id_ed25519
  ProxyJump deploy@bastion.example.com
```

Then connect with simply `ssh prod-app`.

## SCP

**SCP** (`scp`) transfers files securely over SSH.

> **Note:** Since **OpenSSH 9.0+**, `scp` uses the **SFTP protocol** by default under the hood (pass `-O` only when talking to legacy servers without SFTP). For large, recurring, or resumable transfers, prefer `rsync -avz`.

### Common Options

| Flag | Meaning |
| --- | --- |
| `-r` | Recursively copy entire directories |
| `-P <port>` | Specify a custom SSH port (uppercase `P`, unlike `ssh -p`) |
| `-i <file>` | Use a specific private key for authentication |
| `-J <jump>` | Transfer via a jump host (`ProxyJump`) |
| `-p` | Preserve modification times, access times, and modes |

### Examples

```bash
# Basic syntax
scp [options] [source] [destination]

# Copy a local file to a remote server
scp /path/to/local/file username@remote_host:/path/to/remote/directory/

# Copy a file from a remote server to the local machine
scp username@remote_host:/path/to/remote/file /path/to/local/directory/

# Copy a directory recursively using a custom port
scp -r -P 2222 /path/to/local/directory username@remote_host:/path/to/remote/directory/
```
