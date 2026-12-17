# ReplicaSets

Source: [Kubernetes Docs — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

A **ReplicaSet** (`apps/v1`) maintains a stable set of identical replica Pods running at any given time to **guarantee availability** for stateless workloads.

> **Note:** ReplicaSets use `apiVersion: apps/v1` (unlike Pods, which use `v1`).

## ReplicaSet vs. Deployment

| Aspect | ReplicaSet | Deployment |
| --- | --- | --- |
| **Pod count & self-healing** | Ensures `spec.replicas` matching Pods stay running. | Delegates Pod count management to ReplicaSets. |
| **Rolling updates & rollbacks** | Not built-in (updating `.spec.template` only affects newly created Pods). | Built-in declarative `RollingUpdate` / `Recreate` strategies and revision history. |
| **Recommended usage** | Rarely used directly—only for custom update orchestration or static workloads. | Default choice for stateless applications. |

## Key Fields

- **`.spec.replicas`**: Desired number of identical Pods (defaults to `1`).
- **`.spec.selector`**: Label selector (`matchLabels` / `matchExpressions`) used to identify which Pods the ReplicaSet owns. Must match `.spec.template.metadata.labels`.
- **`.spec.template`**: Pod template used to create new Pods when the current count drops below `replicas`.

## Manifest Example

```yaml
# Source: https://raw.githubusercontent.com/kubernetes/website/main/content/en/examples/controllers/frontend.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
        - name: php-redis
          image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
```

## Common Commands

```bash
# List ReplicaSets (rs = ReplicaSet)
kubectl get rs

# Scale a ReplicaSet
kubectl scale --replicas=2 rs/frontend

# Delete a ReplicaSet (and its managed Pods)
kubectl delete rs frontend

# Delete a ReplicaSet while leaving its Pods running (orphan)
kubectl delete rs frontend --cascade=orphan
```
