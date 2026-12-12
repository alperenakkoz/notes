# Interview

#### **What is the purpose of output values in Terraform?** <a href="#id-23-how-do-you-use-terraform-to-provision-infrastructure-on-aws" id="id-23-how-do-you-use-terraform-to-provision-infrastructure-on-aws"></a>

Output values are used to expose information about the resources a Terraform configuration manages. They serve two main purposes: for a root module, they print useful data to the CLI after an apply, such as a server's public IP address. For a child module, outputs act as a return value, allowing data about its resources to be passed to the parent module for use in other resource configurations. This is the primary way to share data between modules.

\
**What is a Terraform module and why are they used?**

A Terraform module is a container for a set of related resources that are managed together. Modules are used to organize, encapsulate, and reuse infrastructure code. primary benefits are reducing code duplication, improving maintainability, and establishing standardized, reusable components



#### Can Terraform be utilized to manage infrastructure that is hosted on-premises? <a href="#id-28-can-terraform-be-utilized-to-manage-infrastructure-that-is-hosted-onpremises" id="id-28-can-terraform-be-utilized-to-manage-infrastructure-that-is-hosted-onpremises"></a>

Yes, Terraform can employ custom scripts or providers like VMware or OpenStack to manage on-premises infrastructure. It enables version control and automation via infrastructure as code practices. It ensures scalability and consistency in on-premises and cloud environments.

\
**What is the difference between the count and for\_each meta-arguments?**

Both count and for\_each are used to create multiple instances of a resource, but they differ in how they identify and manage those instances. count takes an integer and creates that many copies, referencing them via an index (e.g., resource.name). for\_each takes a map or a set of strings and creates one instance for each item, referencing them via the map key or set value (e.g., resource.name\["key"]). This key-based mapping makes for\_each more stable when items are added or removed.

```hcl
variable "buckets" {
  default = ["app", "logs", "backups"]
}

resource "aws_s3_bucket" "example" {
  for_each = toset(var.buckets)
  bucket = "mycompany-${each.key}"
}

resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
  
  tags = {
    Name = "web-${count.index}"
  }
}

```

#### **When would you choose for\_each over count?** <a href="#id-34-explain-the-concept-of-resource-lifecycle-in-terraform" id="id-34-explain-the-concept-of-resource-lifecycle-in-terraform"></a>

You should choose for\_each over count when you need to create multiple resources that are not identical or when the collection of resources might change over time. for\_each is superior when removing an item from the collection, as it will only destroy the specific resource associated with that key. With count, removing an item from the middle of a list will cause all subsequent resources to be destroyed and recreated due to the re-indexing of the list, which can be highly disruptive in a production environment.

\
You modified an **AWS RDS instance** parameter in Terraform, but instead of updating it, Terraform plans to **delete and recreate the instance**. Why is this happening, and how can you avoid downtime?

**Solution:**

> Some **Terraform changes force resource recreation** (e.g., changing `allocated_storage` in RDS).
>
> To minimize downtime:
>
> * Check the **Terraform documentation** to confirm which properties trigger recreation.
> * Modify only parameters that support **in-place updates**.
> * If recreation is unavoidable, create a **new resource**, migrate data, and remove the old one.

<br>

#### A Terraform state file became corrupted due to an unexpected system failure. How do you recover it? <a href="#id-54-a-terraform-state-file-became-corrupted-due-to-an-unexpected-system-failure-how-do-you-recover-it" id="id-54-a-terraform-state-file-became-corrupted-due-to-an-unexpected-system-failure-how-do-you-recover-it"></a>

**Solution:**

> * **State files are critical to Terraform’s functionality**, but they can be recovered if you have stored them remotely (e.g., in an S3 bucket with versioning).
> * **Recovery Steps**:
>   1. If you have **remote state storage** (e.g., AWS S3 with versioning enabled), simply retrieve the last working state version from the remote storage.
>   2. If you're using **local state**, but the state file is lost or corrupted, you may need to manually reconstruct the state file using **`terraform import`** to bring the resources back under management.
>   3. If no state file exists, you will need to recreate the infrastructure manually or re-import it into Terraform, making sure the resources are properly described in `.tf` files.
> * **Best Practice**: Use **remote state storage** (e.g., S3, Azure Blob Storage) and enable **versioning** to avoid state loss.

#### Can You Tell the Difference Between CMD and ENTRYPOINT? <a href="#id-15-can-you-tell-the-difference-between-cmd-and-entrypoint" id="id-15-can-you-tell-the-difference-between-cmd-and-entrypoint"></a>

**CMD vs ENTRYPOINT**

* **CMD** is used for setting default commands and arguments that will be executed at the start of runtime of the containers. It is oftenly overridden by providing command-line arguments during container startup.
* **ENTRYPOINT** configures a container to run as an executable, defining the command that has to be executed when the container starts. It is more strict than CMD and is oftenly used when the container should have to behave like an executable.

<br>

#### How Do You Debug Issues in a Docker Container? <a href="#id-43-how-do-you-debug-issues-in-a-docker-container" id="id-43-how-do-you-debug-issues-in-a-docker-container"></a>

