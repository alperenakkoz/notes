# StatefulSets

Source: [Kubernetes Docs — StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)

A **StatefulSet** manages the deployment and scaling of [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) while maintaining a **sticky identity** and guarantees about **ordering and uniqueness**—ideal for stateful applications requiring persistent storage or stable network identities.

## Limitations

- Storage for each Pod must be provisioned (typically via `volumeClaimTemplates` and a `StorageClass`).
- Deleting or scaling down a StatefulSet does **not** delete its associated volumes.
- Requires a [Headless Service](https://kubernetes.io/docs/concepts/services-networking/service/#headless-services) to provide each Pod's stable DNS identity.
- Deleting a StatefulSet does **not** guarantee ordered Pod termination; scale replicas down to `0` before deleting for ordered graceful shutdown.

## Pod Identity & Ordinals

For a StatefulSet with $N$ [replicas](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#replicas), each Pod gets a unique integer ordinal from `0` to `N-1` (e.g., `web-0`, `web-1`, `web-2`).

## Update Strategies

Configured via `.spec.updateStrategy.type`:

- **`RollingUpdate`** *(default)*: Automated rolling updates in reverse ordinal order.
- **`OnDelete`**: Controller does not automatically update Pods; you must manually delete Pods for them to be recreated with the updated `.spec.template`.

## Deployment and Scaling Guarantees

- Pods are created sequentially from `{0..N-1}`.
- Pods are terminated in reverse order from `{N-1..0}`.
- Before scaling a Pod, all predecessors must be `Running` and `Ready`.
- Before terminating a Pod, all successors must be completely shut down.

```bash
# Describe a StatefulSet
kubectl describe statefulsets.apps nginx
```

## Manifest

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
  replicas: 3 # Default is 1
  minReadySeconds: 10 # Default is 0
  template:
    metadata:
      labels:
        app: nginx # Must match .spec.selector.matchLabels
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
        accessModes: ["ReadWriteOnce"]
        storageClassName: "my-storage-class"
        resources:
          requests:
            storage: 1Gi
```

Related: [Understanding ReplicaSet vs. StatefulSet vs. DaemonSet vs. Deployments — Semaphore](https://semaphoreci.com/blog/replicaset-statefulset-daemonset-deployments)
