# Connecting EC2 instances

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/connect.html)

<table><thead><tr><th width="170">Connection option</th><th width="121">Instance OS</th><th width="176">Inbound traffic rule</th><th width="88">IAM permissions</th><th width="134">Instance role</th><th width="181">Software on instance</th><th width="246">Software on connecting system</th><th>Key pair</th></tr></thead><tbody><tr><td>SSH client(Port 22)</td><td>Linux</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>Yes</td></tr><tr><td>EC2 Instance Connect (short lived SSH keys)</td><td>Linux</td><td>Yes</td><td>Yes</td><td>No</td><td>Yes ¹</td><td>No</td><td>No</td></tr><tr><td>PuTTY</td><td>Linux</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>Yes</td></tr><tr><td>RDP client</td><td>Windows</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>Yes</td><td>Yes ²</td></tr><tr><td>Fleet Manager</td><td>Windows</td><td>No</td><td>Yes</td><td>Yes</td><td>Yes ¹</td><td>No</td><td>Yes</td></tr><tr><td>Session Manager</td><td>Linux, Windows</td><td>No</td><td>Yes</td><td>Yes</td><td>Yes ¹</td><td>No</td><td>No</td></tr><tr><td>EC2 Instance Connect Endpoint</td><td>Linux, Windows</td><td>Yes</td><td>Yes</td><td>No</td><td>No</td><td>No</td><td>No ³</td></tr></tbody></table>

¹ The required software is only pre-installed on certain AMIs. You can manually install the required software as needed on supported operating systems.

² The key pair is only required if you are using the randomly generated password for the local Administrator user account.

³ A key pair is required if you use the SSH connection method.

***

[https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-serial-console.html](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-serial-console.html)

With the EC2 serial console, you have access to your Amazon EC2 instance's serial port, which you can use to troubleshoot boot, network configuration, and other issues. The serial console does not require your instance to have any networking capabilities. With the serial console, you can enter commands to an instance as if your keyboard and monitor are directly attached to the instance's serial port. **The serial console session lasts during instance reboot and stop.** During reboot, you can view all of the boot messages from the start.

<br>
