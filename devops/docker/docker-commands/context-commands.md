# Context Commands

`docker context` manages **Docker environments (contexts)**. A context stores CLI connection settings for a local or remote Docker daemon, making it easy to switch between multiple hosts without manually exporting `DOCKER_HOST`.

Source: [Docker Docs — `docker context`](https://docs.docker.com/reference/cli/docker/context/)

## Command Reference

| Command | Description |
| --- | --- |
| `docker context ls` | List available contexts (active context is marked with `*`). |
| `docker context show` | Print the name of the active context. |
| `docker context create <name>` | Create a new context targeting a local, SSH, or TLS endpoint. |
| `docker context use <name>` | Switch the CLI to use the specified context. |
| `docker context update <name>` | Update an existing context's endpoint or description. |
| `docker context inspect <name>` | Display detailed JSON configuration for one or more contexts. |
| `docker context export <name>` | Export a context to a tar archive (or `STDOUT`). |
| `docker context import <name>` | Import a context from a tar or zip file. |
| `docker context rm <name>` | Remove one or more contexts. |

## Examples

```bash
# List contexts and show the active one
docker context ls
docker context show

# Create a remote context over SSH (recommended over raw TCP)
docker context create remote-prod --docker "host=ssh://user@prod.example.com"

# Create a context from the current one (or pass --from <old-context>)
docker context create my-context

# Switch active context
docker context use my-context

# Update a context to use a TLS-secured TCP endpoint
docker context update \
  --description "Production Docker host" \
  --docker "host=tcp://myserver:2376,ca=~/ca-file,cert=~/cert-file,key=~/key-file" \
  my-context

# Export, import, inspect, and remove
docker context export my-context my-context.tar
docker context import my-context my-context.tar
docker context inspect my-context
docker context rm my-context
```
