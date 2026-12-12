# Secrets

A Secret is an object that contains a small amount of sensitive data such as a password, a token, or a key. Using a Secret means that you don’t need to include confidential data in your application code.

Secrets are similar to [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) but are specifically intended to hold confidential data.

> Kubernetes Secrets are, by default, stored unencrypted in the API server’s underlying data store (etcd). Anyone who is authorized to create a Pod in a namespace can use that access to read any Secret in that namespace; this includes indirect access such as the ability to create a Deployment.

1. [Enable Encryption at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/) for Secrets.
2. [Enable or configure RBAC rules](https://kubernetes.io/docs/reference/access-authn-authz/authorization/) with least-privilege access to Secrets.
3. Restrict Secret access to specific containers.
4. [Consider using external Secret store providers](https://secrets-store-csi-driver.sigs.k8s.io/concepts.html#provider-for-the-secrets-store-csi-driver).

[Good practices for Kubernetes Secrets | Kubernetes](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)

#### Uses for Secrets <a href="#id-0b48" id="id-0b48"></a>

* [Set environment variables for a container](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#define-container-environment-variables-using-secret-data).
* [Provide credentials such as SSH keys or passwords to Pods](https://kubernetes.io/docs/tasks/inject-data-application/distribute-credentials-secure/#provide-prod-test-creds).
* [Allow the kubelet to pull container images from private registries](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/).
* dotfiles in a secret volume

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

#### Types of Secret <a href="#id-9c11" id="id-9c11"></a>

* Opaque : arbitrary user-defined data

```bash
#generic needed for Opaque
kubectl create secret generic SecretName
kubectl create secret generic my-SecretName --from-literal=key1=asdasfa --from-literal=key2=wqfwq

kubectl get secret SecretName -o jsonpath="{.data.key1}" | base64 -d && echo
```

* `kubernetes.io/service-account-token`
* `kubernetes.io/dockercfg` : serialized `~/.dockercfg` file
* `kubernetes.io/dockerconfigjson`
* `kubernetes.io/basic-auth`
* `kubernetes.io/ssh-auth`
* `kubernetes.io/tls`
* `bootstrap.kubernetes.io/token`

You can define and use your own Secret type by assigning a non-empty string as the `type` value for a Secret object (an empty string is treated as an `Opaque` type).

If you are defining a type of Secret that’s for public use, follow the convention and structure the Secret type to have your domain name before the name, separated by a `/`. For example: `cloud-hosting.example.net/cloud-api-credentials`.

#### Manifests <a href="#id-9ef5" id="id-9ef5"></a>

**Encode values**

```bash
echo "encode" | base64
```

```yaml
apiVersion: v1 
kind: Secret 
metadata:
  name: mysecret
type: Opaque
data:
  username: YWRtaW4          # value encoded in base64
  password: MWYyZDFlMmU2N2Rm # value encoded in base64
```

<br>
