# Managing Data in Docker

By default, files written inside a container live in its ephemeral writable layer and are lost when the container is removed. Docker provides three mount types for persisting or sharing data.

## Mount Types Comparison

| Mount Type | Storage Location | Persists After Container Removal | Shareable Across Containers | OS Support | Best For |
| --- | --- | --- | --- | --- | --- |
| **Volume** | Managed by Docker (`/var/lib/docker/volumes/`) | Yes | Yes | Linux & Windows | Production databases, persistent app data, high-I/O workloads |
| **Bind Mount** | Any path on the host filesystem | Yes | Yes | Linux & Windows | Local development source code, host config files |
| **`tmpfs` Mount** | Host memory (RAM) only | No | No | Linux only | Sensitive ephemeral data, temporary caches |

> **Tip:** Prefer `--mount` over `-v` / `--volume` in scripts and documentation—`--mount` uses explicit key-value syntax (`type=...,src=...,dst=...`) and fails fast if a bind mount source path does not exist.

## [Volumes](https://docs.docker.com/engine/storage/volumes/)

Persistent data stores created and managed by Docker. Create them explicitly with `docker volume create` or let Docker create them automatically during container or Compose startup.

- Easier to back up, migrate, and manage via Docker CLI or API.
- Safer to share across multiple containers and works across Linux and Windows.
- Empty volumes are automatically pre-populated with existing files from the container's target directory.
- Preferred for high-performance I/O workloads.

```bash
docker run --mount type=volume,src=<volume-name>,dst=<mount-path> <image>
docker run --volume <volume-name>:<mount-path> <image>
```

## [Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)

Mount a file or directory directly from the host into a container. The host path is managed by the host OS rather than Docker.

```bash
docker run --mount type=bind,src=<host-path>,dst=<container-path> <image>
docker run --volume <host-path>:<container-path> <image>
```

Options reference: [`--mount` options](https://docs.docker.com/engine/storage/bind-mounts/#options-for---mount) | [`--volume` options](https://docs.docker.com/engine/storage/bind-mounts/#options-for---volume)

```yaml
# Bind mount in compose.yaml (short syntax)
services:
  app:
    image: myapp
    volumes:
      - ./src:/app/src
```

## [`tmpfs` Mounts](https://docs.docker.com/engine/storage/tmpfs/)

Temporary storage kept strictly in host memory. When the container stops, the `tmpfs` mount is removed and its data is discarded.

- Cannot be shared between containers and is supported only on **Linux** hosts.
- Custom permissions on `tmpfs` may [reset after container restart](https://github.com/docker/for-linux/issues/138); setting `uid`/`gid` mount options can help work around this.

```bash
docker run --mount type=tmpfs,dst=<mount-path> <image>
docker run --tmpfs <mount-path> <image>
```

Options reference: [`--tmpfs` options](https://docs.docker.com/engine/storage/tmpfs/#options-for---tmpfs) | [`--mount` options](https://docs.docker.com/engine/storage/tmpfs/#options-for---mount)

```yaml
services:
  myapp:
    build: .
    tmpfs:
      - /app/tmp:rw,size=100m
    ports:
      - "80:80"
```
