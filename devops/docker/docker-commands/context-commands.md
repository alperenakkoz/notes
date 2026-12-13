# Context Commands

`docker context` manages **Docker environments (contexts)**. A context defines the CLI connection settings for a Docker daemon (local or remote), making it easy to switch between multiple Docker hosts or endpoints.

Source: [Docker Docs — `docker context`](https://docs.docker.com/reference/cli/docker/context/)

```bash
# List available contexts
docker context ls

# Create a context from the current one (or use --from <old-context>)
docker context create my-context

# Export a context to a tar archive (or STDOUT)
docker context export my-context my-context.tar

# Import a context from a tar or zip file
docker context import my-context my-context.tar

# Display detailed information on one or more contexts
docker context inspect my-context

# Remove a context
docker context rm my-context

# Print the current active context name
docker context show

# Update a context's configuration
docker context update \
    --description "some description" \
    --docker "host=tcp://myserver:2376,ca=~/ca-file,cert=~/cert-file,key=~/key-file" \
    my-context

# Switch to another context
docker context use my-context
```

