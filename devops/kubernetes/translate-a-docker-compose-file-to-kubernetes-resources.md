# Translate a Docker Compose File to Kubernetes Resources

Source: [Kubernetes Docs — Translate a Docker Compose File to Kubernetes Resources](https://kubernetes.io/docs/tasks/configure-pod-container/translate-compose-kubernetes/) | [Kompose](https://kompose.io/)

You can convert a `compose.yaml` or `docker-compose.yml` file into starter Kubernetes manifests using **Kompose**, though for production workloads you should review and refine the generated YAML (or package it into a [Helm](./helm.md) chart).

## Concept Mapping

| Docker Compose | Kubernetes Equivalent | Notes / Caveats |
| --- | --- | --- |
| `services` | `Deployment` / `StatefulSet` + `Pod` template | Kompose defaults to `Deployment` (plus a `Service` if ports are exposed). |
| `ports` | `Service` (`ClusterIP`, `NodePort`, `LoadBalancer`) + [Gateway API / Ingress](./ingress.md) | External HTTP(S) routing is better handled via Gateway API or Ingress. |
| `volumes` (named) | `PersistentVolumeClaim` (PVC) | Requires a `StorageClass` in the cluster. |
| Local bind mounts (`./src:/app`) | *Not directly portable* | Bake application code into immutable container images instead. |
| `environment` / `env_file` | [ConfigMap](./configmaps.md) / [Secret](./secrets.md) | Move sensitive values out of plain env vars into Secrets. |
| `networks` | `NetworkPolicy` + Cluster DNS | Services communicate via `<service>.<namespace>.svc.cluster.local`. |
| `build` | *Requires container registry* | Kubernetes does not build Dockerfiles on-cluster; build and push images first. |
| `depends_on` | `initContainers` / readiness probes | Kubernetes does not enforce strict startup ordering across Services; design apps to retry connections. |

## Using Kompose

```bash
# Convert compose.yaml / docker-compose.yml into Kubernetes YAML manifests
kompose convert -f compose.yaml

# Output generated manifests into a dedicated directory without Kompose metadata annotations
kompose convert -f compose.yaml --out ./k8s/ --with-kompose-annotation=false

# Generate DaemonSets instead of Deployments
kompose convert -f compose.yaml --controller daemonset

# Apply the generated manifests to the cluster
kubectl apply -f ./k8s/
```

> **Tip:** Auto-generated manifests are a useful starting point, but hand-refining them gives you proper control over [resource requests/limits](./resource-claims.md), liveness/readiness probes, [RBAC](./rbac.md), `ServiceAccount` settings, and Gateway API / Ingress routing.
