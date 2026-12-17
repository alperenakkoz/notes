# Network Drivers

Docker's networking subsystem is pluggable via **network drivers**, allowing you to choose the right level of isolation, routing, and multi-host connectivity for each workload.

Source: [Docker Docs — Network drivers](https://docs.docker.com/engine/network/drivers/)

## Built-In Drivers

| Driver | Scope / Behavior | Best For | Documentation |
| --- | --- | --- | --- |
| `bridge` | **Default driver.** Creates a private software bridge on a single Docker host. | Standalone containers communicating on the same host. | [Bridge driver](https://docs.docker.com/engine/network/drivers/bridge/) |
| `host` | Removes network isolation; container shares the host's network stack directly. | High-throughput services where port mapping overhead is undesirable (Linux). | [Host driver](https://docs.docker.com/engine/network/drivers/host/) |
| `overlay` | Connects multiple Docker daemons across nodes via VXLAN encapsulation. | Docker Swarm services and multi-host container communication. | [Overlay driver](https://docs.docker.com/engine/network/drivers/overlay/) |
| `ipvlan` | Full control over IPv4/IPv6 addressing, L2 VLAN tagging, and L3 routing without separate MAC addresses. | Integrating containers into existing underlay/enterprise networks. | [IPvlan driver](https://docs.docker.com/engine/network/drivers/ipvlan/) |
| `macvlan` | Assigns a unique MAC address to each container so it appears as a physical device on the LAN. | Legacy apps expecting direct physical network attachment. | [Macvlan driver](https://docs.docker.com/engine/network/drivers/macvlan/) |
| `none` | Disables all networking (loopback interface only); not available for Swarm services. | Batch jobs or security-sensitive workloads requiring complete network isolation. | [None driver](https://docs.docker.com/engine/network/drivers/none/) |

> **Tip:** Always prefer **user-defined bridge networks** (`docker network create my-net`) over the default `bridge` network—user-defined bridges provide automatic DNS resolution by container name and better isolation.

## Network Plugins

You can also install third-party network drivers to integrate Docker with external SDN or cloud networking fabrics. See [Docker Docs — Network plugins](https://docs.docker.com/engine/extend/plugins_network/).
