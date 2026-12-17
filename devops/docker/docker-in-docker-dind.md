# Docker in Docker (DinD)

**Docker-in-Docker (DinD)** runs a Docker daemon inside a container, enabling isolated container builds and test environments in CI/CD pipelines.

Source: [Docker-in-Docker: Containerized CI Workflows | Docker](https://www.docker.com/resources/docker-in-docker-containerized-ci-workflows-dockercon-2023/)

## DinD vs. DooD

| Approach | How It Works | Pros | Cons |
| --- | --- | --- | --- |
| **DinD** (Docker-in-Docker) | Runs an isolated `dockerd` inside a `--privileged` container (`docker:dind`). | Full isolation from host daemon; clean state per pipeline run. | Requires `--privileged` (unless using `docker:dind-rootless`); separate image cache. |
| **DooD** (Docker-out-of-Docker) | Mounts the host's `/var/run/docker.sock` into a container. | Reuses host image/build cache; no nested daemon overhead. | Container has root-equivalent control over the host; sibling containers share the host namespace. |

```bash
# True DinD: runs an isolated Docker daemon inside a privileged container
docker run --privileged --name dind -d docker:dind

# Docker-out-of-Docker (DooD): shares the host Docker daemon via its socket
docker run -it --rm -v /var/run/docker.sock:/var/run/docker.sock docker
```

## Daemon Socket & Security

By default, Docker listens on a local UNIX domain socket at `/var/run/docker.sock`, which requires `root` privileges or `docker` group membership.

> **Warning:** Exposing the Docker TCP socket without TLS grants **unencrypted and unauthenticated root-level access** to the host. By convention, port `2375` is unencrypted (local/dev only) and port `2376` is TLS-encrypted. For remote hosts, prefer **SSH (`ssh://user@host`)** via `docker context` instead of exposing a TCP port.

## Accessing Remote Docker

```bash
# Recommended: connect over SSH
export DOCKER_HOST=ssh://user@remote-host
docker ps

# Or using a TLS-secured TCP endpoint (port 2376) / local dev TCP (port 2375)
export DOCKER_HOST=tcp://IPV4_ADDRESS:2375
docker ps

# Equivalent one-off flag
docker -H tcp://IPV4_ADDRESS:2375 ps
```

### Querying the Docker Engine API Directly

```bash
curl http://IPV4_ADDRESS:2375/info                  # docker info
curl http://IPV4_ADDRESS:2375/images/json           # docker image ls
curl http://IPV4_ADDRESS:2375/containers/json       # docker ps
curl http://IPV4_ADDRESS:2375/containers/json?all=1 # docker ps -a
```
