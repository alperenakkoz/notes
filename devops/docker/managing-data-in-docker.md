# Managing Data in Docker

## [Bind Mounts](https://docs.docker.com/engine/storage/bind-mounts/)

Mount a file or directory directly from the host into a container. Unlike volumes, the host path is managed by the host filesystem rather than Docker's storage directory.

```bash
docker run --mount type=bind,src=<host-path>,dst=<container-path> <image>
docker run --volume <host-path>:<container-path> <image>
```

Options reference: [`--mount` options](https://docs.docker.com/engine/storage/bind-mounts/#options-for---mount) | [`--volume` options](https://docs.docker.com/engine/storage/bind-mounts/#options-for---volume)

```yaml
# Bind mount in Docker Compose (short syntax)
services:
  app:
    image: myapp
    volumes:
      - /path/on/host:/path/in/container
```

## [`tmpfs` Mounts](https://docs.docker.com/engine/storage/tmpfs/)

Temporary storage persisted only in host memory. When the container stops, the `tmpfs` mount is removed and its data is lost.

- Cannot be shared between containers.
- Supported only on **Linux** hosts.
- Custom permissions on `tmpfs` may [reset after container restart](https://github.com/docker/for-linux/issues/138); [setting `uid`/`gid`](https://github.com/docker/compose/issues/3425#issuecomment-423091370) can work around this in some cases.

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
      - /app/tmp:rw,size=100m # tmpfs mount for temporary storage
    ports:
      - "80:80"
```

## [Volumes](https://docs.docker.com/engine/storage/volumes/)

Persistent data stores created and managed by Docker. Create them explicitly with `docker volume create` or let Docker create them automatically during container or service creation.

- Easier to back up or migrate than bind mounts.
- Managed via Docker CLI commands or the Docker API.
- Supported on both Linux and Windows containers.
- Safer to share across multiple containers.
- New volumes can be pre-populated with existing content from the container image.
- Preferred for high-performance I/O workloads.

```bash
docker run --mount type=volume,src=<volume-name>,dst=<mount-path> <image>
docker run --volume <volume-name>:<mount-path> <image>
```
