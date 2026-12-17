# Namespaces

Source: [Kubernetes Docs — Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

**Namespaces** isolate groups of resources within a single Kubernetes cluster. Resource names must be unique within a namespace, but not across namespaces.

- Applies only to **namespaced objects** (e.g., Deployments, Services, Pods, ConfigMaps, Secrets), not **cluster-wide objects** (e.g., Nodes, PersistentVolumes, StorageClasses, ClusterRoles).
- Namespaces cannot be nested, and each namespaced resource belongs to exactly one namespace.
- Deleting a namespace deletes all namespaced resources inside it.

## When to Use Multiple Namespaces

- Small clusters with a few users typically do not need multiple namespaces.
- Use namespaces to divide cluster resources across teams, tenants, or environments—combining them with [RBAC](./rbac.md), [NetworkPolicies](https://kubernetes.io/docs/concepts/services-networking/network-policies/), and [ResourceQuotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/).
- Use [labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) rather than separate namespaces to distinguish versions of the same software.

## Initial Namespaces

| Namespace | Purpose |
| --- | --- |
| **`default`** | Default namespace for objects created without an explicit namespace. |
| **`kube-system`** | Reserved for objects created and managed by the Kubernetes system. |
| **`kube-public`** | Readable by *all* clients (including unauthenticated ones); reserved by convention for publicly readable cluster info. |
| **`kube-node-lease`** | Holds [Lease](https://kubernetes.io/docs/concepts/architecture/leases/) objects for node [heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats), allowing the control plane to detect node failures efficiently. |

> **Note:** Avoid creating namespaces prefixed with `kube-`, as that prefix is reserved for Kubernetes system namespaces.

## Cross-Namespace DNS

Services in another namespace are reachable via their fully qualified cluster DNS name:

```text
<service-name>.<namespace>.svc.cluster.local
```

## Common Commands

```bash
# List all namespaces
kubectl get namespaces

# Check which API resources are namespaced vs. cluster-scoped
kubectl api-resources --namespaced=true
kubectl api-resources --namespaced=false

# Create and inspect a namespace
kubectl create namespace <name>
kubectl describe namespace <name>

# Run or list resources in a specific namespace
kubectl run nginx --image=nginx:1.27 --namespace=<namespace>
kubectl get pods -n <namespace>
```

### Setting the Default Namespace in `kubectl` Context

```bash
kubectl config set-context --current --namespace=<namespace>

# Verify the active namespace
kubectl config view --minify --output 'jsonpath={..namespace}'; echo
```
