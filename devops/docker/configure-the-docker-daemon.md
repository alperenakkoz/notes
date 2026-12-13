# Configure the Docker Daemon

Configure the Docker daemon (`dockerd`) using CLI flags or the `/etc/docker/daemon.json` configuration file.

> **Info:** If the same option is specified in both CLI flags and `/etc/docker/daemon.json`, the Docker daemon fails to start and prints an error.

Source: [Docker Docs — Configure the Docker daemon](https://docs.docker.com/engine/daemon/#configure-the-docker-daemon)

## Example CLI Flags

```bash
dockerd --debug \
  --tls=true \
  --tlscert=/var/docker/server.pem \
  --tlskey=/var/docker/serverkey.pem \
  --host tcp://192.168.59.3:2376
```

## Equivalent `daemon.json`

```json
{
  "debug": true,
  "tls": true,
  "tlscert": "/var/docker/server.pem",
  "tlskey": "/var/docker/serverkey.pem",
  "hosts": ["tcp://192.168.59.3:2376"]
}
```
