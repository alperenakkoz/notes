# Container commands

#### [docker run | Docker Docs](https://docs.docker.com/reference/cli/docker/container/run/) <a href="#id-093a" id="id-093a"></a>

There are a lot of options. Most used ones;

* [`--name`](https://docs.docker.com/reference/cli/docker/container/run/#name) Assign a name to the container
* [`-d, --detach`](https://docs.docker.com/reference/cli/docker/container/run/#detach) **r**un container in background and print container ID
* [`-P, --publish-all`](https://docs.docker.com/reference/cli/docker/container/run/#publish-all) publish all exposed ports to random ports
* [`-p, --publish`](https://docs.docker.com/reference/cli/docker/container/run/#publish)publish a container’s port(s) to the host
* [`--restart`](https://docs.docker.com/reference/cli/docker/container/run/#restart)`=` restart policy to apply when a container exits (default ‘no’). `on-failure[:max-retries], always, unless-stopped.`
* [`-i, --interactive`](https://docs.docker.com/reference/cli/docker/container/run/#interactive)use it to keep STDIN open even if not attached
* [`-t, --tty`](https://docs.docker.com/reference/cli/docker/container/run/#tty)use it to allocate a pseudo -TTY

[https://stackoverflow.com/questions/30209776/docker-container-will-automatically-stop-after-docker-run-d](https://stackoverflow.com/questions/30209776/docker-container-will-automatically-stop-after-docker-run-d)

* [`--rm`](https://docs.docker.com/reference/cli/docker/container/run/#rm) automatically remove the container and its associated anonymous volumes when it exits
* [`-v, --volume`](https://docs.docker.com/reference/cli/docker/container/run/#volume)bind mount a volume
* [`-e, --env`](https://docs.docker.com/reference/cli/docker/container/run/#env) set environment variables
* [`-l, --label`](https://docs.docker.com/reference/cli/docker/container/run/#label) set meta data on a container
* [`--log-driver`](https://docs.docker.com/reference/cli/docker/container/run/#log-driver)logging driver for the container
* `-u, --user` Username or UID (format: \<name|uid>\[:\<group|gid>])
* [`-w, --workdir`](https://docs.docker.com/reference/cli/docker/container/run/#workdir) Working directory inside the container
* `--entrypoint` overwrite the default ENTRYPOINT of the image

[https://stackoverflow.com/questions/28721699/root-password-inside-a-docker-container](https://stackoverflow.com/questions/28721699/root-password-inside-a-docker-container)

[Docker container](https://docs.docker.com/reference/cli/docker/container/) commands. It's for managing containers.

```bash
#Create a new image from a container's changes
docker commit my_container my_image:v1

#Copy files/folders between a container and the local filesystem
docker cp ./some_file CONTAINER:/work

#Create a new container. But it won't start. Run will create and start
docker create --name my_container my_image
docker run --name my_container -d nginx:alpine #detach mode. BG process.

#one or more running containers
docker start my_container
docker stop my_container
docker restart my_container
docker pause my_container #On Windows, only Hyper-V containers can be paused
docker unpause my_container 

#Execute a command in a running container
docker exec -d mycontainer touch /tmp/execWorks
docker exec -it mycontainer sh #interactive shell

#Export a container's filesystem as a tar archive
docker export red_panda > latest.tar

#Display detailed information on one or more containers. inspect is general.
docker container inspect my_container 

#Kill one or more running containers
docker kill my_container

#Fetch the logs of a container
docker logs -f --until=2s my_container 

#List containers. ps and list same
docker container list -a
docker ps --filter "name=nostalgic_stallman"

#List port mappings or a specific mapping for the container
docker port my_container 

#Remove all stopped containers
docker container prune

docker rename my_container my_new_container

#remove with its volumes
docker rm --volumes redis

#Display a live stream of container(s) resource usage statistics
docker stats

#Display the running processes of a container
docker top my_container 
```
