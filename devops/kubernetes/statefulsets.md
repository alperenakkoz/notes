# StatefulSets

Source: [Kubernetes Docs — StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

A **StatefulSet** (`apps/v1`) manages the deployment and scaling of [Pods](./pods.md) while maintaining a **sticky network identity**, **persistent per-Pod storage**, and **ordered deployment, scaling, and updates**—ideal for databases, message brokers, and distributed consensus systems.

## Key Features & Modern Controls

| Field | Behavior |
| --- | --- |
| **`serviceName`** | References a [Headless Service](./service.md#headless-services) (`clusterIP: None`) that gives each Pod a stable DNS name: `<pod-name>.<service-name>.<namespace>.svc.cluster.local`. |
| **`volumeClaimTemplates`** | Automatically provisions a dedicated `PersistentVolumeClaim` per Pod ordinal using the specified `StorageClass`. |
| **`persistentVolumeClaimRetentionPolicy`** *(GA in K8s 1.32)* | Controls whether PVCs are `Retain`ed *(default)* or automatically `Delete`d via `whenDeleted` and `whenScaled`. |
| **`ordinals.start`** *(GA in K8s 1.31)* | Customizes the starting integer ordinal (default `0`). For example, `start: 2` with `replicas: 3` creates `web-2`, `web-3`, `web-4`. |
| **`minReadySeconds`** | Minimum seconds a newly created Pod must be `Ready` without crashing before the rollout proceeds to the next Pod. |
| **`podManagementPolicy`** | `OrderedReady` *(default: sequential creation/termination)* or `Parallel` (starts/terminates all Pods simultaneously without waiting). |

## Pod Identity, Ordering & Limitations

- For a StatefulSet with `N` replicas and default `ordinals.start: 0`, Pods are numbered `0` through `N-1` (e.g., `web-0`, `web-1`, `web-2`).
- With `OrderedReady`:
  - Pods are created sequentially (`0 .. N-1`); all predecessors must be `Running` and `Ready` before the next starts.
  - Pods are terminated in reverse order (`N-1 .. 0`); all successors must fully terminate first.
- Deleting a StatefulSet does **not** guarantee ordered Pod termination; scale replicas down to `0` before deleting if you require ordered graceful shutdown.
- By default (`Retain`), deleting or scaling down a StatefulSet keeps its PVCs to prevent accidental data loss—configure `persistentVolumeClaimRetentionPolicy` if you want automatic cleanup.

## Update Strategies

Configured via `.spec.updateStrategy.type`:

| Strategy | Behavior |
| --- | --- |
| **`RollingUpdate`** *(default)* | Updates Pods automatically in reverse ordinal order. Supports `rollingUpdate.partition` (only updates Pods with ordinal `>= partition`, enabling canary rollouts) and `rollingUpdate.maxUnavailable`. |
| **`OnDelete`** | Controller does not automatically update Pods; you must manually delete Pods for them to be recreated with the new `.spec.template`. |

## Manifest Example

```yaml
# Headless Service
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
      app: nginx # Must match .spec.template.metadata.labels
  serviceName: "nginx"
  replicas: 3
  minReadySeconds: 10
  ordinals:
    start: 0
  persistentVolumeClaimRetentionPolicy:
    whenDeleted: Retain
    whenScaled: Retain
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      partition: 0
  template:
    metadata:
      labels:
        app: nginx # Must match .spec.selector.matchLabels
    spec:
      terminationGracePeriodSeconds: 10
      containers:
        - name: nginx
          image: nginx:1.27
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
        accessModes: ["ReadWriteOnce"]
        storageClassName: "my-storage-class"
        resources:
          requests:
            storage: 1Gi
```

## Common Commands

```bash
# Inspect a StatefulSet and its ordered Pods
kubectl get statefulsets
kubectl describe statefulset web

# Scale a StatefulSet
kubectl scale statefulset web --replicas=5
```

Related: [Understanding ReplicaSet vs. StatefulSet vs. DaemonSet vs. Deployments — Semaphore](https://semaphoreci.com/blog/replicaset-statefulset-daemonset-deployments)
