# Docker

Docker simplifies application **development**, **testing**, and **deployment**. Applications run in isolated containers with consistent environments and can be scaled and managed via a container orchestration system.

<figure><img src="../../.gitbook/assets/1_ZfW_ZElFQ7mN_qsf-f8Qdg.webp" alt=""><figcaption></figcaption></figure>

## Core Components

- **Docker client**: Uses the CLI (`docker` command) to communicate with the Docker daemon over the Docker API.
- **Docker daemon (`dockerd`)**: Listens for Docker API requests and manages Docker objects (images, containers, networks, and volumes).
- **Docker registry**: Stores Docker images. Docker Hub is a public registry that Docker searches by default.
- **`containerd`**: Manages the container lifecycle, including image pulling, container execution, and namespaces.
- **`containerd-shim`**: Acts as the intermediary between `containerd` and the container process, allowing containers to remain running even if `containerd` restarts.
- **`runc`**: Low-level OCI runtime that interacts directly with the Linux kernel to create and run isolated containers.
- [**Container**](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/): A runnable instance of a container image, providing an isolated environment with its own filesystem, network, and resources.
- **Docker image**: An immutable, read-only template (essentially a **snapshot of a container**) used to create containers.

## Architecture Flow

```text
Docker client → Docker daemon (dockerd) → containerd → containerd-shim → runc → container
```
