# Configure the Docker daemon

Use flags or use **/etc/docker/daemon.json.** If you use both of them and they collide the Docker daemon won’t start and print an error message.

[https://docs.docker.com/engine/daemon/#configure-the-docker-daemon](https://docs.docker.com/engine/daemon/#configure-the-docker-daemon)

```bash
dockerd --debug \
  --tls=true \
  --tlscert=/var/docker/server.pem \
  --tlskey=/var/docker/serverkey.pem \
  --host tcp://192.168.59.3:2376
```
