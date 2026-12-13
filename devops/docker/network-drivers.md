# Network Drivers

- `bridge`: **The default network driver.** Used when containers need to **communicate with other containers on the same host**. See [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/).
- `host`: **Removes network isolation** between the container and the Docker host, using the host's network stack directly. See [Host network driver](https://docs.docker.com/engine/network/drivers/host/).
- `overlay`: **Connects multiple Docker daemons** so Swarm services and containers can communicate across nodes without manual OS-level routing. See [Overlay network driver](https://docs.docker.com/engine/network/drivers/overlay/).
- `ipvlan`: Gives operators full control over IPv4/IPv6 addressing, Layer 2 VLAN tagging, and Layer 3 routing for underlay network integration. See [IPvlan network driver](https://docs.docker.com/engine/network/drivers/ipvlan/).
- `macvlan`: **Assigns a MAC address to a container**, making it appear as a physical device on the network. Useful for legacy applications that expect direct physical network attachment rather than routing through the Docker host stack. See [Macvlan network driver](https://docs.docker.com/engine/network/drivers/macvlan/).
- `none`: Completely isolates a container from the host and other containers (not available for Swarm services). See [None network driver](https://docs.docker.com/engine/network/drivers/none/).
- **Network plugins**: Install third-party network drivers with Docker. See [Network plugins](https://docs.docker.com/engine/extend/plugins_network/).
