# System Commands

## Disk Usage (`docker system df`)

```bash
docker system df
# TYPE                TOTAL               ACTIVE              SIZE                RECLAIMABLE
# Images              5                   2                   16.43 MB            11.63 MB (70%)
# Containers          2                   0                   212 B               212 B (100%)
# Local Volumes       2                   1                   36 B                0 B (0%)
```

## Real-Time Events

Stream real-time events from the Docker daemon:

```bash
docker system events
```

Source: [Docker Docs — `docker system events`](https://docs.docker.com/reference/cli/docker/system/events/)

## System Info & Cleanup

```bash
# Display system-wide information about the Docker installation
docker info

# Remove stopped containers, unused networks, dangling images, and build cache
docker system prune

# Also remove all unused images (not just dangling) and anonymous volumes
docker system prune -a --volumes
```
