# Storage

* file
* block
* object storage services from cloud providers (such as Amazon S3)
* storage devices in the local data center, or data services like databases

### Volumes <a href="#id-1ef2" id="id-1ef2"></a>

**Data persistence, Shared storage.**

Kubernetes _volumes_ provide a way for containers in a [pods](https://kubernetes.io/docs/concepts/workloads/pods/) to access and share data via the filesystem. There are different kinds of volume that you can use for different purposes, such as:

* populating a configuration file based on a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) or a [Secret](https://kubernetes.io/docs/concepts/configuration/secret/)
* providing some temporary scratch space for a pod
* sharing a filesystem between two different containers in the same pod
* sharing a filesystem between two different pods (even if those Pods run on different nodes)
* durably storing data so that it stays available even if the Pod restarts or is replaced
* passing configuration information to an app running in a container, based on details of the Pod the container is in (for example: telling a [sidecar container](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/) what namespace the Pod is running in)
* providing read-only access to data in a different container image

Data sharing can be between different local processes within a container, or between different containers, or between Pods.

To use a volume, specify the volumes to provide for the Pod in `.spec.volumes` and declare where to mount those volumes into containers in `.spec.containers[*].volumeMounts`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
    - name: test
      image: busybox:1.28
      command: ['sh', '-c', 'echo "The app is running!" && tail -f /dev/null']
      #mounted here
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
#here are the volumes
  volumes:
    - name: config-vol
      configMap:
        name: log-config
        items:
          - key: log_level
            path: log_level.conf
```

### Persistent Volumes <a href="#id-71e9" id="id-71e9"></a>

Familiarity with [volumes](https://kubernetes.io/docs/concepts/storage/volumes/), [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/) and [VolumeAttributesClasses](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) is suggested.

A _**PersistentVolume**_ (PV) is a piece of storage in the cluster that has been provisioned by an administrator or dynamically provisioned using [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/). It is a resource in the cluster just like a node is a cluster resource. PVs are volume plugins like Volumes, but have a lifecycle independent of any individual Pod that uses the PV. This API object captures the details of the implementation of the storage, be that NFS, iSCSI, or a cloud-provider-specific storage system.

> PVs are not portable between Kubernetes clusters.

A _**PersistentVolumeClaim**_ (PVC) is a **request for storage by a user**. It is similar to a Pod. _Pods consume node resources and PVCs consume PV resources_. Pods can request specific levels of resources (CPU and Memory). Claims can request **specific size and access modes** (e.g., they can be mounted ReadWriteOnce, ReadOnlyMany, ReadWriteMany, or ReadWriteOncePod, see [AccessModes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)).

> PVC, describe the storage required by the application. They are portable and can be moved together with an application. Kubernetes identifies the storage available in the defined PV, and if it matches the requirements in the PVC, binds the PVC to that storage.

Cluster administrators need to be able to offer a variety of PersistentVolumes that differ in more ways than size and access modes, without exposing users to the details of how those volumes are implemented. For these needs, there is the _StorageClass_ resource.

See the [detailed walkthrough with working examples](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/).

Each PV contains a spec and status, which is the specification and status of the volume. The name of a PersistentVolume object must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv0003
spec:
  capacity:
    storage: 5Gi
  volumeMode: Filesystem
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Recycle
  storageClassName: slow
  mountOptions:
    - hard
    - nfsvers=4.1
  nfs:
    path: /tmp
    server: 172.17.0.2
```

#### Storage Classes <a href="#id-34d9" id="id-34d9"></a>

A StorageClass provides a way for administrators to describe the _classes_ of storage they offer. Different classes might map to quality-of-service levels, or to backup policies, or to arbitrary policies determined by the cluster administrators. Kubernetes itself is unopinionated about what classes represent.

The Kubernetes concept of a storage class is similar to “profiles” in some other storage system designs.

Each StorageClass contains the fields `provisioner`, `parameters`, and `reclaimPolicy`, which are used when a PersistentVolume belonging to the class needs to be dynamically provisioned to satisfy a PersistentVolumeClaim (PVC).

As an administrator, you can specify a default StorageClass that applies to any PVCs that don’t request a specific class. For more details, see the [PersistentVolumeClaim concept](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#persistentvolumeclaims).

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-latency
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi-driver.example-vendor.example
reclaimPolicy: Retain # default value is Delete
allowVolumeExpansion: true
mountOptions:
  - discard # this might enable UNMAP / TRIM at the block storage layer
volumeBindingMode: WaitForFirstConsumer
parameters:
  guaranteedReadWriteLatency: "true" # provider-specific
```

**Life cycle of PV**

* **Provisioning**
* **Binding** — the PV is bound and assigned to PVC.
* **Using** — the container consumes a PV, via the PVC.
* **Releasing** — the container releases the PV, removing the PVC.
* **Reclaiming** — Kubernetes reclaims the storage resources previously used by the PV.

**Reclaiming**

* **Retain** : manual reclamation of the resource
* **Delete :** deletion removes both the PersistentVolume object from Kubernetes, as well as the associated storage asset in the external infrastructure. DEFAULT

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: task-pv-pod
spec:
  nodeSelector:
    kubernetes.io/hostname: kube-01
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: task-pv-claim
  containers:
    - name: task-pv-container
      image: nginx
      ports:
        - containerPort: 80
          name: "http-server"
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
```

#### [Dynamic Volume Provisioning | Kubernetes](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/) <a href="#id-275f" id="id-275f"></a>

Dynamic volume provisioning allows storage volumes to be created on-demand. The dynamic provisioning feature eliminates the need for cluster administrators to pre-provision storage. Instead, it automatically provisions storage when users create [`PersistentVolumeClaim`](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)[ objects](https://kubernetes.io/docs/concepts/storage/persistent-volumes/).

#### When defining a PV, the Kubernetes documentation recommends the following best practices: <a href="#ed88" id="ed88"></a>

* Always include a PVC in pod configuration
* Never include a PV in the configuration (because this violates portability)
* Always create a default storage class
* Give users the option to select a StorageClass in their PVC

<br>
