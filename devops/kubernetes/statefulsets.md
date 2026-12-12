# StatefulSets

A StatefulSet runs a group of Pods, and **maintains a sticky identity for each of those Pods**. **This is useful for managing applications that need persistent storage or a stable, unique network identity.**

Manages the deployment and scaling of a set of [Pods](https://kubernetes.io/docs/concepts/workloads/pods/), _and provides guarantees about the **ordering and uniqueness**_**&#x20;of these Pods**.

#### Limitations <a href="#id-3ee1" id="id-3ee1"></a>

* The storage for a given Pod must be provisioned.
* Deleting and/or scaling a StatefulSet down will _not_ delete the volumes associated with the StatefulSet.
* StatefulSets currently require a [Headless Service](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) to be responsible for the network identity of the Pods.
* **StatefulSets do not provide any guarantees on the termination of pods when a StatefulSet is deleted**. To achieve ordered and graceful termination of the pods in the StatefulSet, it is possible to scale the StatefulSet down to 0 prior to deletion.

#### Pod Identity ordinal <a href="#a348" id="a348"></a>

For a StatefulSet with N [replicas](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#replicas), each Pod in the StatefulSet will be assigned an integer ordinal, that is unique over the Set. By default, pods will be assigned ordinals from 0 up through N-1.

#### Update strategies <a href="#abfd" id="abfd"></a>

A StatefulSet’s `.spec.updateStrategy` field allows you to configure and disable automated rolling updates for the Pods in a StatefulSet. There are two possible values:

`OnDelete`: The StatefulSet controller will not automatically update the Pods in a StatefulSet. Users must manually delete Pods to cause the controller to create new Pods that reflect modifications made to a StatefulSet's `.spec.template`.

`RollingUpdate`: The `RollingUpdate` update strategy implements automated, rolling updates for the Pods in a StatefulSet. This is the **default** update strategy.

#### Deployment and Scaling Guarantees <a href="#id-493f" id="id-493f"></a>

* For a StatefulSet with N replicas, when Pods are being deployed, they are created sequentially, in order from {0..N-1}.
* When Pods are being deleted, they are terminated in _reverse order_, from {N-1..0}.
* Before a scaling operation is applied to a Pod, all of its predecessors must be Running and Ready.
* Before a Pod is terminated, all of its successors must be completely shutdown.

```bash
# Describe a StatefulSet
kubectl describe statefulsets.apps nginx
```

#### [Understanding ReplicaSet vs. StatefulSet vs. DaemonSet vs. Deployments — Semaphore](https://semaphoreci.com/blog/replicaset-statefulset-daemonset-deployments) <a href="#e864" id="e864"></a>

```yaml
# headless service
apiVersion: v1
kind: Service
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  ports:
  - port: 80
    name: web
  clusterIP: None
  selector:
    app: nginx
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  selector:
    matchLabels:
      app: nginx # has to match .spec.template.metadata.labels
  serviceName: "nginx"
  replicas: 3 # by default is 1
  minReadySeconds: 10 # by default is 0
  template:
    metadata:
      labels:
        app: nginx # has to match .spec.selector.matchLabels
    spec:
      terminationGracePeriodSeconds: 10
      containers:
      - name: nginx
        image: registry.k8s.io/nginx-slim:0.24
        ports:
        - containerPort: 80
          name: web
        volumeMounts:
        - name: www
          mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
  - metadata:
      name: www
    spec:
      accessModes: [ "ReadWriteOnce" ]
      storageClassName: "my-storage-class"
      resources:
        requests:
          storage: 1Gi
```

<br>
