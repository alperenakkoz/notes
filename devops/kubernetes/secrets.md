# Secrets

Source: [Kubernetes Docs — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) | [Good Practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

A **Secret** (`v1`) stores small amounts of sensitive data (passwords, tokens, TLS keys) so confidential data is kept out of application code and container images. Secrets are similar to [ConfigMaps](./configmaps.md), but intended for confidential data (max size **1 MiB**).

> **Warning:** By default, Secrets are stored **unencrypted (base64-encoded, not encrypted)** in `etcd`. Anyone authorized to create a Pod (or Deployment) in a namespace can read any Secret in that namespace.

## Recommended Hardening Steps

1. [Enable Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets in `etcd` (ideally with KMS v2).
2. [Configure least-privilege RBAC rules](./rbac.md) for Secret access (`get`, `list`, `watch`).
3. Restrict Secret access to only the containers that need it, and set `immutable: true` when values do not change.
4. Consider external secret managers with [Secrets Store CSI Driver](https://secrets-store-csi-driver.sigs.k8s.io/) or [External Secrets Operator](https://external-secrets.io/) (Vault, AWS/GCP/Azure Secret Manager).

## Secret Types

| Type | Purpose |
| --- | --- |
| **`Opaque`** *(default)* | Arbitrary user-defined key-value data. |
| **`kubernetes.io/tls`** | TLS certificate (`tls.crt`) and private key (`tls.key`). |
| **`kubernetes.io/dockerconfigjson`** | Serialized `~/.docker/config.json` for private container registries (`imagePullSecrets`). |
| **`kubernetes.io/basic-auth`** | Basic authentication credentials (`username`, `password`). |
| **`kubernetes.io/ssh-auth`** | SSH private key (`ssh-privatekey`). |
| **`kubernetes.io/service-account-token`** | Long-lived ServiceAccount token *(legacy—no longer auto-created since K8s 1.24; prefer projected tokens via `TokenRequest`)*. |
| **`bootstrap.kubernetes.io/token`** | Node bootstrap token data. |
| **`kubernetes.io/dockercfg`** | Legacy serialized `~/.dockercfg` file. |

You can also define custom types using a domain prefix (e.g., `cloud-hosting.example.net/cloud-api-credentials`).

## Manifest Examples

You can populate a Secret with either `data` (base64-encoded) or `stringData` (write-only convenience field for plaintext that Kubernetes automatically base64-encodes when stored):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
immutable: true
data:
  username: YWRtaW4=         # base64-encoded "admin" (echo -n "admin" | base64)
  password: MWYyZDFlMmU2N2Rm # base64-encoded value
```

### Mounting a Secret as a Volume in a Pod

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dotfile-secret
stringData:
  .secret-file: "secret-value"
---
apiVersion: v1
kind: Pod
metadata:
  name: secret-dotfiles-pod
spec:
  volumes:
    - name: secret-volume
      secret:
        secretName: dotfile-secret
  containers:
    - name: dotfile-test-container
      image: busybox:1.36
      command: ["ls", "-la", "/etc/secret-volume"]
      volumeMounts:
        - name: secret-volume
          readOnly: true
          mountPath: "/etc/secret-volume"
```

## Common Commands

```bash
# Encode a value without a trailing newline (-n)
echo -n "admin" | base64

# Create an Opaque Secret
kubectl create secret generic my-secret --from-literal=key1=value1 --from-literal=key2=value2

# Create a TLS Secret
kubectl create secret tls my-tls --cert=tls.crt --key=tls.key

# Decode a Secret key
kubectl get secret my-secret -o jsonpath="{.data.key1}" | base64 -d; echo
```
