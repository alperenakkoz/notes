# EC2

#### EC2 (Elastic Compute Cloud)

Amazon EC2 is a service that allows you to run virtual machines (VMs) in the cloud. These VMs are called **instances**, and EC2 provides scalable computing power for various applications. You can think of it as renting a virtual server to run your apps, websites, or services without having to maintain physical hardware.

It's resizable compute capacity. It takes minutes to launch new instances. Anything and everything uses EC2 in underneath.

#### Instance Profile

* **Is a reference to an IAM role** that will be passed and assumed by EC2 instance when it starts up. It allows to avoid passing long live AWS credentials.
* If there was no previous EC2 instance profile attached **a hard reboot is required.** If you want to change the role disassociate and reassociate the profile or hard reboot.
* **One role only.**
* **You cannot see Instance profiles in management console.**

```
aws iam create-instance-profile
aws iam add-role-to-instance-profile
aws iam list-instance-profiles
aws iam get-instance-profile
aws ec2 associate-iam-instance-profile
```

#### EC2 Instance Lifecycle

Actions:

* Launch
* Stop
* Start
* Terminate
* Reboot : soft reboot in OS level
* Retire : hardware failure or end of life. It must be replaced or migrated.
* Recover : Recovers on new hardware if enabled. Keeps the configurations

States:

* Pending
* Running
* Stopping
* Stopped
* Shutting down
* Terminated

```bash
# -------------------------------
# 1. Prevent the instance from being stopped or terminated
# -------------------------------

# Prevent API termination
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --disable-api-termination

# Prevent accidental stop (disable API stop)
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --disable-api-stop

# To re-enable:
# aws ec2 modify-instance-attribute \
#   --instance-id i-1234567890abcdef0 \
#   --no-disable-api-stop


# -------------------------------
# 2. Set instance shutdown behavior (default is stop)
#    Options: stop | terminate
# -------------------------------

# Set shutdown behavior to *terminate* when OS issues shutdown
aws ec2 modify-instance-attribute \
  --instance-id i-1234567890abcdef0 \
  --instance-initiated-shutdown-behavior terminate


# -------------------------------
# 3. Enable EC2 Auto Recovery (Status Check failure) 
# default is enabled
# -------------------------------

aws ec2 modify-instance-maintenance-options \
  --instance-id i-1234567890abcdef0 \
  --auto-recovery disabled
```

<figure><img src="../../../.gitbook/assets/image (1).png" alt=""><figcaption></figcaption></figure>

[https://docs.aws.amazon.com/cli/latest/reference/ec2/get-console-screenshot.html](https://docs.aws.amazon.com/cli/latest/reference/ec2/get-console-screenshot.html)

***

#### Logs

EC2 management console allows you to **observe the system log** for the EC2 instance.

Logs can be delivered to CloudWatch installing the **CloudWatch Unified agent** and can be accessed through a CloudWatch Log group of the same name as the instance.

```bash
/var/log/cfn-init.log
/var/log/cloud-init.log ##AL1 / AL2 ONLY
##and others..
```
