# Deployments

Source: [Kubernetes Docs — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

A **Deployment** (`apps/v1`) provides *declarative updates* for [Pods](./pods.md) and [ReplicaSets](./replicasets.md), typically for stateless application workloads.

You declare a *desired state* in a Deployment, and the Deployment [controller](https://kubernetes.io/docs/concepts/architecture/controller/) transitions the actual state to the desired state at a controlled rate.

> **Note:** Deployments use `apiVersion: apps/v1` (unlike Pods, which use `v1`) and manage ReplicaSets automatically—you rarely create or edit ReplicaSets directly.

## Common Use Cases

- [Create a Deployment to roll out a ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment)
- [Declare a new state for Pods (rolling updates)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
- [Roll back to an earlier Deployment revision](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
- [Scale up or down to match load](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#scaling-a-deployment)
- [Clean up older ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#clean-up-policy) (`revisionHistoryLimit`, default `10`)

## Manifest Example

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-deployment
  labels:
    app: web
spec:
  replicas: 3
  revisionHistoryLimit: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1
      maxSurge: 1
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

## [Rollout Strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy)

`.spec.strategy.type` specifies how old Pods are replaced by new ones:

| Strategy | Behavior | Key Fields | Best For |
| --- | --- | --- | --- |
| **`RollingUpdate`** *(default)* | Incrementally replaces old Pods with new Pods without downtime. | `maxUnavailable`, `maxSurge` (defaults: `25%` each) | Stateless services requiring zero-downtime releases. |
| **`Recreate`** | Terminates all existing Pods before creating any new Pods. | None | Workloads that cannot run two versions simultaneously or share a `ReadWriteOnce` volume. |

## Common Commands

```bash
# Create a Deployment or generate starter YAML
kubectl create deployment my-deployment --image=nginx:1.27 --replicas=2
kubectl create deployment my-deployment --image=nginx:1.27 --replicas=4 --dry-run=client -o yaml > deployment.yaml

# List and inspect Deployments
kubectl get deployments -A
kubectl describe deployment my-deployment

# Update container image and watch rollout progress
kubectl set image deployment/my-deployment nginx=nginx:1.27-alpine
kubectl rollout status deployment/my-deployment

# View rollout history and roll back to a previous revision
kubectl rollout history deployment/my-deployment
kubectl rollout undo deployment/my-deployment

# Scale or delete a Deployment
kubectl scale deployment/my-deployment --replicas=5
kubectl delete deployment my-deployment
```
