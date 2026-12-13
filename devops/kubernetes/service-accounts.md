# Service Accounts

Source: [Kubernetes Docs — Service Accounts](https://kubernetes.io/docs/concepts/security/service-accounts/) | [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)

A **ServiceAccount** provides a **distinct identity** in a Kubernetes cluster for Pods, system components, or external workloads authenticating to the API server or identity-based security policies.

Key properties:
- **Namespaced**: Bound to a specific [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces); every namespace automatically gets a [`default` ServiceAccount](https://kubernetes.io/docs/concepts/security/service-accounts/#default-service-accounts).
- **Lightweight** and **portable**.
- Name must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).

## Common Use Cases

- Pods communicating with the Kubernetes API server.
- Pods authenticating to external services (e.g., cloud IAM workload identity).
- [Authenticating to a private image registry using an `imagePullSecret`](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account).
- External systems (such as CI/CD pipelines) authenticating to the cluster.
- Third-party security tools grouping Pods by ServiceAccount identity.

## Workflow

1. Create a `ServiceAccount` object via `kubectl` or a YAML manifest.
2. Grant permissions to it using [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).
3. Assign it to Pods via `spec.serviceAccountName`.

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
      image: nginx
```

> **Info:** By default, a ServiceAccount token is mounted at `/var/run/secrets/kubernetes.io/serviceaccount/token`. Set `automountServiceAccountToken: false` on the ServiceAccount or Pod to disable automatic mounting when API access isn't needed.

## Checking Permissions

```bash
# See: https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/
kubectl auth can-i create pods --all-namespaces
```
