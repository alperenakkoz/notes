# Docker

Docker simplifies application **development**, **testing**, and **deployment** by packaging applications and their dependencies into isolated, portable containers that run consistently across environments.

<figure><img src="../../.gitbook/assets/1_ZfW_ZElFQ7mN_qsf-f8Qdg.webp" alt="Docker architecture overview"><figcaption></figcaption></figure>

## Core Components

| Component | Role |
| --- | --- |
| **Docker client** | Uses the CLI (`docker`) to communicate with the Docker daemon over the Docker API. |
| **Docker daemon (`dockerd`)** | Listens for Docker API requests and manages images, containers, networks, and volumes. |
| **Docker registry** | Stores and distributes container images (Docker Hub is the default public registry). |
| **`containerd`** | Manages the container lifecycle, image pulling/storage, and snapshotters. |
| **`containerd-shim`** | Intermediary between `containerd` and the container process, allowing containers to keep running even if `containerd` restarts. |
| **`runc`** | Low-level OCI runtime that interacts with the Linux kernel to create and run isolated containers. |
| [**Container**](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/) | Runnable instance of an image with its own isolated filesystem, network, and resource limits. |
| **Docker image** | Immutable, read-only template of layered filesystem snapshots used to create containers. |

> **Note:** Modern Docker Engine (v29+) and Docker Desktop installations default to the **containerd image store** and **BuildKit** (`docker buildx`), enabling native multi-platform images, OCI attestations, and faster parallel builds.

## Architecture Flow

```text
Docker client → Docker daemon (dockerd) → containerd → containerd-shim → runc → container
```
