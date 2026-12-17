# Container Commands

Common `docker run` flags and `docker container` lifecycle commands for creating, inspecting, and managing containers.

Source: [Docker Docs — `docker container`](https://docs.docker.com/reference/cli/docker/container/)

## Common [`docker run`](https://docs.docker.com/reference/cli/docker/container/run/) Options

| Flag | Description |
| --- | --- |
| [`--name`](https://docs.docker.com/reference/cli/docker/container/run/#name) | Assign a name to the container. |
| [`-d, --detach`](https://docs.docker.com/reference/cli/docker/container/run/#detach) | Run container in the background and print its container ID. |
| [`-P, --publish-all`](https://docs.docker.com/reference/cli/docker/container/run/#publish-all) | Publish all exposed ports to random host ports. |
| [`-p, --publish`](https://docs.docker.com/reference/cli/docker/container/run/#publish) | Publish specific container port(s) to the host (`hostPort:containerPort`). |
| [`--restart`](https://docs.docker.com/reference/cli/docker/container/run/#restart) | Restart policy on exit (default `no`; options: `on-failure[:max-retries]`, `always`, `unless-stopped`). |
| [`-i, --interactive`](https://docs.docker.com/reference/cli/docker/container/run/#interactive) | Keep `STDIN` open even if not attached. |
| [`-t, --tty`](https://docs.docker.com/reference/cli/docker/container/run/#tty) | Allocate a pseudo-TTY. |
| [`--rm`](https://docs.docker.com/reference/cli/docker/container/run/#rm) | Automatically remove the container and its anonymous volumes on exit. |
| [`-v, --volume`](https://docs.docker.com/reference/cli/docker/container/run/#volume) / `--mount` | Mount a host path, named volume, or `tmpfs` (`--mount` preferred for clarity). |
| [`-e, --env`](https://docs.docker.com/reference/cli/docker/container/run/#env) | Set environment variables. |
| [`-l, --label`](https://docs.docker.com/reference/cli/docker/container/run/#label) | Set metadata labels on a container. |
| [`--log-driver`](https://docs.docker.com/reference/cli/docker/container/run/#log-driver) | Override the logging driver for the container. |
| `-u, --user` | Run as a specific username or UID (`<name\|uid>[:<group\|gid>]`). |
| [`-w, --workdir`](https://docs.docker.com/reference/cli/docker/container/run/#workdir) | Set the working directory inside the container. |
| `--entrypoint` | Override the default `ENTRYPOINT` of the image. |

Related: [Why a container stops after `docker run -d`](https://stackoverflow.com/questions/30209776/docker-container-will-automatically-stop-after-docker-run-d) | [Root password inside a Docker container](https://stackoverflow.com/questions/28721699/root-password-inside-a-docker-container)

## Managing Containers

### Lifecycle & Execution

```bash
# Create without starting, or create and start in detached mode
docker create --name my_container my_image
docker run --name my_container -d nginx:alpine

# Start, stop, restart, pause, kill
docker start my_container
docker stop my_container
docker restart my_container
docker pause my_container    # On Windows, only Hyper-V containers can be paused
docker unpause my_container
docker kill my_container

# Execute a command or open an interactive shell in a running container
docker exec -d my_container touch /tmp/execWorks
docker exec -it my_container sh
```

### Inspection, Logs & Monitoring

```bash
# List containers (`docker ps` and `docker container ls` are equivalent)
docker container ls -a
docker ps --filter "name=nostalgic_stallman"

# Metadata, logs, ports, processes, and live resource stats
docker container inspect my_container
docker logs -f --until=2s my_container
docker port my_container
docker top my_container
docker stats
```

### Files, Images & Cleanup

```bash
# Copy files/folders between a container and the local filesystem
docker cp ./some_file my_container:/work

# Save a container's changes as a new image, or export its filesystem as a tar archive
docker commit my_container my_image:v1
docker export my_container > latest.tar

# Rename or remove containers
docker rename my_container my_new_container
docker rm --volumes redis   # Also remove anonymous volumes
docker container prune      # Remove all stopped containers
```
