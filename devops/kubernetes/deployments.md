# Deployments

Source: [Kubernetes Docs — Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

A **Deployment** provides *declarative updates* for [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) and [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/), typically for stateless application workloads.

You declare a *desired state* in a Deployment, and the Deployment [controller](https://kubernetes.io/docs/concepts/architecture/controller/) transitions the actual state to the desired state at a controlled rate.

> **Info:** Deployments use `apiVersion: apps/v1` (unlike Pods, which use `v1`) and support rollout strategies via `.spec.strategy`.

## Common Use Cases

- [Create a Deployment to roll out a ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment)
- [Declare a new state for Pods (rolling updates)](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
- [Roll back to an earlier Deployment revision](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
- [Scale up a Deployment to handle more load](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#scaling-a-deployment)
- [Clean up older ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#clean-up-policy)

## Imperative Commands

```bash
# Create a Deployment
kubectl create deployment my-deployment --image=nginx --replicas=2
kubectl create deployment my-deployment --image=nginx --replicas=4 --dry-run=client -o yaml > output.yaml

# Describe a Deployment
kubectl describe deployment my-deployment

# List all Deployments across all namespaces
kubectl get deployments -A

# Update container image
kubectl set image deployment/my-deployment nginx=nginx:1.16.1

# Scale a Deployment
kubectl scale deployment/my-deployment --replicas=10

# Remove a Deployment
kubectl delete deployment my-deployment
```

## [Rollout Strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy)

`.spec.strategy.type` specifies how old Pods are replaced by new ones:

- **`RollingUpdate`** *(default)*: Incrementally replaces Pods. Controlled with `maxUnavailable` and `maxSurge`.
- **`Recreate`**: Terminates all existing Pods before creating new ones.
