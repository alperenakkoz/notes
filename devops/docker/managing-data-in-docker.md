# Managing Data in Docker

[**Bind mounts | Docker Docs**](https://docs.docker.com/engine/storage/bind-mounts/) Host to container.

```bash
docker run --mount type=bind,src=<host-path>,dst=<container-path>
docker run --volume <host-path>:<container-path>
```

When you use a [bind mount](https://docs.docker.com/engine/storage/bind-mounts/), a file or directory on the host machine is mounted from the host into a container. By contrast, when you use a volume, a new directory is created **within Docker's storage** **directory on the host machine**, and Docker manages that directory's contents.&#x20;

[https://docs.docker.com/engine/storage/bind-mounts/#options-for---mount](https://docs.docker.com/engine/storage/bind-mounts/#options-for---mount)\
[https://docs.docker.com/engine/storage/bind-mounts/#options-for---volume](https://docs.docker.com/engine/storage/bind-mounts/#options-for---volume)

```yaml
#you can only specify bind mount in compose file
services:
  app:
    image: myapp
    volumes:
      - /path/on/host:/path/in/container
```

[**tmpfs mounts | Docker Docs**](https://docs.docker.com/engine/storage/tmpfs/)

Temporary, and only persisted in the host memory. When the container stops, the tmpfs mount is removed, and files written there won’t be persisted.

* Unlike volumes and bind mounts, you can't share tmpfs mounts between containers.
* This functionality is only available if you're running Docker on **Linux**.
* Setting permissions on tmpfs may cause them to [reset after container restart](https://github.com/docker/for-linux/issues/138). In some cases [setting the uid/gid](https://github.com/docker/compose/issues/3425#issuecomment-423091370) can serve as a workaround.

```bash
docker run --mount type=tmpfs,dst=<mount-path>
docker run --tmpfs <mount-path>
```

[https://docs.docker.com/engine/storage/tmpfs/#options-for---tmpfs](https://docs.docker.com/engine/storage/tmpfs/#options-for---tmpfs)\
[https://docs.docker.com/engine/storage/tmpfs/#options-for---mount](https://docs.docker.com/engine/storage/tmpfs/#options-for---mount)

```yaml
services:
  myapp:
    build: .
    tmpfs:
      - /app/tmp:rw,size=100m  # tmpfs mount for temporary storage
    ports:
      - "80:80"
```



[**Volumes | Docker Docs**](https://docs.docker.com/engine/storage/volumes/)

Volumes are persistent data stores for containers, created and managed by Docker. You can create a volume explicitly using the `docker volume create` command, or Docker can create a volume during container or service creation.

* Volumes are easier to back up or migrate than bind mounts.
* You can manage volumes using Docker CLI commands or the Docker API.
* Volumes work on both Linux and Windows containers.
* Volumes can be more safely shared among multiple containers.
* New volumes can have their content pre-populated by a container or build.
* When your application requires high-performance I/O.

> There is a lot of explanation. Read the docs.

```bash
docker run --mount type=volume,src=<volume-name>,dst=<mount-path>
docker run --volume <volume-name>:<mount-path>
```

<br>
