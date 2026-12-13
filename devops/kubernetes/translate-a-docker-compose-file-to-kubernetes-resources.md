# Translate a Docker Compose File to Kubernetes Resources

Source: [Kubernetes Docs — Translate a Docker Compose File to Kubernetes Resources](https://kubernetes.io/docs/tasks/configure-pod-container/translate-compose-kubernetes/)

You can convert a `compose.yaml` / `docker-compose.yml` file into Kubernetes manifests using **Kompose**, though for production workloads it is best to write or refine the Kubernetes YAML manifests directly.

## Concept Mapping

| Docker Compose | Kubernetes Equivalent |
| --- | --- |
| `services` | `Deployment` / `StatefulSet` + `Pod` template |
| `ports` | `Service` (`ClusterIP`, `NodePort`, or `LoadBalancer`) / `Ingress` |
| `volumes` | `PersistentVolumeClaim` (PVC) |
| `environment` / `env_file` | `ConfigMap` / `Secret` |
| `networks` | `NetworkPolicy` + Cluster DNS |

## Using Kompose

```bash
# Convert docker-compose.yml into Kubernetes YAML manifests
kompose convert -f docker-compose.yml

# Apply the generated manifests
kubectl apply -f .
```

> **Info:** Auto-generated manifests are a good starting point, but hand-crafting manifests gives you proper control over resource requests/limits, liveness/readiness probes, RBAC, and Ingress/Gateway routing.
