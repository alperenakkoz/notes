# System Commands

Inspect system-wide Docker configuration, disk usage, real-time daemon events, and reclaim unused disk space with `docker system`.

Source: [Docker Docs — `docker system`](https://docs.docker.com/reference/cli/docker/system/)

## Command Reference

| Command | Description |
| --- | --- |
| `docker system info` (`docker info`) | Display system-wide Docker configuration, storage backend, and counts. |
| `docker system df` | Show disk usage for images, containers, local volumes, and build cache (add `-v` for verbose). |
| `docker system events` | Stream real-time lifecycle events from the Docker daemon. |
| `docker system prune` | Remove stopped containers, unused networks, dangling images, and dangling build cache. |

## Disk Usage (`docker system df`)

```bash
docker system df
# TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
# Images          5         2         16.43MB   11.63MB (70%)
# Containers      2         0         212B      212B (100%)
# Local Volumes   2         1         36B       0B (0%)
# Build Cache     12        0         245MB     245MB (100%)
```

## Real-Time Events

```bash
# Stream real-time events from the Docker daemon
docker system events
```

## System Info & Cleanup

```bash
# Display system-wide information about the Docker installation
docker system info

# Remove stopped containers, unused networks, dangling images, and dangling build cache
docker system prune

# Also remove all unused images (not just dangling) and anonymous volumes
docker system prune -a --volumes
```

> **Warning:** `docker system prune -a --volumes` deletes all unused images, build cache, and anonymous volumes (it does **not** remove unused named volumes unless `--filter` or `docker volume prune -a` is used).
