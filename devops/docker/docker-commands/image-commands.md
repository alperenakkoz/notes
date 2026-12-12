# Image Commands

[https://docs.docker.com/reference/cli/docker/image/](https://docs.docker.com/reference/cli/docker/image/)

```bash
docker history docker

#Import the contents from a tarball to create a filesystem image
docker import https://example.com/exampleimage.tgz

docker image inspect

#Load an image from a tar archive or STDIN
docker load < busybox.tar.gz

docker image ls	

docker image prune #Remove unused images

#Download an image from a registry
docker image pull debian

docker image push registry-host:5000/myadmin/rhel-httpd:latest

#Remove one or more images. docker image rm
docker rmi test1:latest

#Save one or more images to a tar archive (streamed to STDOUT by default)
docker save busybox > busybox.tar

docker tag httpd fedora/httpd:version1.0
```
