# Context commands

`docker context` commands are used to manage **Docker environments (contexts)**. A Docker context defines the settings and configuration for a specific Docker CLI environment, including which Docker daemon to connect to, whether it's local or remote. This is especially useful when you need to switch between multiple Docker hosts or APIs.

```bash
docker context ls

#you can also use --from <oldContextName>
docker context create my-context #from current one 

#Export a context to a tar archive FILE or a tar stream on STDOUT.
docker context export	

#Import a context from a tar or zip file
docker context import

#Display detailed information on one or more contexts
docker context inspect "name"

docker context rm

docker context show #current context name

#Update a context
docker context update \
    --description "some description" \
    --docker "host=tcp://myserver:2376,ca=~/ca-file,cert=~/cert-file,key=~/key-file" \
    my-context

#set context
docker context use CONTEXT
```

