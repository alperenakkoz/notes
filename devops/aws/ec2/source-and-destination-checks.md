# Source and Destination Checks

By default, every EC2 instance performs **source/destination checks**, ensuring it can only send or receive network traffic where the instance itself is the actual source or destination.

## Enabled vs. Disabled

| Setting | Behavior | Use Cases |
| --- | --- | --- |
| **Enabled *(default)*** | Instance drops traffic where it is not the source or destination | Standard application, web, and database EC2 instances |
| **Disabled** | Instance can forward/route packets on behalf of other instances | **NAT instances**, **routers**, **virtual firewalls** |

> **Warning:** You must **disable** source/destination checks on any EC2 instance acting as a **NAT instance**, **router**, or **virtual firewall**, or forwarded traffic will be dropped.

## Disabling via AWS CLI

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --no-source-dest-check
```
