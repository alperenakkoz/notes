# Storage Drivers

Docker images and containers use a layered filesystem backed by pluggable storage backends (**containerd snapshotters** or legacy **graph drivers**).

Source: [Docker Docs — Storage drivers](https://docs.docker.com/engine/storage/drivers/)

## Image Layers & Writable Container Layer

A Docker image consists of a **series of read-only layers**. Each Dockerfile instruction that modifies the filesystem creates a new layer storing only the diff from the previous layer (both *adding* and *removing* files create a new layer).

When a container starts, Docker mounts a thin **writable container layer** on top of the read-only image layers:

- Multiple containers share the same underlying read-only image while keeping independent writable layers.
- Deleting a container deletes its writable layer; the underlying image remains untouched.
- Use minimal base images (such as `alpine`, `distroless`, or `scratch`) and multi-stage builds to avoid bloated layer chains.

<figure><img src="https://miro.medium.com/v2/resize:fit:675/1*l8YiwkfvUQsG_uGv9OyJDw.jpeg" alt="Container writable layer stacked over read-only image layers" height="469" width="675"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/">Storage drivers | Docker Docs</a></p></figcaption></figure>

> **Tip:** Use **Docker volumes** for write-intensive workloads, data that must persist beyond a container's lifecycle, and data shared across containers.

## [Copy-on-Write (CoW) Strategy](https://docs.docker.com/engine/storage/drivers/#the-copy-on-write-cow-strategy)

The first time a container modifies a file from a lower read-only layer, the file is copied up into the writable layer and modified there. This minimizes disk usage and I/O for unmodified files.

- **Trade-off**: Modifying even 1 KB of a 1 GB file copies the entire 1 GB file up into the writable layer, doubling disk usage for that file.

## containerd Image Store (Modern Default)

Docker has transitioned from legacy graph drivers to the **containerd image store** (using containerd snapshotters such as `overlayfs`):

- **Default** on new **Docker Desktop** installations and fresh **Docker Engine v29+** installations on Linux (upgraded legacy hosts keep their existing graph driver unless migrated).
- Unlocks native **multi-platform images**, **OCI attestations/SBOMs**, and **lazy-pulling snapshotters** (such as `stargz` / `nydus`).
- Can be toggled in `/etc/docker/daemon.json` via `"features": { "containerd-snapshotter": true }`.

## Legacy Storage Drivers (Graph Drivers)

When not using the containerd image store, Docker Engine selects a graph driver in the following priority order:

```text
priority = "overlay2,fuse-overlayfs,btrfs,zfs,vfs"
```

| Driver | Status / Use Case |
| --- | --- |
| `overlay2` | **Default** legacy graph driver for all mainstream Linux distributions. |
| `fuse-overlayfs` | Used for Rootless Docker when the host kernel does not support rootless native `overlay2`. |
| `btrfs` / `zfs` | Supported when the backing host filesystem is already `btrfs` or `zfs`. |
| `vfs` | Full deep-copy driver (no CoW); intended only for testing or environments without union filesystem support. |

> **Note:** Legacy drivers **`aufs`** and **`overlay`** were removed in **Docker Engine v24.0**, and **`devicemapper`** was removed in **Docker Engine v25.0**. Any `/etc/docker/daemon.json` referencing them will prevent `dockerd` from starting.

See [Select a storage driver](https://docs.docker.com/engine/storage/drivers/select-storage-driver/).

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*KxBIfckDMcKVO2kQ_UiunQ.jpeg" alt="OverlayFS storage driver architecture" height="168" width="700"><figcaption><p><a href="https://docs.docker.com/engine/storage/drivers/overlayfs-driver/">OverlayFS storage driver | Docker Docs</a></p></figcaption></figure>
