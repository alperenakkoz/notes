# Connecting VPCs

#### **1. VPC Peering**

**VPC Peering** enables you to connect two VPCs (either in the same AWS account or across different AWS accounts) so that they can route traffic to each other using private IP addresses. It provides a secure, low-latency network connection between two VPCs, and traffic flows **via private IPs, which means it doesn’t traverse the public internet.**

* It's not a gateway/VPN connection\
  Does not rely on a seperate piece of physical hardware\
  There is no single point of failure
* Peered VPCs behave just like they are on the same network
* Uses star Configuration 1 central VPC - 4 other VPs
* **VPCs in the same region** (intra-region peering) or **VPCs in different regions** (inter-region peering).
* **VPCs in the same AWS account** or across **different AWS accounts**.
* **Routing**: After the peering connection is established (create then accept the connection), you must manually update the **route tables** in both VPCs to allow traffic to flow between them.
* Cross AZ or cross region incurs charges.
* You can update the inbound and outbound rules for your VPC Security groups to security groups in the peered VPC.

**Limitations of VPC Peering:**

1. **No Transitive Peering**: You cannot route traffic from one VPC to another VPC via a third VPC. For example, if VPC A is peered with VPC B, and VPC B is peered with VPC C, you cannot route traffic from VPC A to VPC C through VPC B.
2. **Overlapping CIDR**: VPC peering does not allow overlapping CIDR blocks between the peered VPCs. The CIDR ranges must be **disjoint**.

***

#### **2. VPC Endpoints**

**VPC Endpoints** are a crucial feature in AWS that allow you to **privately connect** your VPC to other AWS and other services.&#x20;

**Without vpc endpoint you needed to go through Internet to access but with this you are staying in AWS.** It eliminates things like IGW, NAT device, VPN, AWS Direct connect.

You don't require public IPv4 address.

There are two types of VPC endpoints:

* **Interface VPC Endpoints** (Powered by AWS PrivateLink)
* **Gateway VPC Endpoints**
* **Gateway Load Balancer Endpoints**

**1. Interface VPC Endpoints (AWS PrivateLink):**

**Interface endpoints** are  **Elastic Network Interfaces (**&#x45;NIs) with a private IP address. They serve as an entry point for traffic going to a supported service.

They cost money GB per AZ and hour.

**2. Gateway VPC Endpoints (AWS PrivateLink):**

**FREE**

* **For S3 and DynamoDB**: Gateway VPC Endpoints are specifically designed for services like **S3** and **DynamoDB**. These endpoints provide private connections from your VPC to these services, bypassing the public internet.
* **Route Tables**: When you create a gateway endpoint, you must add specific routes in your VPC’s route table to direct traffic to the endpoint for services like S3 or DynamoDB.

3. **Gateway Load Balancer Endpoints (AWS PrivateLink)**\
   You distribute traffic to a fleet of network appliances. Like firewalls, IDS/IPS...&#x20;

<figure><img src="../../../.gitbook/assets/image (5).png" alt=""><figcaption></figcaption></figure>

***

#### **3. AWS PrivateLink**

**AWS PrivateLink** is a broader service that allows you to securely connect your VPC to:

* Supported AWS services
* AWS services hosted in other AWS accounts
* supported AWS marketplace partner services

**How PrivateLink is Different from VPC Peering:**

* While **VPC Peering** allows two VPCs to communicate with each other using private IP addresses, **AWS PrivateLink** is about exposing specific services from one VPC to other VPCs (or AWS services), ensuring that the traffic doesn’t travel over the public internet.
* You create **Interface Endpoint(with ENI)** and **Service endpoint (with load balancer)**.

[Privatelink ready partner service](https://docs.aws.amazon.com/vpc/latest/privatelink/privatelink-access-saas.html)

***

4- **AWS Transit Gateway (TGW)**

**AWS Transit Gateway** is a highly scalable and fully managed service that enables you to connect **multiple VPCs** (Virtual Private Clouds) and on-premises networks through a **centralized hub**. It simplifies network architecture by acting as a **single point of connectivity** between multiple VPCs, VPN connections, and on-premises data centers.

Essentially, a **Transit Gateway** acts as a **hub-and-spoke** model, where the **hub** is the Transit Gateway, and the **spokes** are the VPCs and on-premises networks. This model significantly reduces the need for **VPC Peering** (which can become complex to manage as the number of VPCs grows).

You attach VPCs to the Transit Gateway via **VPC attachments**. Each VPC can connect to a Transit Gateway, and traffic between VPCs will flow through it. You can also connect on-premises networks via **VPN** or **Direct Connect** to the Transit Gateway, providing secure connectivity between your on-premises environment and AWS cloud.

The Transit Gateway uses **centralized route tables** to control the flow of traffic between the attached VPCs and networks.

* Leverages AWS RAM
* Operates as a virtual route at the **regional level**
* Each attachment can handle up to 50 Gbit/Second of traffic
* You can peer connection with other Transit Gateways
* You can attach **third-party virtual appliances** via TGW Attachments (bi-directional)
*   You can attach up to 5000 VPCs to each gateway

    * An ENI will be provisioned in target VPCs

    <figure><img src="../../../.gitbook/assets/hub-and-spoke-design.png" alt=""><figcaption></figcaption></figure>



***

#### **5. AWS Direct Connect**

**AWS Direct Connect** is a **dedicated, high-speed** private network connection between your on-premises infrastructure (data centers, offices) and AWS. It bypasses the public internet, offering a more **consistent** and **lower-latency** connection for transferring large amounts of data.

**How It Works:**

* **Dedicated Fiber Connection**: AWS Direct Connect creates a **dedicated fiber link** between your on-premises network and one of AWS's Direct Connect locations.
* **Direct Connect Gateway**: After establishing the direct connection, you can connect to **any VPC in any region** using the **Direct Connect Gateway**, allowing for inter-region communication.
* **Private Virtual Interface**: You create a private virtual interface to allow traffic to securely pass between your on-premises network and your VPCs over Direct Connect.

**Limitations:**

* **Setup Cost and Complexity**: Requires physical infrastructure setup (fiber, hardware), which can be costly and time-consuming.
* **Geographical Limitations**: You must be located near a Direct Connect location, limiting availability in certain regions.

***

#### **6. AWS Direct Connect Gateway**

**AWS Direct Connect Gateway** is a resource that allows you to connect your **Direct Connect** connection to **multiple VPCs** (across different regions) within your AWS account.

**How It Works:**

* **Connects Multiple VPCs**: The Direct Connect Gateway allows you to connect your **on-premises data center** to **any VPC** in any AWS region (not just the region where the Direct Connect connection is physically located).

**Limitations:**

* **Initial Setup**: Like AWS Direct Connect, the initial setup can be complex and require physical infrastructure.
* **Geographical Constraints**: Limited to regions where Direct Connect locations are available.
