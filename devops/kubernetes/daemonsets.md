# DaemonSets

A DaemonSet defines Pods that provide **node-local facilities**. These might be fundamental to the operation of your cluster, such as a networking helper tool, or be part of an add-on.

A _DaemonSet_ ensures that all (or some) Nodes run a copy of a Pod. As nodes are added to the cluster, Pods are added to them. As nodes are removed from the cluster, those Pods are garbage collected. Deleting a DaemonSet will clean up the Pods it created.

#### Use cases <a href="#id-871f" id="id-871f"></a>

* running a cluster storage daemon on every node
* running a logs collection daemon on every node
* running a node monitoring daemon on every node

#### Alternatives to DaemonSet <a href="#dd3f" id="dd3f"></a>

* **Init scripts :** There are several advantages to running such processes via a DaemonSet.

1- Ability to monitor and manage logs for daemons in the same way as applications.

2- Same config language and tools (e.g. Pod templates, `kubectl`) for daemons and applications.

3- Running daemons in containers with resource limits increases isolation between daemons from app containers.

* **Bare Pods :** It is possible to create Pods directly which specify a particular node to run on. However, a DaemonSet replaces Pods that are deleted or terminated for any reason
* **Static Pods :** Unlike DaemonSet, static Pods cannot be managed with kubectl or other Kubernetes API clients. Static Pods do not depend on the apiserver, making them useful in cluster bootstrapping cases. Also, static Pods may be deprecated in the future.
* **Deployments :** DaemonSets are similar to [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) in that they both create Pods, and those Pods have processes which are not expected to terminate (e.g. web servers, storage servers). Use a DaemonSet when it is important that a copy of a Pod always run on all or certain hosts, if the DaemonSet provides node-level functionality that allows other Pods to run correctly on that particular node.

#### [Taints and Tolerations | Kubernetes](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/) <a href="#id-8f67" id="id-8f67"></a>

<br>
