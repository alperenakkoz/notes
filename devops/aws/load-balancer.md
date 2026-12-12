# Load Balancer

#### **What is Load Balancer?**

Physical hardware or software that accept incoming traffic and then distributes the traffic to multiple targets. They can balance the load via different rules. These rules vary based on the types of load balancers.

> ELB is a suite of load balancers used to balance/distribute traffic to multiple EC2, EKS, ECS and Fargate instances.

#### **Listeners**

**I**ncoming traffic is evaluated against listeners. Listeners evaluate any traffic that matches the Listener's port. Commonly listen on port 443 (HTTPS) or port 80 (HTTP)

For Classical LB, EC2 instances are directly registered to LB.

#### Rules (Only available for ALB)

Listeners will then invoke rules to decide what to do with the traffic. Generally, the next step is to forward traffic to a **Target Group.** More advanced rules around HTTP request information is only for ALB since it operates on the OS 7 layer.

#### Target Groups (Not available for CLB)

Are a logical grouping of possible targets such as specific EC2 instances, IP addresses.

#### Cross-Zone Load Balancing

The nodes for your load balancer distribute requests from clients to registered targets. When cross-zone load balancing is enabled, each load balancer node distributes traffic across the registered targets in all enabled Availability Zones. When cross-zone load balancing is disabled, each load balancer node distributes traffic only across the registered targets in its Availability Zone.

With Application Load Balancers, cross-zone load balancing is always enabled at the load balancer level. At the target group level, cross-zone load balancing can be disabled.&#x20;

With Network Load Balancers and Gateway Load Balancers, cross-zone load balancing is disabled by default.&#x20;

When you create a Classic Load Balancer, the default for cross-zone load balancing depends on how you create the load balancer. With the API or CLI, cross-zone load balancing is disabled by default. With the AWS Management Console, the option to enable cross-zone load balancing is selected by default.

<figure><img src="../../.gitbook/assets/cross_zone_load_balancing_enabled.png" alt=""><figcaption><p>Enabled</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/cross_zone_load_balancing_disabled.png" alt=""><figcaption></figcaption></figure>

#### **1. Application Load Balancer (ALB)**

**Layer: Application Layer (Layer 7)**

It is ideal for web applications, HTTP/HTTPS traffic, and more complex routing needs, such as path-based or host-based routing.&#x20;

* It has a feature called **Request Routing**, which allows you to add routing rules to your listeners based on the HTTP protocol.
* Supports WebSockets and HTTP/2 for real-time, bidirectional communication applications.
* It can handle authorization and authentication of HTTP requests.
* Can only be accessed with its hostname. If you need a static IP, forward to NLB or ALB.
* Can leverage Web Application Firewall (WAF) can be placed in front of ALB for OWASP protection.
* **AWS Certificate Manager (ACM)** can be attached to listeners to server custom domains over SSL/TLS for HTTPS
* [Global Accelerator](https://aws.amazon.com/global-accelerator/) can be placed in front of ALB to improve global availability.
* **Amazon CloudFront** can be placed in front of ALB to improve global caching of common HTTP requests.
* Amazon Cognito can be used to authenticate users via incoming HTTP requests.
* **Routing Algorithms**: ALB uses a **round-robin** routing algorithm by default, distributing traffic evenly across healthy targets in a target group. However, it also supports more advanced routing based on content, such as URL path or host-based routing.
* **Cross-Zone Load Balancing**: ALB supports **cross-zone load balancing** by default.
* **Sticky Sessions**: ALB supports **sticky sessions** (also known as session affinity). This feature ensures that a client always connects to the same instance during its session, which is essential for applications requiring session persistence (e.g., shopping carts or user logins). Sticky sessions are implemented via **cookies** (application cookies or load balancer-generated cookies).

***

#### **2. Network Load Balancer (NLB)**

**Layer: Transport Layer (Layer 4)**

Operates at the **Transport Layer (Layer 4)**, which makes it highly suitable for low-latency, high-throughput applications that require extremely fast handling of **TCP or UDP** traffic. NLB is ideal for applications that require static IP addresses or need to **handle millions of requests per second with low latency.**

* [Global Accelerator](https://aws.amazon.com/global-accelerator/) can be placed in front of ALB to improve global availability.
* Preserves the client source IP
* When a static IP is needed for a load balancer you can use NLB.
* **Cross-Zone Load Balancing**: NLB supports **cross-zone load balancing**, meaning traffic is distributed evenly across instances in all Availability Zones, even if some AZs have fewer instances.
* **Health Checks**: NLB supports health checks at the **TCP level** to ensure that only healthy instances receive traffic. These health checks are lightweight, reducing the overhead compared to ALB health checks.
* **Sticky Sessions**: While NLB does not support sticky sessions at the Application Layer, it can implement session persistence at the **TCP level** using **source IP affinity**. This means that requests from the same source IP address will be directed to the same backend instance.

***

#### **3. Classic Load Balancer (CLB)**

**Layer: Layer 4 (TCP) & Layer 7 (HTTP/HTTPS)**

**Classic Load Balancer (CLB)** is the oldest type of load balancer and operates at both **Layer 4 (TCP)** and **Layer 7 (HTTP/HTTPS)**. While CLB is still supported, AWS recommends using ALB or NLB for most use cases due to their additional features and flexibility.

* Doesn't use target groups, directly attach targets.
* Can balance HTTP, HTTPS or TCP traffic (not at the same time)
* It can also use strict Layer 4 balancing for purely TCP applications.
* **Sticky Sessions**: CLB supports **sticky sessions** via **cookies**. This allows client requests to be consistently routed to the same backend instance, which is critical for maintaining session state.

***

#### **4. Gateway Load Balancer (GLB)**

**Layer: Network Layer (Layer 3) + Additional Features**

The **Gateway Load Balancer (GLB)** is designed for deploying, scaling, and managing third-party **virtual appliances** like **firewalls**, **intrusion detection systems (IDS)**, and **deep packet inspection** devices. It allows you to integrate these appliances seamlessly with your EC2 instances.

***
