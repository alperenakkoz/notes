# Docker

Docker helps facilitate application **development**, **testing** and **deployment**. They can be run separately in containers without configuring the environment and scale and manage them via the containers orchestration system.

<figure><img src="../../.gitbook/assets/1_ZfW_ZElFQ7mN_qsf-f8Qdg.webp" alt=""><figcaption></figcaption></figure>



**Client** can use CLI to communicate with **docker daemon**. The `docker` command uses the Docker API.

**Docker daemon (dockerd)** listens for Docker API requests and manages Docker objects.

A **Docker registry** stores Docker images. Docker Hub is a public registry that anyone can use, and Docker looks for images on Docker Hub by default.

**containerd** handles the container lifecycle, such as image pulling, container execution, and managing namespaces.

**containerd-shim** ensures the container remains running by acting as the intermediary between containerd and the container process.

**runc**  is responsible for the low-level creation and management of containers, directly interacting with the Linux kernel to create isolated environments.

A [**container** ](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)is the running instance of a container image, providing an isolated environment where applications execute with their own filesystem, network, and resources.

Docker client -> Docker daemon -> containerd ->containerd-shim -> runc -> container

A **Docker image** is an inert, immutable file essentially presenting a **snapshot** **of a container**.
