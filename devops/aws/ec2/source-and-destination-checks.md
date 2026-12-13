# Source and Destination Checks

By default, every EC2 instance performs **source/destination checks**, ensuring it can only send or receive traffic where it is the actual source or destination.

> **Info:** You must **disable** source/destination checks on instances that route or forward traffic for other instances—such as **NAT instances**, **routers**, or **virtual firewalls**.

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --no-source-dest-check
```
