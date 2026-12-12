# Resource Claims

[Resource Management for Pods and Containers | Kubernetes](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)

When you specify the resource _request_ for containers in a Pod, the [kube-scheduler](https://kubernetes.io/docs/reference/command-line-tools-reference/kube-scheduler/) uses this information to decide which node to place the Pod on. When you specify a resource _limit_ for a container, the [kubelet](https://kubernetes.io/docs/reference/generated/kubelet) enforces those limits so that the running container is not allowed to use more of that resource than the limit you set. The kubelet also reserves at least the _request_ amount of that system resource specifically for that container to use.

If the node where a Pod is running has enough of a resource available, it’s possible (and allowed) for a container to use more resource than its `request` for that resource specifies.

Limits are a different story. Both `cpu` and `memory` limits are applied by the kubelet (and [container runtime](https://kubernetes.io/docs/setup/production-environment/container-runtimes)), are ultimately enforced by the kernel. A `cpu` limit is a **hard limit** the kernel enforces. When a container uses more than its `memory` limit, the kernel may terminate it. However, terminations only happen when the kernel detects memory pressure.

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

