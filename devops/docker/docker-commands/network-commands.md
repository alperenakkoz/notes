# Network commands

| Driver    | Description                                                              |
| --------- | ------------------------------------------------------------------------ |
| `bridge`  | The default network driver.                                              |
| `host`    | Remove network isolation between the container and the Docker host.      |
| `none`    | Completely isolate a container from the host and other containers.       |
| `overlay` | Overlay networks connect multiple Docker daemons together.               |
| `ipvlan`  | IPvlan networks provide full control over both IPv4 and IPv6 addressing. |
| `macvlan` | Assign a MAC address to a container.                                     |

```bash
docker network create -d bridge my-bridge-network
docker network connect my-bridge-network container1
docker network disconnect my-bridge-network container1
docker network inspect my-bridge-network
docker network ls
docker network prune #Remove all unused networks
#To remove a network, you must first disconnect any containers connected to it.
docker network rm my-bridge-network

```
