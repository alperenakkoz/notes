# Compose Commands

Reference for the modern `docker compose` CLI plugin (Compose v2+, replacing the legacy Python `docker-compose` v1 binary).

Source: [Docker Docs — `docker compose`](https://docs.docker.com/reference/cli/docker/compose/)

## Quick Examples

```bash
docker compose up -d --build                  # Start/rebuild services in the background
docker compose up --build --force-recreate    # Rebuild and recreate all containers
docker compose watch                          # Watch source files and auto-sync/rebuild
docker compose logs -f web                    # Follow logs for the web service
docker compose exec db psql -U user -d mydb   # Run an interactive command in a running container
docker compose down                           # Stop and remove containers and networks
docker compose down -v                        # Also remove named volumes declared in compose.yaml
```

## Command Reference

| Command | Description |
| --- | --- |
| [`docker compose bridge`](https://docs.docker.com/reference/cli/docker/compose/bridge/) | Convert Compose files into another model (e.g., Kubernetes manifests). |
| [`docker compose build`](https://docs.docker.com/reference/cli/docker/compose/build/) | Build or rebuild services. |
| [`docker compose cp`](https://docs.docker.com/reference/cli/docker/compose/cp/) | Copy files/folders between a service container and the local filesystem. |
| [`docker compose create`](https://docs.docker.com/reference/cli/docker/compose/create/) | Create containers for a service without starting them. |
| [`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/) | Stop and remove containers and networks. |
| [`docker compose exec`](https://docs.docker.com/reference/cli/docker/compose/exec/) | Execute a command in a running container. |
| [`docker compose images`](https://docs.docker.com/reference/cli/docker/compose/images/) | List images used by created containers. |
| [`docker compose kill`](https://docs.docker.com/reference/cli/docker/compose/kill/) | Force-stop service containers. |
| [`docker compose logs`](https://docs.docker.com/reference/cli/docker/compose/logs/) | View output from containers. |
| [`docker compose ls`](https://docs.docker.com/reference/cli/docker/compose/ls/) | List running Compose projects. |
| [`docker compose pause`](https://docs.docker.com/reference/cli/docker/compose/pause/) | Pause services. |
| [`docker compose port`](https://docs.docker.com/reference/cli/docker/compose/port/) | Print the public port for a port binding. |
| [`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/) | List containers in the Compose project. |
| [`docker compose publish`](https://docs.docker.com/reference/cli/docker/compose/publish/) | Publish a Compose application as an OCI artifact. |
| [`docker compose pull`](https://docs.docker.com/reference/cli/docker/compose/pull/) | Pull service images. |
| [`docker compose push`](https://docs.docker.com/reference/cli/docker/compose/push/) | Push service images. |
| [`docker compose restart`](https://docs.docker.com/reference/cli/docker/compose/restart/) | Restart service containers. |
| [`docker compose rm`](https://docs.docker.com/reference/cli/docker/compose/rm/) | Remove stopped service containers. |
| [`docker compose run`](https://docs.docker.com/reference/cli/docker/compose/run/) | Run a one-off command on a service. |
| [`docker compose start`](https://docs.docker.com/reference/cli/docker/compose/start/) | Start existing stopped services. |
| [`docker compose stop`](https://docs.docker.com/reference/cli/docker/compose/stop/) | Stop running services without removing them. |
| [`docker compose top`](https://docs.docker.com/reference/cli/docker/compose/top/) | Display running processes inside service containers. |
| [`docker compose unpause`](https://docs.docker.com/reference/cli/docker/compose/unpause/) | Unpause services. |
| [`docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/) | Create and start containers. |
| [`docker compose version`](https://docs.docker.com/reference/cli/docker/compose/version/) | Show Docker Compose version information. |
| [`docker compose volumes`](https://docs.docker.com/reference/cli/docker/compose/volumes/) | List volumes used by the project. |
| [`docker compose wait`](https://docs.docker.com/reference/cli/docker/compose/wait/) | Block until containers of all (or specified) services stop. |
| [`docker compose watch`](https://docs.docker.com/reference/cli/docker/compose/watch/) | Watch build context and rebuild/sync containers on file changes. |
