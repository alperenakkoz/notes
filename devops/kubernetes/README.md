# Kubernetes

Summary notes based on the [Official Kubernetes Documentation](https://kubernetes.io/docs/concepts/overview/).

**Kubernetes (K8s)** is an open-source container orchestration platform for automating deployment, scaling, and management of containerized applications.

## Why Kubernetes?

- **Service discovery and load balancing**: Exposes containers via DNS names or IP addresses and balances network traffic across them.
- **Storage orchestration**: Automatically mounts local, cloud, or network storage systems via CSI drivers.
- **Automated rollouts and rollbacks**: Transitions workloads to a declared desired state at a controlled rate.
- **Automatic bin packing**: Schedules containers onto nodes based on declared CPU, memory, and device requirements.
- **Self-healing**: Restarts failed containers, replaces Pods, and terminates containers that fail health probes.
- **Secret and configuration management**: Injects configuration and sensitive data without rebuilding container images.
- **Batch execution**: Manages one-off and scheduled batch workloads (`Job`, `CronJob`).
- **Horizontal & vertical scaling**: Scales workloads manually, via HPA/VPA, or with in-place Pod resizing.
- **IPv4/IPv6 dual-stack** and **designed for extensibility** (CRDs, Operators, Gateway API, DRA).

> **Tip:** For local Kubernetes clusters, consider [kind](https://kind.sigs.k8s.io/), [k3d](https://k3d.io/), or [Minikube](https://minikube.sigs.k8s.io/docs/start/). See also [What Kubernetes is not](https://kubernetes.io/docs/concepts/overview/#what-kubernetes-is-not).

## Kubernetes Components

Each machine in a cluster is a **node** (physical or virtual). A cluster consists of a **control plane** and one or more **worker nodes** that run **Pods** (which host containers).

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*FpVqckHCG7BUX6bRYNojwg.png" alt="Kubernetes cluster architecture showing control plane and worker node components" height="326" width="700"><figcaption><p><a href="https://kubernetes.io/docs/concepts/overview/components/">Kubernetes Components | Kubernetes</a></p></figcaption></figure>

### Control Plane Components

| Component | Role |
| --- | --- |
| [**`kube-apiserver`**](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver) | Core front end that exposes the Kubernetes HTTP API and validates/persists cluster state. |
| [**`etcd`**](https://kubernetes.io/docs/concepts/architecture/#etcd) | Consistent, highly available key-value store backing all cluster data. |
| [**`kube-scheduler`**](https://kubernetes.io/docs/concepts/architecture/#kube-scheduler) | Watches for unassigned Pods and selects suitable nodes based on constraints and resources. |
| [**`kube-controller-manager`**](https://kubernetes.io/docs/concepts/architecture/#kube-controller-manager) | Runs [controllers](https://kubernetes.io/docs/concepts/architecture/controller/) (reconciliation loops that drive actual state toward desired state). |
| [**`cloud-controller-manager`**](https://kubernetes.io/docs/concepts/architecture/#cloud-controller-manager) *(optional)* | Links the cluster to the underlying cloud provider's API (load balancers, routes, nodes). |

### Node Components

| Component | Role |
| --- | --- |
| [**`kubelet`**](https://kubernetes.io/docs/concepts/architecture/#kubelet) | Agent on each node that ensures containers described in PodSpecs are running and healthy. |
| [**`kube-proxy`**](https://kubernetes.io/docs/concepts/architecture/#kube-proxy) *(optional)* | Maintains network rules on nodes to implement [Services](https://kubernetes.io/docs/concepts/services-networking/service/) (can be replaced by eBPF-based CNIs like Cilium). |
| [**Container runtime**](https://kubernetes.io/docs/concepts/architecture/#container-runtime) | CRI-compliant software responsible for running containers (e.g., `containerd`, `CRI-O`). |

## Kubernetes API

Source: [The Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/) | [API Versioning](https://kubernetes.io/docs/reference/using-api/#api-versioning)

The API server and its HTTP REST API form the core of the Kubernetes control plane. Users (`kubectl`), cluster components, and external controllers all query and manipulate object state through the API server.

## Useful `kubectl` Commands

```bash
# Inspect nodes with IP addresses, OS, kernel, and container runtime
kubectl get nodes -o wide

# List all API resources supported by the cluster
kubectl api-resources

# Inspect resource fields and documentation directly from the API schema
kubectl explain pod.spec.containers
```

### [`kubectl port-forward`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)

```bash
# Forward local ports 5000 and 6000 to ports 5000 and 6000 in a Pod
kubectl port-forward pod/mypod 5000 6000

# Forward local ports 5000 and 6000 to a Pod selected by a Deployment
kubectl port-forward deployment/mydeployment 5000 6000

# Forward local port 8443 to the targetPort of the service's "https" port
kubectl port-forward service/myservice 8443:https

# Forward local port 8888 to port 5000 in the Pod
kubectl port-forward pod/mypod 8888:5000

# Listen on all interfaces (0.0.0.0) on port 8888
kubectl port-forward --address 0.0.0.0 pod/mypod 8888:5000

# Listen on localhost and a specific IP on port 8888
kubectl port-forward --address localhost,10.19.21.23 pod/mypod 8888:5000

# Listen on a random local port, forwarding to port 5000 in the Pod
kubectl port-forward pod/mypod :5000
```

### [`kubectl wait`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/)

```bash
# Wait for Pod "busybox1" to reach the Ready condition
kubectl wait --for=condition=Ready pod/busybox1 --timeout=60s
```
