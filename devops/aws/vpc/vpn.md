# VPN

**AWS VPN** lets you establish a **secure and private tunnel** from your network or device to AWS global network. It uses IPSec

#### **1. AWS Client VPN**

**AWS Client VPN** is a fully managed, scalable VPN service that allows you to securely connect your **end-user devices** (laptops, desktops, etc.) to AWS or on-premises networks.&#x20;

*   **Authentication**: The service supports multiple authentication methods:

    * **Active Directory (AD)** (either AWS Directory Service).
    * **Mutual Authentication** using certificates.
    * **Federation Authentication** (Single Sign-on SAML)

    Specs;

    * Uses a single tunnel
    * Use security groups for granular control
    * Use AD groups for granular control
    * Self-service portal to download AWS VPN desktop client

    Roles;
* Admins
* Clients

> You can use this to connect an RDS instance that is only in private subnet.

***

#### **2. AWS Site-to-Site VPN**

**AWS Site-to-Site VPN** allows you to establish a secure and encrypted connection between your **on-premises network** (data centers, branch offices) and your **VPC** in AWS over the public internet.

**How It Works:**

* **Virtual Private Gateway**: AWS creates a **VGW** (a virtual private gateway) on the VPC side, and you deploy a compatible VPN appliance (a **customer gateway**) on your on-premises side.
* Customer gateway (CGW)
* Customer gateway device : a physical or software application
* Transit gateway for multiples

[https://docs.aws.amazon.com/vpn/latest/s2svpn/Examples.html](https://docs.aws.amazon.com/vpn/latest/s2svpn/Examples.html)

Features:

* IKEv2 , NAT traversal, [ASN](https://www.cloudflare.com/learning/network-layer/what-is-an-autonomous-system/) 2 byte CGW, 4 Byte VGW
* Cloudwatch metrics
* Additional encrpytion options : AES 256 bit, SHA-2 hashing etc.
* **Support for IPv6 for Transit Gateway**
* **AWS Global Accelerator**&#x20;
* You can Attach it to **AWS Cloud WAN**

**Pricing:**

* Data out of from EC2 to the Internet
* Each VPN connection hour

Limitations:

* **IPv6 for not supported except for Transit Gateway**
* Recommend to use non-overlapping CIDR blocks for your network.
* Does not support [Path MTU discovery](https://en.wikipedia.org/wiki/Path_MTU_Discovery)

***

#### **3. AWS VPN CloudHub**

**AWS VPN CloudHub** is a solution designed for securely connecting multiple on-premises networks (or remote offices) to AWS over the internet. It is used when you have **multiple remote networks** (not just one) that need to securely communicate with each other over AWS.

**How It Works:**

* **Multiple VPN Connections**: You establish **multiple Site-to-Site VPN connections** between each of your remote sites and a central VPC in AWS.
* **Hub and Spoke Model**: The AWS VPC acts as a **hub**, and your on-premises networks act as **spokes**.
* **Inter-Site Communication**: Once connected to AWS, remote sites can communicate with each other using the AWS VPC as the intermediary.

***

#### Virtual Private Gateway (VGW)

VPN endpoint on the Amazon side of Site-to-Site VPN connection that can be attached to a single VPC.

When you create a VGW you need to assign an Amazon Autonomous System Number (ASN)  (which is 64512) or custom ASN. **Once you create, you cannot change the ASN**

#### Customer Gateway (CGW)

It's a resource that you create **in AWS that represents the customer gateway device** in your on-premises network. When you configure your CGW you'll set;

* [BPG](https://en.wikipedia.org/wiki/Border_Gateway_Protocol) ASN for your device
* IP address of customer gateway external device
* Private certificate provisioned by ACM (AWS Certificate Manager)
* Also configure the device itself

#### Transit Gateway (TGW)

A transit gateway is a transit hub that you can use to interconnect your VPCs and your on-premises networks. It can support IPv4 and IPv6 traffic inside the VPN tunnels.
