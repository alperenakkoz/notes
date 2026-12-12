# System commands

```bash
docker system df
TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
Images              5                   2                   16.43 MB            11.63 MB (70%)
Containers          2                   0                   212 B               212 B (100%)
Local Volumes       2                   1                   36 B                0 B (0%)
```

[https://docs.docker.com/reference/cli/docker/system/events/](https://docs.docker.com/reference/cli/docker/system/events/)

```bash
#This command displays system wide information regarding the Docker installation
docker info
```

```bash
#Remove all unused containers, networks, images 
#(both dangling and unused), and optionally, volumes.
docker system prune

#Remove all unused images not just dangling ones. Prune anonymous volumes
docker system prune -a --volumes 
```
