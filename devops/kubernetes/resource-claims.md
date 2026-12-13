# Resource Requests and Limits

Source: [Kubernetes Docs — Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

- **Requests**: Used by [`kube-scheduler`](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/) to choose a node with sufficient capacity, and reserved by [`kubelet`](https://kubernetes.io/docs/reference/generated/kubelet) for the container. If the node has spare capacity, a container may burst above its request.
- **Limits**: Enforced by the `kubelet`, [container runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes), and Linux kernel (`cgroups`):
  - **CPU limit**: Hard ceiling enforced via CPU throttling.
  - **Memory limit**: Hard ceiling—if a container exceeds its memory limit, the kernel OOM-kills a process inside it (`OOMKilled`). Containers exceeding their *request* (but below their limit) may also be evicted or OOM-killed under node memory pressure.

## Example Manifest

> **Info:** Pod-level `spec.resources` (shown below) is supported in Kubernetes 1.32+ (alpha) / 1.34+ (beta). Standard container-level `resources` work in all versions.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-resources-demo
  namespace: pod-resources-example
spec:
  resources:
    limits:
      cpu: "1"
      memory: "200Mi"
    requests:
      cpu: "1"
      memory: "100Mi"
  containers:
    - name: pod-resources-demo-ctr-1
      image: nginx
      resources:
        limits:
          cpu: "0.5"
          memory: "100Mi"
        requests:
          cpu: "0.5"
          memory: "50Mi"
    - name: pod-resources-demo-ctr-2
      image: fedora
      command:
        - sleep
        - inf
```

