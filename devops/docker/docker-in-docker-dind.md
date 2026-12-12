# Docker in Docker (DinD)

[Docker-in-Docker: Containerized CI Workflows | Docker](https://www.docker.com/resources/docker-in-docker-containerized-ci-workflows-dockercon-2023/)

Docker-in-Docker (DinD) is a technique to run Docker containers inside another Docker container. DinD makes it easy to create an isolated environment for each application or service under test in a CI platform.

```bash
docker run --privileged --name dind -d docker:stable-dind
docker run -ti --rm -v /var/run/docker.sock:/var/run/docker.sock docker
```

By default, a UNIX domain socket is created at **/var/run/docker.sock**. It requires root permission or Docker group membership. If access to the Docker daemon remotely is needed, you should enable the TCP socket. default setup ensures **unencrypted and unauthenticated** direct access to the Docker daemon. It is recommended to utilize **port 2375 for unencrypted** and **port 2376 for encrypted** communication with the daemon.

#### Accessing Remote Docker <a href="#id-6902" id="id-6902"></a>

```bash
export DOCKER_HOST=tcp://IPV4_ADDRESS:2375
docker ps

#same as above
docker -H tcp://IPV4_ADDRESS:2375 ps

#api
curl IPV4_ADDRESS:2375/info #docker info
curl IPV4_ADDRESS:2375/images/json #docker images
curl IPV4_ADDRESS:2375/containers/json #docker ps
curl IPV4_ADDRESS:2375/containers/json?all=1 #docker ps -a
```

<br>
