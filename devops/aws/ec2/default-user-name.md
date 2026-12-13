# Default User Names

When connecting via **AWS Systems Manager Session Manager**, you start as `ssm-user`. Switch to the default OS user when needed to run user-specific commands:

```bash
whoami # ssm-user
sudo su - ec2-user
```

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
