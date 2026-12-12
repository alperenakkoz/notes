# Service Accounts

#### [Service Accounts | Kubernetes](https://kubernetes.io/docs/concepts/security/service-accounts/) <a href="#a686" id="a686"></a>

It provides a **distinct identity** in a Kubernetes cluster. Application Pods, system components, and entities inside and outside the cluster can use a specific ServiceAccount’s credentials to identify as that ServiceAccount. This identity is useful in various situations, including authenticating to the API server or implementing identity-based security policies.

Service accounts exist as ServiceAccount objects in the API server. Service accounts have the following properties:

* **Namespaced:** Each service account is bound to a Kubernetes [namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces). Every namespace gets a [`default`](https://kubernetes.io/docs/concepts/security/service-accounts/#default-service-accounts)[ ServiceAccount](https://kubernetes.io/docs/concepts/security/service-accounts/#default-service-accounts) upon creation.
* **Lightweight**
* **Portable**

### Use cases for Kubernetes service accounts <a href="#id-67c0" id="id-67c0"></a>

As a general guideline, you can use service accounts to provide identities in the following scenarios:

* Your Pods need to communicate with the Kubernetes API server.
* Your Pods need to communicate with an external service.
* [Authenticating to a private image registry using an ](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account)[`imagePullSecret`](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#add-imagepullsecrets-to-a-service-account).
* An external service needs to communicate with the Kubernetes API server. For example, authenticating to the cluster as part of a CI/CD pipeline.
* You use third-party security software in your cluster that relies on the ServiceAccount identity of different Pods to group those Pods into different contexts.

### How to use service accounts <a href="#id-97da" id="id-97da"></a>

To use a Kubernetes service account, you do the following:

1. Create a ServiceAccount object using a Kubernetes client like `kubectl` or a manifest that defines the object.
2. Grant permissions to the ServiceAccount object using an authorization mechanism such as [RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/).
3. Assign the ServiceAccount object to Pods during Pod creation.

[Configure Service Accounts for Pods | Kubernetes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)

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
  ...
```

The name of a ServiceAccount object must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).

By default the token is mounted to `/var/run/secrets/kubernetes.io/serviceaccount/token` path, but you can eliminate this by setting `automountServiceAccountToken` to `false`.

```bash
# https://kubernetes.io/docs/reference/kubectl/generated/kubectl_auth/kubectl_auth_can-i/
kubectl auth can-i create pods --all-namespaces
```

<br>
