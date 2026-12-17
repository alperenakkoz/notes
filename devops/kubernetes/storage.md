# Storage

Source: [Kubernetes Docs — Storage](https://kubernetes.io/docs/concepts/storage/)

Kubernetes abstracts storage across file storage, block storage, local volumes, and cloud/network storage via the **Container Storage Interface (CSI)**.

> **Note:** Legacy **in-tree volume plugins** (e.g., AWS EBS, GCE PD, Azure Disk, vSphere) have been deprecated and migrated to external **CSI drivers**. Always prefer CSI-backed `StorageClass`es in modern clusters.

## Volumes

**Volumes** provide data persistence and shared storage for containers inside a [Pod](./pods.md).

Common uses:
- Populating config files from a [ConfigMap](./configmaps.md) or [Secret](./secrets.md)
- Temporary scratch space (`emptyDir`)
- Sharing a filesystem between containers in the same Pod (e.g., app + [native sidecar](./pods.md#native-sidecar-containers))
- Persisting data across Pod restarts or replacements via a `PersistentVolumeClaim`
- Passing Pod metadata to containers via the Downward API
- Mounting read-only data from an OCI container image (`image` volume)

Declare volumes in `.spec.volumes` and mount them in `.spec.containers[*].volumeMounts`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
    - name: test
      image: busybox:1.36
      command: ["sh", "-c", 'echo "The app is running!" && sleep infinity']
      volumeMounts:
        - name: config-vol
          mountPath: /etc/config
          readOnly: true
  volumes:
    - name: config-vol
      configMap:
        name: log-config
        items:
          - key: log_level
            path: log_level.conf
```

## Persistent Volumes (`PV` & `PVC`)

Related docs: [Volumes](https://kubernetes.io/docs/concepts/storage/volumes/) | [StorageClasses](https://kubernetes.io/docs/concepts/storage/storage-classes/) | [VolumeAttributesClasses](https://kubernetes.io/docs/concepts/storage/volume-attributes-classes/) | [Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)

- **`PersistentVolume` (PV)**: A cluster-level storage resource provisioned dynamically via a `StorageClass` (recommended) or statically by an administrator. Has a lifecycle independent of any individual Pod.
- **`PersistentVolumeClaim` (PVC)**: A namespaced **request for storage** (just as Pods consume node CPU/memory, PVCs consume PV storage), specifying size, `storageClassName`, and access modes.

> **Note:** PVs are cluster-specific and **not portable** between clusters. PVCs describe application storage requirements and **are portable** across clusters—always reference a PVC (never a PV directly) in Pod specs.

### Access Modes

| Access Mode | Shorthand | Description |
| --- | --- | --- |
| **`ReadWriteOnce`** | `RWO` | Mounted read-write by a **single node** (multiple Pods on that same node can share it). |
| **`ReadOnlyMany`** | `ROX` | Mounted read-only by **many nodes** simultaneously. |
| **`ReadWriteMany`** | `RWX` | Mounted read-write by **many nodes** simultaneously (e.g., NFS, EFS, Azure Files, CephFS). |
| **`ReadWriteOncePod`** | `RWOP` | Mounted read-write by a **single Pod** across the entire cluster (CSI drivers only). |

### `StorageClass` & Dynamic Provisioning

A **`StorageClass`** (`storage.k8s.io/v1`) defines storage tiers (performance, replication, CSI provisioner, reclaim policy) and enables **Dynamic Volume Provisioning**—automatically creating backing storage whenever a user creates a PVC.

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
volumeBindingMode: WaitForFirstConsumer # Delays provisioning until a Pod is scheduled
parameters:
  type: gp3
```

### `VolumeAttributesClass` (Online Volume Modification)

**`VolumeAttributesClass`** (`storage.k8s.io/v1`, **GA in Kubernetes 1.34**, permanently enabled in 1.36) lets you modify mutable CSI volume attributes—such as **IOPS, throughput, or storage tier**—on an existing PVC **without recreating or detaching the volume**, provided your CSI driver supports `ModifyVolume`.

```yaml
apiVersion: storage.k8s.io/v1
kind: VolumeAttributesClass
metadata:
  name: high-iops
driverName: ebs.csi.aws.com
parameters:
  iops: "6000"
  throughput: "250"
```

Reference it in a PVC via `.spec.volumeAttributesClassName: high-iops` and update that field later to switch tiers online.

### PV Lifecycle & Reclaim Policies

1. **Provisioning** (dynamic via `StorageClass` or static)
2. **Binding** — PV is bound to a matching PVC
3. **Using** — Pod mounts the PVC
4. **Releasing** — PVC is deleted, releasing the PV
5. **Reclaiming** — Controlled by `reclaimPolicy`:
   - **`Retain`**: Keeps the PV and backing data for manual reclamation.
   - **`Delete`** *(default for dynamically provisioned PVs)*: Deletes both the PV object and the backing cloud/external storage asset.

### Mounting a PVC in a Pod

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: task-pv-claim
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: low-latency
  resources:
    requests:
      storage: 10Gi
---
apiVersion: v1
kind: Pod
metadata:
  name: task-pv-pod
spec:
  volumes:
    - name: task-pv-storage
      persistentVolumeClaim:
        claimName: task-pv-claim
  containers:
    - name: task-pv-container
      image: nginx:1.27
      ports:
        - containerPort: 80
          name: http-server
      volumeMounts:
        - mountPath: "/usr/share/nginx/html"
          name: task-pv-storage
```

## Best Practices

- Always reference a **PVC** (never a PV directly) in Pod specs to preserve cluster portability.
- Define a **default `StorageClass`** and prefer `volumeBindingMode: WaitForFirstConsumer` for topology-aware scheduling.
- Set `allowVolumeExpansion: true` on `StorageClass`es so PVCs can be resized online when capacity grows.
