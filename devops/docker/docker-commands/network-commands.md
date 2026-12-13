# Network Commands

Source: [Docker Docs — `docker network`](https://docs.docker.com/reference/cli/docker/network/)

| Driver | Description |
| --- | --- |
| `bridge` | The default network driver. |
| `host` | Removes network isolation between the container and the Docker host. |
| `none` | Completely isolates a container from the host and other containers. |
| `overlay` | Connects multiple Docker daemons together across nodes. |
| `ipvlan` | Provides full control over IPv4 and IPv6 addressing. |
| `macvlan` | Assigns a MAC address to a container. |

```bash
docker network create -d bridge my-bridge-network
docker network connect my-bridge-network container1
docker network disconnect my-bridge-network container1
docker network inspect my-bridge-network
docker network ls
docker network prune # Remove all unused networks

# Disconnect all containers before removing a network
docker network rm my-bridge-network
```
