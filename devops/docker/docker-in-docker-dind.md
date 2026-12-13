# Docker in Docker (DinD)

Source: [Docker-in-Docker: Containerized CI Workflows | Docker](https://www.docker.com/resources/docker-in-docker-containerized-ci-workflows-dockercon-2023/)

**Docker-in-Docker (DinD)** runs a Docker daemon inside a Docker container, making it easy to create isolated environments for each service under test in CI/CD pipelines.

```bash
# True DinD: runs an isolated Docker daemon inside a privileged container
docker run --privileged --name dind -d docker:dind

# Docker-out-of-Docker (DooD): shares the host Docker daemon via its socket
docker run -ti --rm -v /var/run/docker.sock:/var/run/docker.sock docker
```

By default, Docker creates a UNIX domain socket at `/var/run/docker.sock`, which requires `root` privileges or `docker` group membership. To access the Docker daemon remotely, you can enable a TCP socket.

> **Info:** Exposing the TCP socket without TLS grants **unencrypted and unauthenticated** root-level access to the Docker daemon. By convention, use **port `2375` for unencrypted** (local/dev only) and **port `2376` for TLS-encrypted** communication.

## Accessing Remote Docker

```bash
export DOCKER_HOST=tcp://IPV4_ADDRESS:2375
docker ps

# Same as above
docker -H tcp://IPV4_ADDRESS:2375 ps

# Docker Engine API
curl IPV4_ADDRESS:2375/info                 # docker info
curl IPV4_ADDRESS:2375/images/json          # docker images
curl IPV4_ADDRESS:2375/containers/json      # docker ps
curl IPV4_ADDRESS:2375/containers/json?all=1 # docker ps -a
```
