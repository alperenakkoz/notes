# Container Commands

## Common [`docker run`](https://docs.docker.com/reference/cli/docker/container/run/) Options

- [`--name`](https://docs.docker.com/reference/cli/docker/container/run/#name): Assign a name to the container.
- [`-d, --detach`](https://docs.docker.com/reference/cli/docker/container/run/#detach): Run container in the background and print its container ID.
- [`-P, --publish-all`](https://docs.docker.com/reference/cli/docker/container/run/#publish-all): Publish all exposed ports to random host ports.
- [`-p, --publish`](https://docs.docker.com/reference/cli/docker/container/run/#publish): Publish specific container port(s) to the host (`hostPort:containerPort`).
- [`--restart`](https://docs.docker.com/reference/cli/docker/container/run/#restart): Restart policy when a container exits (default `no`; options: `on-failure[:max-retries]`, `always`, `unless-stopped`).
- [`-i, --interactive`](https://docs.docker.com/reference/cli/docker/container/run/#interactive): Keep `STDIN` open even if not attached.
- [`-t, --tty`](https://docs.docker.com/reference/cli/docker/container/run/#tty): Allocate a pseudo-TTY.
- [`--rm`](https://docs.docker.com/reference/cli/docker/container/run/#rm): Automatically remove the container and its anonymous volumes when it exits.
- [`-v, --volume`](https://docs.docker.com/reference/cli/docker/container/run/#volume): Bind mount a host path or mount a named volume.
- [`-e, --env`](https://docs.docker.com/reference/cli/docker/container/run/#env): Set environment variables.
- [`-l, --label`](https://docs.docker.com/reference/cli/docker/container/run/#label): Set metadata labels on a container.
- [`--log-driver`](https://docs.docker.com/reference/cli/docker/container/run/#log-driver): Logging driver for the container.
- `-u, --user`: Username or UID (`<name|uid>[:<group|gid>]`).
- [`-w, --workdir`](https://docs.docker.com/reference/cli/docker/container/run/#workdir): Working directory inside the container.
- `--entrypoint`: Override the default `ENTRYPOINT` of the image.

Related: [Why a container stops after `docker run -d`](https://stackoverflow.com/questions/30209776/docker-container-will-automatically-stop-after-docker-run-d) | [Root password inside a Docker container](https://stackoverflow.com/questions/28721699/root-password-inside-a-docker-container)

## Managing Containers

Source: [Docker Docs — `docker container`](https://docs.docker.com/reference/cli/docker/container/)

```bash
# Create a new image from a container's changes
docker commit my_container my_image:v1

# Copy files/folders between a container and the local filesystem
docker cp ./some_file CONTAINER:/work

# Create a container without starting it (docker run creates and starts)
docker create --name my_container my_image
docker run --name my_container -d nginx:alpine # Detached (background) mode

# Lifecycle controls
docker start my_container
docker stop my_container
docker restart my_container
docker pause my_container   # On Windows, only Hyper-V containers can be paused
docker unpause my_container

# Execute a command in a running container
docker exec -d mycontainer touch /tmp/execWorks
docker exec -it mycontainer sh # Interactive shell

# Export a container's filesystem as a tar archive
docker export red_panda > latest.tar

# Display detailed metadata on a container
docker container inspect my_container

# Force-kill a running container
docker kill my_container

# Fetch container logs
docker logs -f --until=2s my_container

# List containers (`ps` and `container ls` are equivalent)
docker container ls -a
docker ps --filter "name=nostalgic_stallman"

# List port mappings for a container
docker port my_container

# Remove all stopped containers
docker container prune

# Rename a container
docker rename my_container my_new_container

# Remove a container along with its anonymous volumes
docker rm --volumes redis

# Live stream of container resource usage statistics
docker stats

# Display running processes inside a container
docker top my_container
```
