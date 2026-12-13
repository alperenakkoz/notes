# Monitoring Containers

## Key Metrics to Track

- **Image count** and **image size**
- **Container count** and **container size**
- **Volume count** and **volume size**
- **CPU usage** and **memory usage**
- **Network bandwidth**
- **Disk throughput**
- **Process count**

Popular container monitoring tools include **cAdvisor** and **Prometheus**.

## Useful Inspection Commands

```bash
docker system info                     # System-wide Docker information
docker system df -v                    # Detailed disk usage
docker ps -s                           # Display container file sizes
docker stats --no-stream               # One-shot snapshot of resource usage
docker ps -f status=exited             # Show exited containers
docker images -f dangling=true         # Show unused (dangling) images
docker volume ls -f dangling=true      # Show unused volumes
```

## Container Vulnerability Scanners

- **Anchore Engine** / **Grype**
- **Vuls.io**
- **OpenSCAP**
- **Clair** (Quay/CoreOS)
- **Trivy**
