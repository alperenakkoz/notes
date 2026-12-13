# ReplicaSets

Source: [Kubernetes Docs — ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

A **ReplicaSet** maintains a stable set of identical replica Pods running at any given time to **guarantee availability**.

## When to Use a ReplicaSet

Prefer **Deployments** over standalone ReplicaSets—Deployments manage ReplicaSets automatically and provide declarative rolling updates and rollbacks. Use a ReplicaSet directly only if you need custom update orchestration or no updates at all.

> **Info:** ReplicaSets use `apiVersion: apps/v1` (unlike Pods, which use `v1`).

## Common Commands

```bash
# Scale a ReplicaSet (see: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/)
kubectl scale --replicas=2 rs/foo

# Delete a ReplicaSet (rs = ReplicaSet)
kubectl delete rs <rs-name>

# List all ReplicaSets
kubectl get rs
```

## Manifest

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
