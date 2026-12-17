# File Sharing and Remote Access

Common network protocols for mounting remote file systems and administering servers or desktops over a network.

## Protocol Comparison

| Protocol | Default Port(s) | Category | Primary Use Case | Security Notes |
| --- | --- | --- | --- | --- |
| **NFS** (Network File System) | `2049` (TCP/UDP) | File Sharing | Mounting remote directories as local filesystems in Linux/UNIX environments. | Prefer **NFSv4** (single port `2049`, supports Kerberos authentication and TLS in NFSv4.2). |
| **SMB** (Server Message Block) | `445` (TCP) | File Sharing | Network file and printer sharing primarily on Windows (supported on Linux/macOS via Samba). | Always use **SMBv3** with encryption and signing enabled. |
| **SSH** (Secure Shell) | `22` (TCP) | Remote Access | Encrypted command-line administration, port forwarding/tunneling, and file transfers (`scp`/`sftp`). | Prefer key-based authentication over passwords; disable root password login. |
| **RDP** (Remote Desktop Protocol) | `3389` (TCP/UDP) | Remote Access | Microsoft's graphical remote desktop protocol for Windows workstations and servers. | Enable Network Level Authentication (NLA) and avoid exposing directly to the internet. |
| **VNC** (Virtual Network Computing) | `5900+` (TCP) | Remote Access | Cross-platform graphical desktop sharing using the RFB (Remote Framebuffer) protocol. | Often unencrypted by default—tunnel VNC over SSH or a VPN. |

## Security Best Practices

> **Warning:** **SMBv1 is deprecated and severely insecure** (exploited by ransomware such as WannaCry/EternalBlue). Disable SMBv1 everywhere and enforce **SMBv3** (which adds AES encryption, end-to-end signing, and multi-channel performance).

> **Tip:** Never expose **RDP (`3389`)**, **VNC (`5900+`)**, or **SMB (`445`)** directly to the public internet. Place them behind a VPN (such as WireGuard), bastion host, or zero-trust access proxy.
