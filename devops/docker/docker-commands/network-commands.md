# Network Commands

Create, inspect, connect, and clean up Docker networks using `docker network`.

Source: [Docker Docs — `docker network`](https://docs.docker.com/reference/cli/docker/network/)

## Network Drivers Summary

| Driver | Description |
| --- | --- |
| `bridge` | **Default.** Private software bridge for containers on the same host. |
| `host` | Removes network isolation between the container and the Docker host. |
| `none` | Completely isolates a container from the host and other containers. |
| `overlay` | Connects multiple Docker daemons together across nodes (Swarm). |
| `ipvlan` | Provides full control over IPv4/IPv6 addressing and VLAN tagging. |
| `macvlan` | Assigns a MAC address to a container so it appears as a physical LAN device. |

## Common Commands

```bash
# Create a user-defined bridge network (supports automatic container DNS resolution)
docker network create -d bridge my-bridge-network

# Create a bridge network with a custom subnet
docker network create -d bridge --subnet 172.28.0.0/16 my-custom-net

# Connect or disconnect a running container
docker network connect my-bridge-network container1
docker network disconnect my-bridge-network container1

# Inspect and list networks
docker network inspect my-bridge-network
docker network ls

# Cleanup (disconnect all containers before removing a specific network)
docker network prune                   # Remove all unused networks
docker network rm my-bridge-network
```
