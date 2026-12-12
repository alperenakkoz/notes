# Compose Commands

```bash
docker compose up -d --build   # Start/rebuild everything
docker compose up --build --force-recreate
docker compose logs -f web     # Watch logs for the web service
docker compose exec db psql -U user -d mydb  # Connect to the DB
docker compose down            # Tear it all down
```

[https://docs.docker.com/reference/cli/docker/compose/](https://docs.docker.com/reference/cli/docker/compose/)

| Command                                                                                   | Description                                                                           |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| [`docker compose bridge`](https://docs.docker.com/reference/cli/docker/compose/bridge/)   | Convert compose files into another model                                              |
| [`docker compose build`](https://docs.docker.com/reference/cli/docker/compose/build/)     | Build or rebuild services                                                             |
| [`docker compose cp`](https://docs.docker.com/reference/cli/docker/compose/cp/)           | Copy files/folders between a service container and the local filesystem               |
| [`docker compose create`](https://docs.docker.com/reference/cli/docker/compose/create/)   | Creates containers for a service                                                      |
| [`docker compose down`](https://docs.docker.com/reference/cli/docker/compose/down/)       | Stop and remove containers, networks                                                  |
| [`docker compose exec`](https://docs.docker.com/reference/cli/docker/compose/exec/)       | Execute a command in a running container                                              |
| [`docker compose images`](https://docs.docker.com/reference/cli/docker/compose/images/)   | List images used by the created containers                                            |
| [`docker compose kill`](https://docs.docker.com/reference/cli/docker/compose/kill/)       | Force stop service containers                                                         |
| [`docker compose logs`](https://docs.docker.com/reference/cli/docker/compose/logs/)       | View output from containers                                                           |
| [`docker compose ls`](https://docs.docker.com/reference/cli/docker/compose/ls/)           | List running compose projects                                                         |
| [`docker compose pause`](https://docs.docker.com/reference/cli/docker/compose/pause/)     | Pause services                                                                        |
| [`docker compose port`](https://docs.docker.com/reference/cli/docker/compose/port/)       | Print the public port for a port binding                                              |
| [`docker compose ps`](https://docs.docker.com/reference/cli/docker/compose/ps/)           | List containers                                                                       |
| [`docker compose publish`](https://docs.docker.com/reference/cli/docker/compose/publish/) | Publish compose application                                                           |
| [`docker compose pull`](https://docs.docker.com/reference/cli/docker/compose/pull/)       | Pull service images                                                                   |
| [`docker compose push`](https://docs.docker.com/reference/cli/docker/compose/push/)       | Push service images                                                                   |
| [`docker compose restart`](https://docs.docker.com/reference/cli/docker/compose/restart/) | Restart service containers                                                            |
| [`docker compose rm`](https://docs.docker.com/reference/cli/docker/compose/rm/)           | Removes stopped service containers                                                    |
| [`docker compose run`](https://docs.docker.com/reference/cli/docker/compose/run/)         | Run a one-off command on a service                                                    |
| [`docker compose start`](https://docs.docker.com/reference/cli/docker/compose/start/)     | Start services                                                                        |
| [`docker compose stop`](https://docs.docker.com/reference/cli/docker/compose/stop/)       | Stop services                                                                         |
| [`docker compose top`](https://docs.docker.com/reference/cli/docker/compose/top/)         | Display the running processes                                                         |
| [`docker compose unpause`](https://docs.docker.com/reference/cli/docker/compose/unpause/) | Unpause services                                                                      |
| [`docker compose up`](https://docs.docker.com/reference/cli/docker/compose/up/)           | Create and start containers                                                           |
| [`docker compose version`](https://docs.docker.com/reference/cli/docker/compose/version/) | Show the Docker Compose version information                                           |
| [`docker compose volumes`](https://docs.docker.com/reference/cli/docker/compose/volumes/) | List volumes                                                                          |
| [`docker compose wait`](https://docs.docker.com/reference/cli/docker/compose/wait/)       | Block until containers of all (or specified) services stop.                           |
| [`docker compose watch`](https://docs.docker.com/reference/cli/docker/compose/watch/)     | Watch build context for service and rebuild/refresh containers when files are updated |
