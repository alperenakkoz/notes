# Service Accounts

Source: [Kubernetes Docs — Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) | [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)

A **ServiceAccount** (`v1`) provides a **distinct, non-human identity** in a Kubernetes cluster for Pods, system components, or external workloads authenticating to the API server or cloud IAM systems.

## Key Properties

- **Namespaced**: Bound to a specific [namespace](./namespaces.md); every namespace automatically gets a [`default` ServiceAccount](https://kubernetes.io/docs/concepts/security/service-accounts/#default-service-accounts).
- **Username format** (used in [RBAC](./rbac.md)): `system:serviceaccount:<namespace>:<serviceaccount-name>`.
- **Lightweight** and **portable**; name must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).

## Common Use Cases

- Pods authenticating to the Kubernetes API server.
- Pods authenticating to external services via OIDC / cloud workload identity (AWS IRSA / EKS Pod Identity, GCP Workload Identity, Azure Workload Identity).
- [Pulling images from private registries via `imagePullSecrets`](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account).
- External CI/CD pipelines authenticating to the cluster with short-lived tokens.
- Security/policy engines grouping Pods by ServiceAccount identity.

## ServiceAccount Tokens (`TokenRequest` API)

> **Note:** Since **Kubernetes 1.24**, Kubernetes no longer automatically creates long-lived, non-expiring `Secret` objects for ServiceAccounts. Instead, tokens are **time-bound, audience-bound, and automatically rotated** via the `TokenRequest` API.

| Mechanism | Scope / Lifetime | Recommended Usage |
| --- | --- | --- |
| **Projected ServiceAccount Token** *(default for Pods)* | Short-lived (typically 1 hour), auto-rotated by `kubelet`, bound to the Pod's lifecycle. Mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. | Pods accessing the Kubernetes API or external OIDC services. |
| **`kubectl create token`** (`TokenRequest` API) | Short-lived, configurable `--duration` and `--audience`. | Ad-hoc testing or short-lived CI/CD authentication. |
| **Manual Secret (`kubernetes.io/service-account-token`)** | Non-expiring static token stored in `etcd`. | Legacy/exceptional use only; avoid whenever possible. |

> **Tip:** Set `automountServiceAccountToken: false` on the ServiceAccount (or Pod) whenever a workload does not need Kubernetes API access.

## Manifest Example

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: build-robot
automountServiceAccountToken: false
---
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: build-robot
  automountServiceAccountToken: false
  containers:
    - name: app
      image: nginx:1.27
```

## Common Commands

```bash
# Create a ServiceAccount
kubectl create serviceaccount build-robot -n default

# Request a short-lived token via the TokenRequest API
kubectl create token build-robot --duration=1h

# Request a token scoped to a custom audience (e.g., external OIDC service)
kubectl create token build-robot --audience=https://vault.example.com

# Check permissions for a specific ServiceAccount
kubectl auth can-i create pods --as=system:serviceaccount:default:build-robot -n default
```
