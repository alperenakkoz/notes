# RBAC

Source: [Kubernetes Docs — Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

**Role-Based Access Control (RBAC)** regulates access to cluster resources based on the roles of users, groups, or ServiceAccounts. It uses the `rbac.authorization.k8s.io` [API group](https://kubernetes.io/docs/concepts/overview/kubernetes-api/#api-groups-and-versioning) to manage authorization policies dynamically via the Kubernetes API.

## Enabling RBAC

Start the [API server](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver) with `--authorization-config` referencing a config that includes `RBAC`:

```yaml
apiVersion: apiserver.config.k8s.io/v1
kind: AuthorizationConfiguration
authorizers:
  - type: RBAC
```

Or pass `--authorization-mode`:

```bash
kube-apiserver --authorization-mode=...,RBAC
```

RBAC declares four object kinds: **`Role`**, **`ClusterRole`**, **`RoleBinding`**, and **`ClusterRoleBinding`**.

## `Role` and `ClusterRole`

Both define sets of **purely additive** permission rules (there are no "deny" rules). Names must be valid [path segment names](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#path-segment-names).

- **`Role`**: Always scoped to a single [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces).
- **`ClusterRole`**: Non-namespaced (cluster-scoped). Can grant permissions on:
  1. Namespaced resources within individual namespace(s) (via `RoleBinding`)
  2. Namespaced resources across all namespaces (via `ClusterRoleBinding`)
  3. Cluster-scoped resources (e.g., Nodes, PersistentVolumes)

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

## `RoleBinding` and `ClusterRoleBinding`

A binding grants permissions defined in a role to one or more **subjects** (users, groups, or ServiceAccounts):

- **`RoleBinding`**: Grants permissions within a single namespace. Can reference a `Role` in the same namespace or a `ClusterRole` (scoped to the binding's namespace).
- **`ClusterRoleBinding`**: Grants permissions cluster-wide across all namespaces.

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

> **Info:** `roleRef` is immutable after creation. To change it, delete and recreate the binding, or use `kubectl auth reconcile`, which handles recreation automatically.

## Common Commands

```bash
kubectl create role <role-name> --verb=get,list,watch --resource=pod --resource-name=abc
kubectl create rolebinding <binding-name> --clusterrole=<role-name> --serviceaccount=<sa-ns>:<sa-name> --namespace=<target-ns>
kubectl auth reconcile -f file.yaml --remove-extra-subjects --remove-extra-permissions
```
