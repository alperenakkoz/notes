# Storage drivers

[https://docs.docker.com/engine/storage/drivers/](https://docs.docker.com/engine/storage/drivers/)

The layers are stacked on top of each other. When you create a new container, you add a new writable layer on top of the underlying layers. This layer is often called the “container layer”. All changes made to the running container, such as writing new files, modifying existing files, and deleting files, are written to this thin writable container layer.

When you create an image based on another one, you only add delta. The problem is there is a chain of layers, which are obsolete in most cases, inherited from the base image to all its children down by the chain. The best way is to build an image from scratch or from a simple base image.

<figure><img src="https://miro.medium.com/v2/resize:fit:675/1*l8YiwkfvUQsG_uGv9OyJDw.jpeg" alt="" height="469" width="675"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/">Storage drivers | Docker Docs</a></p></figcaption></figure>

Use **Docker volumes** for write-intensive data, data that must persist beyond the container’s lifespan, and data that must be shared between containers.

A Docker image is built up from a **series of layers**. Commands that modify the filesystem create a new layer. Each layer is only a set of differences from the layer before it. Note that both _adding_, and _removing_ files will result in a new layer.

All writes to the container that add new or modify existing data are stored in this writable layer. When the container is deleted, the writable layer is also deleted. The underlying image remains unchanged.

Because each container has its own writable container layer, and all changes are stored in this container layer, multiple containers can share access to the same underlying image and yet have their own data state.

#### [The copy-on-write (CoW) strategy](https://docs.docker.com/engine/storage/drivers/#the-copy-on-write-cow-strategy) <a href="#e940" id="e940"></a>

The first time another layer needs to modify the file (when building the image or running the container), the file is copied into that layer and modified. This minimizes I/O and the size of each of the subsequent layers.

**Disadvantage**: Let’s say you have a 1 GB file and you added a 1 KB on it. Docker copies that 1 GB. Doubled your size.

#### Storage Devices Types <a href="#id-47f3" id="id-47f3"></a>

```
priority = "overlay2,fuse-overlayfs,btrfs,zfs,vfs"
```

[Select a storage driver | Docker Docs](https://docs.docker.com/engine/storage/drivers/select-storage-driver/)

**Overlay** is preffered storage driver for Linux.

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*KxBIfckDMcKVO2kQ_UiunQ.jpeg" alt="" height="168" width="700"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/overlayfs-driver/">OverlayFS storage driver | Docker Docs</a></p></figcaption></figure>

<br>
