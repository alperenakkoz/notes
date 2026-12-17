# Dockerfile

A `Dockerfile` is a text document containing instructions that BuildKit executes to assemble a container image.

## Instruction Reference

| Instruction | Description |
| --- | --- |
| [`ADD`](https://docs.docker.com/reference/dockerfile/#add) | Copy local files, remote URLs, or Git repos; automatically extracts local tar archives. |
| [`ARG`](https://docs.docker.com/reference/dockerfile/#arg) | Define build-time variables (not persisted in the final image runtime environment). |
| [`CMD`](https://docs.docker.com/reference/dockerfile/#cmd) | Specify default command or arguments. Only the last `CMD` in a stage takes effect. |
| [`COPY`](https://docs.docker.com/reference/dockerfile/#copy) | Copy local files/directories (or files from another build stage with `--from`) into the image. |
| [`ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) | Specify the main executable. Arguments passed to `docker run` are appended rather than replacing it. |
| [`ENV`](https://docs.docker.com/reference/dockerfile/#env) | Set environment variables available at build time and runtime. |
| [`EXPOSE`](https://docs.docker.com/reference/dockerfile/#expose) | Document which ports the container listens on at runtime (does not publish ports). |
| [`FROM`](https://docs.docker.com/reference/dockerfile/#from) | Initialize a new build stage from a base image. |
| [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) | Periodically check a container's health at runtime. |
| [`LABEL`](https://docs.docker.com/reference/dockerfile/#label) | Add key-value metadata to an image. |
| [`MAINTAINER`](https://docs.docker.com/reference/dockerfile/#maintainer-deprecated) | *(Deprecated)* Specify the image author; use `LABEL org.opencontainers.image.authors="..."` instead. |
| [`ONBUILD`](https://docs.docker.com/reference/dockerfile/#onbuild) | Add a trigger instruction executed when this image is used as a base for another build. |
| [`RUN`](https://docs.docker.com/reference/dockerfile/#run) | Execute build commands in a new layer. |
| [`SHELL`](https://docs.docker.com/reference/dockerfile/#shell) | Override the default shell used for the shell form of commands. |
| [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal) | Specify the system call signal sent to stop the container. |
| [`USER`](https://docs.docker.com/reference/dockerfile/#user) | Set the default user (and optional group) for subsequent instructions and container startup. |
| [`VOLUME`](https://docs.docker.com/reference/dockerfile/#volume) | Create a mount point for externally mounted or anonymous volumes. |
| [`WORKDIR`](https://docs.docker.com/reference/dockerfile/#workdir) | Set the working directory for subsequent instructions. |

## Exec Form vs. Shell Form

```dockerfile
CMD ["executable", "param1", "param2"]   # exec form (preferred — receives OS signals directly)
CMD command param1 param2                # shell form (wrapped in /bin/sh -c)
```

## Example Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# Set the base image
FROM ubuntu:24.04

# Set build-time variable
ARG APP_VERSION=1.0

# Set environment variables
ENV APP_HOME=/app \
    APP_VERSION=$APP_VERSION

# Set the default shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Set a working directory
WORKDIR $APP_HOME

# Install dependencies and clean up apt cache in the same layer
RUN apt-get update && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

# Copy local files to the container
COPY . .

# Add OCI metadata
LABEL org.opencontainers.image.authors="youremail@example.com" \
      org.opencontainers.image.version="$APP_VERSION" \
      org.opencontainers.image.description="This is a sample Dockerfile."

# Document listening port (does not publish it)
EXPOSE 80

# Health check
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD curl --fail http://localhost:80/ || exit 1

# Specify mount point for volumes
VOLUME ["/data"]

# Run as a non-root user
USER nobody:nogroup

# Graceful shutdown signal
STOPSIGNAL SIGTERM

# Main executable and default arguments
ENTRYPOINT ["/bin/bash", "-c"]
CMD ["echo 'Hello, World!'"]
```

## Modern BuildKit Features

Include `# syntax=docker/dockerfile:1` at the top of your `Dockerfile` to enable the latest stable BuildKit syntax:

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.13-slim
WORKDIR /app

# 1. Cache mount: persist package manager caches across builds without bloating the image
COPY requirements.txt .
RUN --mount=type=cache,target=/root/.cache/pip \
    pip install -r requirements.txt

# 2. Secret mount: pass credentials safely at build time (never stored in image layers)
# Build with: docker buildx build --secret id=pip_conf,src=$HOME/.pip/pip.conf .
RUN --mount=type=secret,id=pip_conf,target=/etc/pip.conf \
    pip install private-package

# 3. Heredocs: clean multi-line scripts without backslash chains
RUN <<EOF
set -e
echo "Running setup steps..."
mkdir -p /app/data
EOF

# 4. Independent layer linking: avoid invalidating cache when base layers change
COPY --link . .
```

## `ENTRYPOINT` vs. `CMD`

| Feature | `ENTRYPOINT` | `CMD` |
| --- | --- | --- |
| Purpose | Specifies the main executable that always runs | Default command or arguments that can be overridden |
| Overridable | Requires `docker run --entrypoint` | Fully overridden by arguments passed to `docker run` |
| Use Case | Container always executes a specific command | Default behavior that can be changed at runtime |
| Syntax | `ENTRYPOINT ["executable", "arg1"]` (or shell form) | `CMD ["executable", "arg1"]` (or shell form) |
| Combining | Pairs with `CMD` to provide default arguments | Supplies default arguments to `ENTRYPOINT` |
| Example | `ENTRYPOINT ["python"]` | `CMD ["app.py"]` |

Source: [Spacelift — Docker ENTRYPOINT vs CMD](https://spacelift.io/blog/docker-entrypoint-vs-cmd)
