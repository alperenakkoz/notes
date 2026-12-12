# Monitoring Containers

What are the parameters you should look after in Docker?

* **Image count**
* **Image size**
* **Container count**
* **Container size**
* **Volume count**
* **Volume size**
* **CPU usage**
* **Memory usage**
* **Network bandwidth**
* **Disc throughput**
* **Process count**

The most popular solutions to be used for monitoring are **cAdvisor** and **Prometheus**.

```bash
docker system info
docker system df -v #disk usage
docker ps -s #Displays total file sizes
docker status --no-stream #displays resource usage statistics
docker ps -f status=exited #Shows exited containers
docker images -f dangling=true #Shows unused images
docker volumes -ls dangling=true #Shows unused volumes
```

Containers Vulnerabilities

* **Anchore Engine**
* **Vuls.io**
* **OpenSCAP**
* **CoreOS/Clair**<br>
