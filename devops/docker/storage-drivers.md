# Storage Drivers

Source: [Docker Docs — Storage drivers](https://docs.docker.com/engine/storage/drivers/)

A Docker image is built from a **series of read-only layers**. Each instruction that modifies the filesystem creates a new layer storing only the differences from the previous layer (both *adding* and *removing* files create a new layer).

When you start a container, Docker adds a thin **writable container layer** on top of the image's read-only layers. All runtime writes, modifications, and deletions are stored in this layer:

- Multiple containers can share the same underlying read-only image while maintaining independent writable layers.
- When a container is deleted, its writable layer is deleted; the underlying image remains unchanged.
- To avoid bloated layer chains inherited from heavy base images, build from minimal base images (or `scratch`).

<figure><img src="https://miro.medium.com/v2/resize:fit:675/1*l8YiwkfvUQsG_uGv9OyJDw.jpeg" alt="" height="469" width="675"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/">Storage drivers | Docker Docs</a></p></figcaption></figure>

> **Info:** Use **Docker volumes** for write-intensive workloads, data that must persist beyond a container's lifecycle, and data shared between containers.

## [Copy-on-Write (CoW) Strategy](https://docs.docker.com/engine/storage/drivers/#the-copy-on-write-cow-strategy)

The first time a container modifies a file from a lower read-only layer, the file is copied up into the writable layer and modified there. This minimizes disk usage and I/O for unmodified files.

- **Trade-off**: Modifying even 1 KB of a 1 GB file copies the entire 1 GB file into the writable layer, doubling disk usage for that file.

## Storage Driver Priority

```text
priority = "overlay2,fuse-overlayfs,btrfs,zfs,vfs"
```

**`overlay2`** is the preferred storage driver for Linux. See [Select a storage driver](https://docs.docker.com/engine/storage/drivers/select-storage-driver/).

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*KxBIfckDMcKVO2kQ_UiunQ.jpeg" alt="" height="168" width="700"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/overlayfs-driver/">OverlayFS storage driver | Docker Docs</a></p></figcaption></figure>
