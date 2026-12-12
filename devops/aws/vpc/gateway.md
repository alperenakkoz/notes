# Gateway

#### What is a gateway?

A gateway is a networking service which sits between two different networks. Often acts as firewalls, reverse proxy and load balancers

#### AWS

* IGW : IPv4 and IPv6
* Egress - only IGW (EO-IGW): Outbound private IPv6 (make private by denying inbound). Still needs to add route ::/0.
* Carrier Gateway: Telecom networks
* NAT Gateway: Private traffic for IPv4
* Virtual Private Gateway : The endpoint into your AWS account for a VPN connection
* Customer Gateway : The endpoint into your on-premise account for a VPN connection
* Gateway Load Balancer: Layer 3. Third party products for firewall, IDS etc.
* Direct Connect Gateway : Lower 50-500 MBps, Higher 1,10,100 GBps. You pay for port hours, port size, data transfer outside of AWS charged. Same region no cost.
* AWS backup gateway
* IoT device gateway
* Transit Gateway : hub and spoke model to vpc peering
* Amazon API gateway
* AWS Storage Gateway

<figure><img src="../../../.gitbook/assets/vpn-how-it-works-vgw.png" alt=""><figcaption></figcaption></figure>
