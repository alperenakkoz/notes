# Docker volume commands

[https://docs.docker.com/reference/cli/docker/volume/](https://docs.docker.com/reference/cli/docker/volume/)

```bash
docker volume create foo
docker volume create --driver local \
    --opt type=tmpfs \
    --opt device=tmpfs \
    --opt o=size=100m,uid=1000 \
    foo
    
docker volume inspect foo
docker volume ls
docker volume prune #delete unused 
docker volume rm foo
```

