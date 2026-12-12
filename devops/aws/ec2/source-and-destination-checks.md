# Source and Destination Checks

The EC2 Source and Destination Check (when enabled), restricts an instance to only send and receive traffic where it is the source or destination. Default is enabled.

Disabling it useful in cases where you need an EC2 instance to pass through though it like utilizing the instance for NAT.

```bash
aws ec2 modify-instance-attribute 
--instance-id i-1234567890abcdef0 
--no-source-dest-check
```

> You must disable source/destination checks if the instance runs services such as network address translation, routing, or firewalls.
