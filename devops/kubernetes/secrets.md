# Secrets

Source: [Kubernetes Docs — Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) | [Good Practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

A **Secret** stores small amounts of sensitive data (passwords, tokens, keys) so confidential data is kept out of application code and container images. Secrets are similar to [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/), but intended for confidential data.

> **Info:** By default, Secrets are stored **unencrypted (base64-encoded, not encrypted)** in `etcd`. Anyone authorized to create a Pod (or Deployment) in a namespace can read any Secret in that namespace.

Recommended hardening steps:
1. [Enable Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets.
2. [Configure least-privilege RBAC rules](https://kubernetes.io/docs/reference/access-authn-authz/authorization/) for Secret access.
3. Restrict Secret access to only the containers that need it.
4. [Consider external Secret store providers](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html#provider-for-the-secrets-store-csi-driver) (e.g., Vault, AWS/GCP/Azure Secret Manager).

## Common Uses

- [Set environment variables for a container](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#define-container-environment-variables-using-secret-data)
- [Provide credentials (SSH keys, passwords) to Pods](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#provide-prod-test-creds)
- [Pull container images from private registries](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/) (`imagePullSecrets`)
- Mount dotfiles in a Secret volume:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: dotfile-secret
data:
  .secret-file: dmFsdWUtMg0KDQo=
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
      image: registry.k8s.io/busybox
      command:
        - ls
        - "-l"
        - "/etc/secret-volume"
      volumeMounts:
        - name: secret-volume
          readOnly: true
          mountPath: "/etc/secret-volume"
```

## Secret Types

- `Opaque` *(default)*: Arbitrary user-defined key-value data.
- `kubernetes.io/service-account-token`: ServiceAccount token.
- `kubernetes.io/dockercfg`: Serialized `~/.dockercfg` file (legacy).
- `kubernetes.io/dockerconfigjson`: Serialized `~/.docker/config.json` for private registries.
- `kubernetes.io/basic-auth`: Credentials for basic authentication.
- `kubernetes.io/ssh-auth`: Credentials for SSH authentication.
- `kubernetes.io/tls`: TLS certificate and private key.
- `bootstrap.kubernetes.io/token`: Bootstrap token data.

You can also define custom types using a domain prefix (e.g., `cloud-hosting.example.net/cloud-api-credentials`).

```bash
# Create an Opaque Secret (use `generic` subcommand)
kubectl create secret generic my-secret --from-literal=key1=value1 --from-literal=key2=value2

# Decode a Secret key
kubectl get secret my-secret -o jsonpath="{.data.key1}" | base64 -d && echo
```

## Manifest Example

Encode values without a trailing newline (`-n`):

```bash
echo -n "admin" | base64
```

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: mysecret
type: Opaque
data:
  username: YWRtaW4=         # base64-encoded "admin"
  password: MWYyZDFlMmU2N2Rm # base64-encoded value
```
