# Default User Names

## Default User Names by AMI

| Operating System / AMI | Default User |
| --- | --- |
| **Amazon Linux** | `ec2-user` |
| **CentOS** | `centos` or `ec2-user` |
| **Debian** | `admin` |
| **Fedora** | `ec2-user` |
| **RHEL** | `ec2-user` or `root` |
| **SUSE** | `ec2-user` or `root` |
| **Ubuntu** | `ubuntu` |
| **Oracle Linux** | `ec2-user` |
| **Bitnami** | `bitnami` |

---

## Connecting via SSM Session Manager

When connecting through **AWS Systems Manager Session Manager**, your shell starts as `ssm-user` rather than the AMI's default user. Switch to the default OS user when you need to run user-specific commands:

```bash
whoami # ssm-user
sudo su - ec2-user
```
