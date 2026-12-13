---
description: General ones
---

# Docker Commands

```bash
# Start the Docker daemon directly (or use: sudo systemctl start docker)
dockerd
```

## [`docker init`](https://docs.docker.com/reference/cli/docker/init/)

Requires Docker Desktop [4.27](https://docs.docker.com/desktop/release-notes/#4270) or later. Initializes a project with the files needed to run it in a container:

- `.dockerignore`
- `Dockerfile`
- `compose.yaml`
- `README.Docker.md`

## [`docker inspect`](https://docs.docker.com/reference/cli/docker/inspect/)

Returns detailed low-level metadata on Docker objects (containers, images, volumes, networks) as a JSON array.

## [`docker login`](https://docs.docker.com/reference/cli/docker/login/) & `docker logout`

```bash
docker login
docker logout localhost:8080 # Defaults to the daemon's default registry if omitted
```

## [`docker trust`](https://docs.docker.com/reference/cli/docker/trust/)

**Docker Trust** (part of **Docker Content Trust (DCT)**) enables **image signing and verification** to ensure images come from trusted sources and have not been tampered with.

## [`docker scout`](https://docs.docker.com/reference/cli/docker/scout/)

**Docker Scout** analyzes container images to surface security vulnerabilities, supply-chain metadata, and image optimization recommendations.

## [`docker buildx`](https://docs.docker.com/build/concepts/overview/)

`buildx` is the modern BuildKit-based build CLI (see [Difference between `docker build` and `docker buildx build`](https://docs.docker.com/build/builders/#difference-between-docker-build-and-docker-buildx-build)).

```bash
# Export build output to a local directory
docker buildx build -o type=local,dest=. .

# Build and tag an image
docker buildx build -t myimage:v1 .
```
