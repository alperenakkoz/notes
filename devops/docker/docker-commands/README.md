---
description: General ones
---

# Docker Commands

General-purpose Docker CLI commands for daemon management, project initialization, registry authentication, image analysis, and BuildKit builds.

## Quick Reference

| Command | Purpose |
| --- | --- |
| `dockerd` | Start the Docker daemon directly (normally managed via `sudo systemctl start docker`). |
| [`docker init`](https://docs.docker.com/reference/cli/docker/init/) | Scaffold `.dockerignore`, `Dockerfile`, `compose.yaml`, and `README.Docker.md` for a project (Docker Desktop 4.27+). |
| [`docker inspect`](https://docs.docker.com/reference/cli/docker/inspect/) | Return detailed low-level JSON metadata for containers, images, volumes, or networks. |
| [`docker login`](https://docs.docker.com/reference/cli/docker/login/) / `logout` | Authenticate with or sign out of a container registry (defaults to Docker Hub). |
| [`docker scout`](https://docs.docker.com/reference/cli/docker/scout/) | Analyze images for CVEs, SBOMs, supply-chain attestations, and base-image updates. |
| [`docker buildx`](https://docs.docker.com/build/concepts/overview/) | Modern BuildKit-based build CLI for multi-platform builds, caching, secrets, and lint checks. |

## Registry Authentication

```bash
docker login
docker logout localhost:8080 # Defaults to the daemon's default registry if omitted
```

## [`docker scout`](https://docs.docker.com/reference/cli/docker/scout/)

```bash
# Quick vulnerability and policy overview
docker scout quickview myimage:v1

# Detailed CVE listing
docker scout cves myimage:v1
```

## [`docker buildx`](https://docs.docker.com/build/concepts/overview/)

`buildx` is the modern BuildKit-based build CLI (see [Difference between `docker build` and `docker buildx build`](https://docs.docker.com/build/builders/#difference-between-docker-build-and-docker-buildx-build)).

```bash
# Build and tag an image locally
docker buildx build -t myimage:v1 .

# Run Dockerfile lint checks without building
docker buildx build --check .

# Multi-platform build and push to a registry
docker buildx build --platform linux/amd64,linux/arm64 -t user/myimage:v1 --push .

# Export build output to a local directory
docker buildx build -o type=local,dest=./out .
```

## [`docker trust`](https://docs.docker.com/reference/cli/docker/trust/) *(Deprecated / Retired)*

> **Warning:** **Docker Content Trust (DCT)** and the legacy Notary v1 service (`notary.docker.io`) are **deprecated and retired** (shut down December 2026). Unset `DOCKER_CONTENT_TRUST=1` in CI pipelines and use modern OCI-native signing and verification tools instead: **Sigstore Cosign**, **Notation (The Notary Project)**, **Docker Scout** attestations, or explicit `@sha256:...` digest pinning.
