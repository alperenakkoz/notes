---
description: General ones
---

# Docker Commands

```bash
docker -d #start docker
```

[https://docs.docker.com/reference/cli/docker/init/](https://docs.docker.com/reference/cli/docker/init/)

Requires:Docker Desktop [4.27](https://docs.docker.com/desktop/release-notes/#4270) and later

Initialize a project with the files necessary to run the project in a container.

* .dockerignore
* Dockerfile
* compose.yaml
* README.Docker.md

[https://docs.docker.com/reference/cli/docker/inspect/](https://docs.docker.com/reference/cli/docker/inspect/)

Docker inspect provides detailed information on constructs controlled by Docker. By default, `docker inspect` will render results in a JSON array.

[https://docs.docker.com/reference/cli/docker/login/](https://docs.docker.com/reference/cli/docker/login/)

```bash
docker logout localhost:8080 
#If no server is specified, the default is defined by the daemon
```

[https://docs.docker.com/reference/cli/docker/trust/](https://docs.docker.com/reference/cli/docker/trust/)

**Docker Trust** is a feature that enables **image signing and verification** to ensure that images used in Docker environments are **authentic** and **secure**. This feature is a part of **Docker Content Trust (DCT)**, which allows users to verify the integrity and authenticity of images by ensuring they come from trusted sources.

[https://docs.docker.com/reference/cli/docker/scout/](https://docs.docker.com/reference/cli/docker/scout/)

**Docker Scout** is a tool introduced by Docker that provides **insights and visibility into container images** to help developers and teams identify security vulnerabilities, optimize images, and analyze their contents. It’s designed to be part of the modern Docker toolkit, focusing on improving the quality and security of Docker images and containers throughout their lifecycle.

[https://docs.docker.com/build/concepts/overview/](https://docs.docker.com/build/concepts/overview/)

buildx is the new version\
[https://docs.docker.com/build/builders/#difference-between-docker-build-and-docker-buildx-build](https://docs.docker.com/build/builders/#difference-between-docker-build-and-docker-buildx-build)

```bash
#output to specific place
docker buildx build -o type=local,dest=. .
#tagging the image
docker buildx build -t myimage:v1 .
#this much probably enough for you
```
