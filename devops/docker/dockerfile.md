# Dockerfile

| Instruction                                                                         | Description                                                                                                                                                                                                                                            |
| ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [`ADD`](https://docs.docker.com/reference/dockerfile/#add)                          | Add local or remote files and directories. Works with archives.                                                                                                                                                                                        |
| [`ARG`](https://docs.docker.com/reference/dockerfile/#arg)                          | Use build-time variables.                                                                                                                                                                                                                              |
| [`CMD`](https://docs.docker.com/reference/dockerfile/#cmd)                          | <p>Specify default commands. </p><ul><li>In the case of multiple <strong>CMD</strong> commands, only the last one gets executed.</li></ul>                                                                                                             |
| [`COPY`](https://docs.docker.com/reference/dockerfile/#copy)                        | Copy files and directories.                                                                                                                                                                                                                            |
| [`ENTRYPOINT`](https://docs.docker.com/reference/dockerfile/#entrypoint)            | <p>Specify default executable. </p><ul><li>An <strong>ENTRYPOINT</strong> command, unlike <strong>CMD</strong>, does not ignore additional parameters that you specify in your Docker run command.</li></ul>                                           |
| [`ENV`](https://docs.docker.com/reference/dockerfile/#env)                          | Set environment variables.                                                                                                                                                                                                                             |
| [`EXPOSE`](https://docs.docker.com/reference/dockerfile/#expose)                    | <p>Describe which ports your application is listening on. </p><ul><li>It functions as a type of documentation between the person who builds the image and the person who runs the container, about which ports are intended to be published.</li></ul> |
| [`FROM`](https://docs.docker.com/reference/dockerfile/#from)                        | Create a new build stage from a base image.                                                                                                                                                                                                            |
| [`HEALTHCHECK`](https://docs.docker.com/reference/dockerfile/#healthcheck)          | Check a container's health on startup.                                                                                                                                                                                                                 |
| [`LABEL`](https://docs.docker.com/reference/dockerfile/#label)                      | Add metadata to an image.                                                                                                                                                                                                                              |
| [`MAINTAINER`](https://docs.docker.com/reference/dockerfile/#maintainer-deprecated) | Specify the author of an image.                                                                                                                                                                                                                        |
| [`ONBUILD`](https://docs.docker.com/reference/dockerfile/#onbuild)                  | Specify instructions for when the image is used in a build.                                                                                                                                                                                            |
| [`RUN`](https://docs.docker.com/reference/dockerfile/#run)                          | Execute build commands.                                                                                                                                                                                                                                |
| [`SHELL`](https://docs.docker.com/reference/dockerfile/#shell)                      | Set the default shell of an image.                                                                                                                                                                                                                     |
| [`STOPSIGNAL`](https://docs.docker.com/reference/dockerfile/#stopsignal)            | Specify the system call signal for exiting a container.                                                                                                                                                                                                |
| [`USER`](https://docs.docker.com/reference/dockerfile/#user)                        | Set user and group ID.                                                                                                                                                                                                                                 |
| [`VOLUME`](https://docs.docker.com/reference/dockerfile/#volume)                    | Create volume mounts.                                                                                                                                                                                                                                  |
| [`WORKDIR`](https://docs.docker.com/reference/dockerfile/#workdir)                  | Change working directory.                                                                                                                                                                                                                              |

```
CMD ["executable","param1","param2"] (exec form)
CMD command param1 param2 (shell form)
```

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

# Expose port 80 (example)
EXPOSE 80

# specifies the command that will always execute when the container starts
ENTRYPOINT ["/bin/bash"]

# gives parameters to entrypoint
CMD ["echo", "Hello, World!"]

# Run build commands
RUN apt-get update && apt-get install -y curl

# Health check
HEALTHCHECK CMD curl --fail http://localhost:80/ || exit 1

# Specify volumes to mount
VOLUME ["/data"] 
#["my_named_volume"]

# Define the user and group ID
USER nobody:nogroup

# Add a stop signal for graceful shutdown
STOPSIGNAL SIGTERM

# Define the command to execute when the image is used in a build (on build)
ONBUILD RUN echo "This is a triggered instruction for build time."

```

| Feature             | ENTRYPOINT                                                                               | CMD                                                                        |
| ------------------- | ---------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Purpose             | Specifies the main command that always runs                                              | Default command or arguments that can be overridden                        |
| Overridable         | Partially overridable (via `docker run --entrypoint`)                                    | Fully overridable by arguments to `docker run`                             |
| Use Case            | Used when you want a container to execute a specific command consistently                | Used for default behavior that can be changed during runtime               |
| Syntax              | `ENTRYPOINT ["executable", "arg1", "arg2"]` (shell form: `ENTRYPOINT command arg1 arg2`) | `CMD ["executable", "arg1", "arg2"]` (shell form: `CMD command arg1 arg2`) |
| Combining with Args | Works well with CMD to define default arguments                                          | Typically overridden when ENTRYPOINT is used                               |
| Typical Examples    | `ENTRYPOINT ["python"]` to always run Python                                             | `CMD ["app.py"]` as a default script to execute with Python                |

[https://spacelift.io/blog/docker-entrypoint-vs-cmd](https://spacelift.io/blog/docker-entrypoint-vs-cmd)
