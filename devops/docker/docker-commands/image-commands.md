# Image Commands

Manage container images using `docker image` management commands (and their common top-level aliases).

Source: [Docker Docs — `docker image`](https://docs.docker.com/reference/cli/docker/image/)

## Command Reference

| Command | Alias | Description |
| --- | --- | --- |
| `docker image ls` | `docker images` | List local images. |
| `docker image pull <image>` | `docker pull` | Download an image from a registry. |
| `docker image push <image>` | `docker push` | Upload an image to a registry. |
| `docker image tag <src> <dst>` | `docker tag` | Create a new tag pointing to an existing image. |
| `docker image inspect <image>` | — | Display detailed JSON metadata for an image. |
| `docker image history <image>` | `docker history` | Show the layer history of an image. |
| `docker image rm <image>` | `docker rmi` | Remove one or more local images. |
| `docker image prune` | — | Remove dangling images (add `-a` to remove all unused images). |
| `docker image save` | `docker save` | Export one or more images to a tar archive. |
| `docker image load` | `docker load` | Load images from a tar archive or `STDIN`. |
| `docker image import` | `docker import` | Create a new filesystem image from a tarball. |

## Examples

```bash
# List and inspect images
docker image ls
docker image inspect <image>
docker image history <image>

# Pull, tag, and push
docker image pull debian
docker image tag httpd fedora/httpd:version1.0
docker image push registry-host:5000/myadmin/rhel-httpd:latest

# Save, load, and import archives
docker image save busybox > busybox.tar
docker image load < busybox.tar.gz
docker image import https://example.com/exampleimage.tgz

# Clean up images
docker image rm test1:latest
docker image prune        # Dangling images only (add -a for all unused images)
```
