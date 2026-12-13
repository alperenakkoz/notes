# Docker Volume Commands

Source: [Docker Docs — `docker volume`](https://docs.docker.com/reference/cli/docker/volume/)

```bash
# Create a named volume
docker volume create foo

# Create a local tmpfs-backed volume
docker volume create --driver local \
    --opt type=tmpfs \
    --opt device=tmpfs \
    --opt o=size=100m,uid=1000 \
    foo

docker volume inspect foo
docker volume ls
docker volume prune # Remove all unused anonymous volumes (add -a for named volumes)
docker volume rm foo
```

