# Monitoring Containers

Observing container resource consumption, disk usage, and image security vulnerabilities helps catch leaks, sizing issues, and supply-chain risks early.

## Key Metrics to Track

- **Storage**: Image count/size, container writable-layer size, volume count/size, and build cache size.
- **Compute**: CPU usage, CPU throttling, memory usage/OOM events, and process (PID) count.
- **I/O**: Network bandwidth/packet drops and disk throughput/IOPS.

Common monitoring stacks include **cAdvisor**, **Prometheus**, **Grafana**, and **OpenTelemetry**.

## Useful Inspection Commands

| Command | Purpose |
| --- | --- |
| `docker system info` | Display system-wide Docker configuration, storage backend, and runtime stats. |
| `docker system df -v` | Detailed breakdown of disk usage across images, containers, volumes, and build cache. |
| `docker ps -s` | List running containers with their writable-layer and virtual sizes. |
| `docker stats --no-stream` | One-shot snapshot of CPU, memory, network, and block I/O per container. |
| `docker ps -f status=exited` | List exited containers. |
| `docker image ls -f dangling=true` | List untagged (dangling) images. |
| `docker volume ls -f dangling=true` | List unused volumes. |

## Container Vulnerability Scanners

| Tool | Notes |
| --- | --- |
| **Docker Scout** | Built into Docker CLI (`docker scout cves <image>`) for CVE scanning, SBOMs, and base-image recommendations. |
| **Trivy** | Fast, all-in-one open-source scanner for images, filesystems, Git repos, and IaC configs. |
| **Grype** *(Anchore)* | Open-source vulnerability scanner (pairs with **Syft** for SBOM generation; supersedes legacy Anchore Engine). |
| **Clair** | Static vulnerability analyzer used by Quay and self-hosted registries. |
| **OpenSCAP** | Compliance and vulnerability auditing framework (SCAP standard). |
