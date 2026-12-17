# Docker Volume Commands

Manage persistent Docker-managed volumes with `docker volume`.

Source: [Docker Docs — `docker volume`](https://docs.docker.com/reference/cli/docker/volume/)

## Command Reference

| Command | Description |
| --- | --- |
| `docker volume create <name>` | Create a named volume (supports custom drivers and mount options). |
| `docker volume ls` | List all volumes (filter with `-f dangling=true` for unused ones). |
| `docker volume inspect <name>` | Show detailed JSON metadata, including host mountpoint and driver options. |
| `docker volume rm <name>` | Remove one or more unused volumes. |
| `docker volume prune` | Remove all unused **anonymous** volumes (add `-a` / `--all` to also remove unused named volumes). |

> **Warning:** Running `docker volume prune -a` permanently deletes **all** unused named volumes that are not currently attached to a container. Double-check with `docker volume ls` first.

## Examples

```bash
# Create a standard named volume
docker volume create foo

# Create a local tmpfs-backed volume
docker volume create --driver local \
  --opt type=tmpfs \
  --opt device=tmpfs \
  --opt o=size=100m,uid=1000 \
  foo

# Inspect, list, prune, and remove
docker volume inspect foo
docker volume ls
docker volume prune     # Unused anonymous volumes only (add -a for named volumes)
docker volume rm foo
```
