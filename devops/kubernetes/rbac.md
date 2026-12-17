# RBAC

Source: [Kubernetes Docs — Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

**Role-Based Access Control (RBAC)** regulates access to cluster resources based on the roles of users, groups, or [ServiceAccounts](./service-accounts.md). It uses the `rbac.authorization.k8s.io/v1` [API group](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-groups-and-versioning) to manage authorization policies dynamically via the Kubernetes API.

All RBAC rules are **purely additive**—there are no "deny" rules.

## The Four RBAC Objects

| Object | Scope | Purpose |
| --- | --- | --- |
| **`Role`** | Namespaced | Defines permissions for resources within a single namespace. |
| **`ClusterRole`** | Cluster-wide | Defines permissions for cluster-scoped resources (e.g., Nodes, PVs), non-resource URLs (e.g., `/healthz`), or namespaced resources reusable across namespaces. |
| **`RoleBinding`** | Namespaced | Grants a `Role` (same namespace) or `ClusterRole` (scoped to this namespace) to subjects. |
| **`ClusterRoleBinding`** | Cluster-wide | Grants a `ClusterRole` to subjects across the entire cluster (all namespaces). |

**Subjects** in a binding can be:
- `User` (authenticated human or external identity, case-sensitive)
- `Group` (group of users, e.g., from OIDC/client certs)
- `ServiceAccount` (namespaced workload identity, e.g., `system:serviceaccount:<ns>:<name>`)

## Enabling RBAC

RBAC is enabled by default on almost all modern clusters. On `kube-apiserver`, it is configured via `--authorization-config` (structured authorization config):

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  - type: RBAC
```

Or via `--authorization-mode=Node,RBAC`.

## `Role` and `ClusterRole` Examples

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
  - apiGroups: [""] # "" indicates the core API group
    resources: ["pods"]
    verbs: ["get", "watch", "list"]
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  # "namespace" omitted since ClusterRoles are cluster-scoped
  name: secret-reader
rules:
  - apiGroups: [""]
    resources: ["secrets"]
    verbs: ["get", "watch", "list"]
```

## `RoleBinding` and `ClusterRoleBinding` Examples

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
  - kind: User
    name: jane # Case-sensitive
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role # Must be Role or ClusterRole
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: read-secrets-global
subjects:
  - kind: Group
    name: manager # Case-sensitive
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

> **Note:** `roleRef` is immutable after creation. To change it, delete and recreate the binding, or use `kubectl auth reconcile`, which handles recreation automatically.

## Common Commands

```bash
# Create a Role and RoleBinding imperatively
kubectl create role pod-reader --verb=get,list,watch --resource=pods -n default
kubectl create rolebinding read-pods --clusterrole=view --serviceaccount=default:my-sa -n default

# Check whether you or a ServiceAccount have permission to perform an action
kubectl auth can-i get pods -n default
kubectl auth can-i list secrets --as=system:serviceaccount:default:my-sa -n default

# Reconcile RBAC manifests safely
kubectl auth reconcile -f rbac.yaml --remove-extra-subjects --remove-extra-permissions
```
