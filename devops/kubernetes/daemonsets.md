# DaemonSets

Source: [Kubernetes Docs — DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)

A **DaemonSet** ensures that all (or a selected subset of) nodes run a copy of a Pod—typically to provide **node-local services**. As nodes join the cluster, Pods are added to them; as nodes are removed, those Pods are garbage collected. Deleting a DaemonSet cleans up all Pods it created.

## Common Use Cases

- Running a cluster storage daemon on every node
- Running a log collection daemon on every node
- Running a node monitoring daemon on every node

## Alternatives to DaemonSets

- **Init scripts**: Running daemons via a DaemonSet is generally preferred because:
  1. Logs and metrics are monitored and managed the same way as applications.
  2. You use the same tooling and configuration model (Pod templates, `kubectl`).
  3. Containers with resource limits isolate daemons from application containers.
- **Bare Pods**: Can target a specific node directly, but unlike a DaemonSet, terminated or deleted Pods are not automatically replaced.
- **Static Pods**: Managed directly by the `kubelet` without depending on the API server (useful for cluster bootstrapping), so they cannot be managed with `kubectl` or Kubernetes API clients.
- **Deployments**: Both Deployments and DaemonSets manage long-running Pods. Use a **DaemonSet** when a Pod must run on every (or specific) node to provide node-level functionality; use a [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) for stateless application workloads.

Related: [Taints and Tolerations | Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
