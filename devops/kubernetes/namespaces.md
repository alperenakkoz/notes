# Namespaces

[Namespaces | Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)

In Kubernetes, _namespaces_ provide a mechanism for isolating groups of resources within a single cluster. Names of resources need to be unique within a namespace, but not across namespaces. Namespace-based scoping is applicable only for namespaced [objects](https://kubernetes.io/docs/concepts/overview/working-with-objects/#kubernetes-objects) _(e.g. Deployments, Services, etc.)_ and not for cluster-wide objects _(e.g. StorageClass, Nodes, PersistentVolumes, etc.)_.

Namespaces cannot be nested inside one another and each Kubernetes resource can only be in one namespace.

#### When to Use Multiple Namespaces <a href="#id-81fa" id="id-81fa"></a>

For clusters with a few to tens of users, you should not need to create or think about namespaces at all.

Namespaces are a way to divide cluster resources between multiple users (via [resource quota](https://kubernetes.io/docs/concepts/policy/resource-quotas/)).

It is not necessary to use multiple namespaces to separate slightly different resources, such as different versions of the same software: use [labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels) to distinguish resources within the same namespace.

#### Initial namespaces <a href="#id-700c" id="id-700c"></a>

**default :** Kubernetes includes this namespace so that you can start using your new cluster without first creating a namespace.

**kube-node-lease** : This namespace holds [Lease](https://kubernetes.io/docs/concepts/architecture/leases/) objects associated with each node. Node leases allow the kubelet to send [heartbeats](https://kubernetes.io/docs/concepts/architecture/nodes/#node-heartbeats) so that the control plane can detect node failure.

**kube-public** : This namespace is readable by _all_ clients (including those not authenticated). The public aspect of this namespace is only a convention, not a requirement.

**kube-system** : The namespace for objects created by the Kubernetes system.

> Avoid creating namespaces with the prefix `kube-`, since it is reserved for Kubernetes system namespaces.

```bash
#all namespaces
kubectl get namespace

kubectl run nginx --image=nginx --namespace=<insert-namespace-name-here>
kubectl get pods --namespace=<insert-namespace-name-here>

kubectl create namespace NAME
```

#### Setting the namespace preference <a href="#id-938e" id="id-938e"></a>

```bash
kubectl config set-context --current --namespace=<insert-namespace-name-here>
# Validate it
kubectl config view --minify | grep namespace:
```

```bash
#Troubleshooting
kubectl describe namespace NameOfNS
```
