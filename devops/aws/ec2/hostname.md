# Hostname

```bash
hostname

##ensure your cloud init configuration will preserve host name changes
sudo nano /etc/cloud/cloud.cfg

sudo hostnamectl set-hostname abc.com
sudo reboot
```

IPv4 only;

Us-east-1 : private ipv4.ec2.internal       ip-10-24-34-0.ec2.internal

other regions: private ipv4.region name.compute.internal ip-10-24-34-0.ca-central-1.compute.internal

***

If dual stack you can choose. If IPv6 uses this;

Us-east-1: ec2-instance-id.ec2.internal

other regions: private-ipv4-address.region name.compute.internal
