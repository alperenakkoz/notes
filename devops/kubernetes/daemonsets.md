# DaemonSets

Source: [Kubernetes Docs — DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

A **DaemonSet** (`apps/v1`) ensures that all (or a selected subset of) nodes run a copy of a Pod—typically to provide **node-local services**. As nodes join the cluster, Pods are added to them; as nodes are removed, those Pods are garbage collected. Deleting a DaemonSet cleans up all Pods it created.

## Common Use Cases

- Running a cluster storage daemon on every node (e.g., Ceph, GlusterD, CSI node plugins)
- Running a log collection agent on every node (e.g., Fluent Bit, Vector, Promtail)
- Running a node monitoring or networking daemon on every node (e.g., Prometheus Node Exporter, CNI plugins)

## Targeting Nodes & Update Strategies

- **Node targeting**: Restrict which nodes run the DaemonSet using `.spec.template.spec.nodeSelector` or `.spec.template.spec.affinity.nodeAffinity`. Add `.spec.template.spec.tolerations` if the DaemonSet must also run on tainted nodes (such as control-plane nodes).
- **Update strategies** (`.spec.updateStrategy.type`):
  - **`RollingUpdate`** *(default)*: Replaces old Pods one node at a time (controlled by `maxUnavailable` and `maxSurge`).
  - **`OnDelete`**: New Pods are only created after you manually delete the old ones.

## Manifest Example

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: fluent-bit
  namespace: kube-system
  labels:
    app: fluent-bit
spec:
  selector:
    matchLabels:
      app: fluent-bit
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
  template:
    metadata:
      labels:
        app: fluent-bit
    spec:
      tolerations:
        # Allow running on control-plane nodes as well
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule
      containers:
        - name: fluent-bit
          image: cr.fluentbit.io/fluent/fluent-bit:3.2
          resources:
            requests:
              cpu: 100m
              memory: 128Mi
            limits:
              memory: 256Mi
```

## Alternatives to DaemonSets

| Option | Managed by K8s API? | Auto-Replaced on Failure? | When to Use |
| --- | --- | --- | --- |
| **DaemonSet** | Yes | Yes | Node-level agents, log collectors, monitoring, and CNI/CSI plugins. |
| **Deployment** | Yes | Yes | Stateless application workloads scaled by replica count rather than per-node. |
| **Static Pod** | No (`kubelet` only) | Yes (by `kubelet`) | Bootstrapping control-plane components (`kube-apiserver`, `etcd`) without depending on the API server. |
| **Bare Pod** | Yes | No | One-off debugging; never use for persistent daemons. |
| **Host Init Scripts** | No | By OS (`systemd`) | Low-level host services outside Kubernetes (`kubelet`, `containerd`). |

Related: [Taints and Tolerations | Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
