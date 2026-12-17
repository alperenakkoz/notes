# Configure the Docker Daemon

Configure the Docker daemon (`dockerd`) using either CLI flags or the `/etc/docker/daemon.json` configuration file (preferred for persistent settings).

> **Warning:** If the same option is specified in both CLI flags (e.g., in the `systemd` unit file) and `/etc/docker/daemon.json`, the Docker daemon fails to start and logs an error.

Source: [Docker Docs — Configure the Docker daemon](https://docs.docker.com/engine/daemon/)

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

## Common `daemon.json` Options

| Option | Purpose |
| --- | --- |
| `log-driver`, `log-opts` | Set the default container logging driver and rotation limits (`max-size`, `max-file`). |
| `live-restore` | Keep running containers alive during daemon downtime or upgrades (`true`). |
| `features.containerd-snapshotter` | Enable (`true`) or disable (`false`) the containerd image store (default on fresh Docker Engine v29+ installs). |
| `default-address-pools` | Customize IP CIDR ranges allocated to user-defined bridge networks. |
| `insecure-registries` | Allow pushing/pulling over HTTP or self-signed TLS for specified local registries. |
| `data-root` | Change the root directory for Docker's persistent data (default `/var/lib/docker`). |

## Applying Changes

```bash
# Reload supported options (e.g., debug, labels) without restarting containers
sudo systemctl reload docker

# Full restart (required for most structural changes like hosts or storage)
sudo systemctl restart docker
```
