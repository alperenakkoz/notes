# Dockerfile

| Instruction | Description |
| --- | --- |
| [`ADD`](https://docs.docker.com/reference/dockerfile/#add) | Add local or remote files and directories; automatically extracts local tar archives. |
| [`ARG`](https://docs.docker.com/reference/dockerfile/#arg) | Define build-time variables. |
| [`CMD`](https://docs.docker.com/reference/dockerfile/#cmd) | Specify default command or arguments. If multiple `CMD` instructions exist, only the last one takes effect. |
| [`COPY`](https://docs.docker.com/reference/dockerfile/#copy) | Copy local files and directories into the image. |
| [`ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint) | Specify the main executable. Unlike `CMD`, additional arguments passed to `docker run` are appended rather than replacing it. |
| [`ENV`](https://docs.docker.com/reference/dockerfile/#env) | Set environment variables. |
| [`EXPOSE`](https://docs.docker.com/reference/dockerfile/#expose) | Document which ports the container listens on at runtime (does not publish ports on its own). |
| [`FROM`](https://docs.docker.com/reference/dockerfile/#from) | Initialize a new build stage from a base image. |
| [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck) | Periodically check a container's health at runtime. |
| [`LABEL`](https://docs.docker.com/reference/dockerfile/#label) | Add key-value metadata to an image. |
| [`MAINTAINER`](https://docs.docker.com/reference/dockerfile/#maintainer-deprecated) | *(Deprecated)* Specify the author of an image; use `LABEL` instead. |
| [`ONBUILD`](https://docs.docker.com/reference/dockerfile/#onbuild) | Add a trigger instruction executed when the image is used as the base for another build. |
| [`RUN`](https://docs.docker.com/reference/dockerfile/#run) | Execute build commands in a new layer. |
| [`SHELL`](https://docs.docker.com/reference/dockerfile/#shell) | Override the default shell used for the shell form of commands. |
| [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal) | Specify the system call signal sent to stop the container. |
| [`USER`](https://docs.docker.com/reference/dockerfile/#user) | Set the default user (and optional group) for subsequent instructions and container startup. |
| [`VOLUME`](https://docs.docker.com/reference/dockerfile/#volume) | Create a mount point for externally mounted or anonymous volumes. |
| [`WORKDIR`](https://docs.docker.com/reference/dockerfile/#workdir) | Set the working directory for subsequent instructions. |

## Exec Form vs. Shell Form

```docker
CMD ["executable", "param1", "param2"]   # exec form (preferred)
CMD command param1 param2                # shell form
```

## Example Dockerfile

```docker
# Set the base image
FROM ubuntu:20.04

# Set build-time variable
ARG APP_VERSION=1.0

# Set environment variables
ENV APP_HOME=/app
ENV APP_VERSION=$APP_VERSION

# Set the default shell
SHELL ["/bin/bash", "-c"]

# Set a working directory
WORKDIR $APP_HOME

# Copy local files to the container
COPY . .

# Add metadata
LABEL maintainer="youremail@example.com" \
      version=$APP_VERSION \
      description="This is a sample Dockerfile."

# Expose port 80 (documentation only)
EXPOSE 80

# Run build commands
RUN apt-get update && apt-get install -y curl

# Health check
HEALTHCHECK CMD curl --fail http://localhost:80/ || exit 1

# Specify mount point for volumes
VOLUME ["/data"]

# Define the user and group
USER nobody:nogroup

# Add a stop signal for graceful shutdown
STOPSIGNAL SIGTERM

# Define the command that executes when the container starts
ENTRYPOINT ["/bin/bash", "-c"]

# Provide default arguments to ENTRYPOINT
CMD ["echo 'Hello, World!'"]

# Triggered when this image is used as a base image in another build
ONBUILD RUN echo "This is a triggered instruction for build time."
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
