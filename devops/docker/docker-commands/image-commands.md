# Image Commands

Source: [Docker Docs — `docker image`](https://docs.docker.com/reference/cli/docker/image/)

```bash
# Show the layer history of an image
docker history <image>

# Import a tarball to create a filesystem image
docker import https://example.com/exampleimage.tgz

# Display detailed metadata on an image
docker image inspect <image>

# Load an image from a tar archive or STDIN
docker load < busybox.tar.gz

# List images
docker image ls

# Remove unused (dangling) images (add -a to remove all unused images)
docker image prune

# Download an image from a registry
docker image pull debian

# Push an image to a registry
docker image push registry-host:5000/myadmin/rhel-httpd:latest

# Remove one or more images (alias for `docker image rm`)
docker rmi test1:latest

# Save one or more images to a tar archive (streamed to STDOUT by default)
docker save busybox > busybox.tar

# Tag an image
docker tag httpd fedora/httpd:version1.0
```
