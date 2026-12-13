# Namespaces

Source: [Kubernetes Docs — Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

**Namespaces** isolate groups of resources within a single Kubernetes cluster. Resource names must be unique within a namespace, but not across namespaces.

- Applies only to **namespaced objects** (e.g., Deployments, Services, Pods), not **cluster-wide objects** (e.g., StorageClasses, Nodes, PersistentVolumes).
- Namespaces cannot be nested, and each namespaced resource belongs to exactly one namespace.

## When to Use Multiple Namespaces

- Small clusters with a few users typically do not need multiple namespaces.
- Use namespaces to divide cluster resources across teams or environments (e.g., with [ResourceQuotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)).
- Use [labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels) rather than separate namespaces to distinguish versions of the same software.

## Initial Namespaces

- **`default`**: Default namespace for objects with no other namespace specified.
- **`kube-node-lease`**: Holds [Lease](https://kubernetes.io/docs/concepts/architecture/leases/) objects for node [heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats), allowing the control plane to detect node failures.
- **`kube-public`**: Readable by *all* clients (including unauthenticated ones), reserved by convention for publicly readable cluster info.
- **`kube-system`**: Namespace for objects created by the Kubernetes system.

> **Info:** Avoid creating namespaces prefixed with `kube-`, as that prefix is reserved for Kubernetes system namespaces.

## Common Commands

```bash
# List all namespaces
kubectl get namespaces

# Run or list resources in a specific namespace
kubectl run nginx --image=nginx --namespace=<namespace>
kubectl get pods --namespace=<namespace>

# Create a namespace
kubectl create namespace <name>

# Inspect a namespace
kubectl describe namespace <name>
```

## Setting the Default Namespace in Context

```bash
kubectl config set-context --current --namespace=<namespace>

# Verify the active namespace
kubectl config view --minify | grep namespace:
```
