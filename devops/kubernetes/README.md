# Kubernetes

Summary notes based on the [Official Kubernetes Documentation](https://kubernetes.io/docs/concepts/overview/).

## Why Kubernetes?

- **Service discovery and load balancing**
- **Storage orchestration**
- **Automated rollouts and rollbacks**
- **Automatic bin packing**: Schedules containers onto nodes based on declared CPU and memory (RAM) requirements.
- **Self-healing**: Restarts failed containers, replaces Pods, and kills containers that fail health checks.
- **Secret and configuration management**
- **Batch execution**: Manages batch and CI workloads, replacing failed containers as needed.
- **Horizontal scaling**
- **IPv4/IPv6 dual-stack**
- **Designed for extensibility**

Related: [What Kubernetes is not](https://kubernetes.io/docs/concepts/overview/#what-kubernetes-is-not) | [Minikube](https://minikube.sigs.k8s.io/docs/start/) (for running Kubernetes locally)

## Kubernetes Components

Each machine in a cluster is a **node** (physical or virtual). A cluster consists of a **control plane** and one or more **worker nodes** that run **Pods** (which host containers).

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*FpVqckHCG7BUX6bRYNojwg.png" alt="" height="326" width="700"><figcaption><p><a href="https://kubernetes.io/docs/concepts/overview/components/">Kubernetes Components | Kubernetes</a></p></figcaption></figure>

### Control Plane Components

- [**`kube-apiserver`**](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver): Core component that exposes the Kubernetes HTTP API.
- [**`etcd`**](https://kubernetes.io/docs/concepts/architecture/#etcd): Consistent, highly available key-value store backing all cluster data.
- [**`kube-scheduler`**](https://kubernetes.io/docs/concepts/architecture/#kube-scheduler): Watches for unassigned Pods and schedules them onto suitable nodes.
- [**`kube-controller-manager`**](https://kubernetes.io/docs/concepts/architecture/#kube-controller-manager): Runs [controllers](https://kubernetes.io/docs/concepts/architecture/controller/) (non-terminating reconciliation loops that regulate cluster state).
- [**`cloud-controller-manager`**](https://kubernetes.io/docs/concepts/architecture/#cloud-controller-manager) *(optional)*: Integrates the cluster with the underlying cloud provider's API.

### Node Components

- [**`kubelet`**](https://kubernetes.io/docs/concepts/architecture/#kubelet): Agent running on each node that ensures containers described in PodSpecs are running and healthy.
- [**`kube-proxy`**](https://kubernetes.io/docs/concepts/architecture/#kube-proxy) *(optional)*: Maintains network rules on nodes to implement [Services](https://kubernetes.io/docs/concepts/services-networking/service/).
- [**Container runtime**](https://kubernetes.io/docs/concepts/architecture/#container-runtime): Software responsible for running containers (e.g., `containerd`, `CRI-O`).

## Kubernetes API

Source: [The Kubernetes API](https://kubernetes.io/docs/concepts/overview/kubernetes-api/) | [API Versioning](https://kubernetes.io/docs/reference/using-api/#api-versioning)

The API server and its HTTP API form the core of the Kubernetes control plane. Users, cluster components, and external tools all query and manipulate object state through the API server.

## Useful `kubectl` Commands

```bash
kubectl get nodes -o wide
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
kubectl wait --for=condition=Ready pod/busybox1
```
