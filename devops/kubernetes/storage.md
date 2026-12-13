# Storage

Source: [Kubernetes Docs — Storage](https://kubernetes.io/docs/concepts/storage/)

Common storage types used with Kubernetes:
- File storage
- Block storage
- Cloud object storage (e.g., Amazon S3)
- Local data-center storage devices or external databases

## Volumes

**Data persistence and shared storage** for containers in a [Pod](https://kubernetes.io/docs/concepts/workloads/pods/).

Common uses:
- Populating config files from a [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) or [Secret](https://kubernetes.io/docs/concepts/configuration/secret/)
- Temporary scratch space (`emptyDir`)
- Sharing a filesystem between containers in the same Pod or across Pods on different nodes
- Persisting data across Pod restarts or replacements
- Passing Pod metadata to containers (e.g., Downward API for [sidecar containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/))
- Mounting read-only data from another container image

Declare volumes in `.spec.volumes` and mount them in `.spec.containers[*].volumeMounts`:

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
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
  volumes:
    - name: config-vol
      configMap:
        name: log-config
        items:
          - key: log_level
            path: log_level.conf
```

## Persistent Volumes (PV & PVC)

Related docs: [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) | [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/) | [VolumeAttributesClasses](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) | [Persistent Volume Walkthrough](https://kubernetes.io/docs/tasks/configure-pod-container/configure-persistent-volume-storage/)

- **`PersistentVolume` (PV)**: A cluster-level storage resource provisioned statically by an administrator or dynamically via a `StorageClass`. Has a lifecycle independent of any individual Pod. Name must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).
- **`PersistentVolumeClaim` (PVC)**: A user's **request for storage** (just as Pods consume node CPU/memory, PVCs consume PV storage). Requests a specific size and [AccessModes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes) (`ReadWriteOnce`, `ReadOnlyMany`, `ReadWriteMany`, `ReadWriteOncePod`).

> **Info:** PVs are cluster-specific and **not portable** between clusters. PVCs describe application storage requirements and **are portable** across clusters.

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
  persistentVolumeReclaimPolicy: Retain
  storageClassName: slow
  mountOptions:
    - hard
    - nfsvers=4.1
  nfs:
    path: /tmp
    server: 172.17.0.2
```

### StorageClasses

A **`StorageClass`** defines storage "profiles" (performance tiers, backup policies, provisioners) without exposing underlying implementation details to users. Key fields: `provisioner`, `parameters`, and `reclaimPolicy`. Administrators can mark a default `StorageClass` for PVCs that don't specify one.

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: low-latency
  annotations:
    storageclass.kubernetes.io/is-default-class: "false"
provisioner: csi-driver.example-vendor.example
reclaimPolicy: Retain # Default is Delete
allowVolumeExpansion: true
mountOptions:
  - discard # May enable UNMAP / TRIM at the block storage layer
volumeBindingMode: WaitForFirstConsumer
parameters:
  guaranteedReadWriteLatency: "true" # Provider-specific
```

### PV Lifecycle & Reclaim Policies

Lifecycle stages:
1. **Provisioning** (static or dynamic)
2. **Binding** — PV is bound to a matching PVC
3. **Using** — Pod mounts the PVC
4. **Releasing** — PVC is deleted, releasing the PV
5. **Reclaiming** — Storage is handled according to `reclaimPolicy`:
   - **`Retain`**: Keeps data for manual reclamation.
   - **`Delete`** *(default for dynamically provisioned PVs)*: Deletes both the PV object and the backing cloud/external storage asset.

### Mounting a PVC in a Pod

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

### [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)

Automatically provisions backing storage on demand whenever a user creates a [`PersistentVolumeClaim` object](https://kubernetes.io/docs/concepts/storage/persistent-volumes/), eliminating manual pre-provisioning.

### Best Practices

- Always reference a **PVC** (never a PV directly) in Pod configurations to preserve portability.
- Define a **default `StorageClass`** in the cluster.
- Allow users to choose a `StorageClass` in their PVCs when different tiers are needed.