Debugging techniques will provide a comprehensive approach for troubleshoot and to the resolve issues within Docker containers. Depending on the nature of the problem on following these guided commands you can understands the details of the container's behavior.

* **Container Logs:** On running this **\`docker logs \<container\_id>\`** command you can view the standard output and error logs.

```
docker logs <container_id>
```

* **Interactive Shell:** Helps in accessing the interactive shell inside the container for detailing.

```
docker exec -it <container_id> /bin/bash
```

* **Inspect Container Details:** helps in retrieving the detailed information about the container.

```
docker inspect <container_id>
```

* **Process Listing:** Provide the list of running processes inside the container.

```
docker exec -it <container_id> ps aux
```

* **Network Troubleshooting:** Check network connectivity of the container through the hostname

```
docker exec -it <container_id> ping <hostname>
```

* **Resource Utilization:** Helps in monitoring the CPU and memory usage.

```
docker stats <container_id>
```



How Will You Monitor Docker in Production?

For monitoring the docker in production environment, generally utilize tools like Docker Stats, cAdvisor, and the [Prometheus](https://www.geeksforgeeks.org/devops/working-with-prometheus-and-grafana-using-helm/) for real-time insights retriving for container performance. Implementation of centralized logging with solutions such as [ELK Stack ](https://www.geeksforgeeks.org/software-engineering/what-is-elastic-stack-and-elasticsearch/)or [Splunk](https://www.geeksforgeeks.org/cloud-computing/difference-between-hadoop-and-splunk/) to track container logs are used in common.

Additionally, consideration of using container orchestration platforms like [Kubernetes](https://www.geeksforgeeks.org/devops/introduction-to-kubernetes-k8s/) or Docker Swarm, which offer better built-in monitoring and scaling capabilities. Regularly review metrics such as [CPU](https://www.geeksforgeeks.org/operating-systems/cpu-scheduling-in-operating-systems/), memory usage, and network activity to ensure optimal performance and address potential issues promptly.

\
How does Kubernetes handle container scaling?

To automatically scale the workload to match demand, a [**Horizontal Pod Autoscaling**](https://www.geeksforgeeks.org/devops/how-to-use-kubernetes-horizontal-pod-autoscaler/) in Kubernetes updates a workload resource (such a deployment or stateful set). The Horizontal Pod Autoscaler (HPA) automatically scales the number of Pod replicas in a Deployment, ReplicaSet, or StatefulSet based on observed metrics, such as CPU utilization or custom metrics. It increases the number of Pods to handle increased load and decreases them when the load subsides, optimizing resource usage.

```yaml
apiVersion: autoscaling/v2beta2
kind: HorizontalPodAutoscaler
metadata:
  name: my-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment  # or StatefulSet, or ReplicaSet, depending on your workload
    name: my-deployment
  minReplicas: 3
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
```

#### **What are Liveness, Readiness, and Startup Probes in Kubernetes** <a href="#id-10what-are-liveness-readiness-and-startup-probes-in-kubernetes" id="id-10what-are-liveness-readiness-and-startup-probes-in-kubernetes"></a>

**Probes** are health checks performed by the **Kubelet** to monitor container status and ensure application reliability. Each probe serves a distinct purpose in managing Pod lifecycle:

Liveness Probe

* Checks if the container is still running.
* If it fails, the container is killed and restarted.
* Useful for detecting deadlocks or stalled processes.

Readiness Probe

* Checks if the container is ready to serve traffic.
* If it fails, the Pod is removed from Service endpoints.
* Ideal for handling temporary unavailability, like during startup or heavy processing.

Startup Probe

* Verifies if the application has successfully started.
* Temporarily disables liveness and readiness probes until it passes.
* Crucial for slow-starting apps, preventing premature restarts.



#### **What are Persistent Volumes (PVs) and PersistentVolumeClaims (PVCs)?** <a href="#id-19-what-is-a-persistent-volume-pv-in-kubernetes" id="id-19-what-is-a-persistent-volume-pv-in-kubernetes"></a>

This is a two-part abstraction for managing storage in a cluster.

* **PersistentVolume (PV):** A piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using a StorageClass. It is a cluster-level resource, like a node.
* **PersistentVolumeClaim (PVC):** A request for storage by a user or application. It is similar to a Pod requesting CPU or memory. A PVC consumes a PV resource and must exist in the same namespace as the Pod that uses it.

\
**How do you troubleshoot a Pod in a CrashLoopBackOff state?**

A Pod in a CrashLoopBackOff state means its container is repeatedly crashing and restarting. To troubleshoot:

* Describe the Pod using to check the container’s last state and exit code. Exit code usually indicates an application error, while suggests it was killed due to exceeding memory limits (OOMKilled).
* Check logs with to view the output from the previous container instance. This often reveals the root cause, such as missing files, misconfigurations, or runtime errors.
* Verify configuration by inspecting environment variables, ConfigMaps, Secrets, and command-line arguments. Incorrect values or missing dependencies can cause startup failures.
* Inspect probes especially liveness probes. Misconfigured probes can cause healthy containers to be restarted unnecessarily, leading to a crash loop.

<br>
