# Pods

Source: [Kubernetes Docs — Pods](https://kubernetes.io/docs/concepts/workloads/pods/) | [Pod API](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)

**Pods** (`v1`) are the smallest deployable units of computing in Kubernetes.

A **Pod** is a group of one or more [containers](https://kubernetes.io/docs/concepts/containers/) with **shared storage (volumes) and network namespace (IP + ports)**, acting as a "logical host" for tightly coupled containers. In production, Pods are almost always managed by a workload controller ([Deployment](./deployments.md), [StatefulSet](./statefulsets.md), [DaemonSet](./daemonsets.md), or [Job](./jobs.md)) rather than created directly.

## Container Types in a Pod

| Container Type | Declared In | Lifecycle | Typical Use Case |
| --- | --- | --- | --- |
| **Application containers** | `spec.containers` | Run concurrently for the lifetime of the Pod. | Main application processes. |
| **Init containers** | `spec.initContainers` | Run sequentially to completion *before* app containers start. | Waiting for dependencies, running migrations, seeding configs. |
| **Native Sidecar containers** *(GA in K8s 1.33)* | `spec.initContainers` with `restartPolicy: Always` | Start before app containers, keep running alongside them, and terminate *after* app containers exit. | Service mesh proxies (Envoy/Istio), log shippers, auth proxies, especially in Jobs. |
| **Ephemeral containers** | Added dynamically via `kubectl debug` | Temporary containers attached to a running Pod; cannot be restarted or removed. | Live troubleshooting of distroless/minimal containers. |

## [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

Standard init containers run sequentially to completion before application containers start—each must succeed before the next begins.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app.kubernetes.io/name: MyApp
spec:
  containers:
    - name: myapp-container
      image: busybox:1.36
      command: ["sh", "-c", "echo The app is running! && sleep 3600"]
  initContainers:
    - name: init-myservice
      image: busybox:1.36
      command:
        [
          "sh",
          "-c",
          "until nslookup myservice.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for myservice; sleep 2; done",
        ]
    - name: init-mydb
      image: busybox:1.36
      command:
        [
          "sh",
          "-c",
          "until nslookup mydb.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for mydb; sleep 2; done",
        ]
```

## [Native Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

Native sidecars (GA since Kubernetes 1.33) are defined in `initContainers` with `restartPolicy: Always`. Unlike regular containers, they:

- Start **before** main application containers (respecting `startupProbe` / `readinessProbe`).
- Stay running for the Pod's lifetime and are automatically restarted if they crash.
- Do **not** block [Jobs](./jobs.md) from completing—once main containers finish, Kubernetes terminates the sidecars cleanly.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app-with-sidecar
spec:
  initContainers:
    - name: log-shipper
      image: busybox:1.36
      restartPolicy: Always
      command: ["sh", "-c", "tail -F /var/log/app/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  containers:
    - name: app
      image: busybox:1.36
      command: ["sh", "-c", "echo hello >> /var/log/app/app.log && sleep 30"]
      volumeMounts:
        - name: logs
          mountPath: /var/log/app
  volumes:
    - name: logs
      emptyDir: {}
```

## Health Probes

- **`startupProbe`**: Delays liveness/readiness checks until slow-starting containers finish initializing.
- **`readinessProbe`**: Controls whether the Pod receives Service traffic (removes Pod IP from EndpointSlices when failing).
- **`livenessProbe`**: Restarts the container if it becomes deadlocked or unhealthy.

## Common Commands & Troubleshooting

```bash
# Create from a manifest or run imperatively
kubectl apply -f https://k8s.io/examples/pods/simple-pod.yaml
kubectl run nginx --image=nginx:1.27 --port=8080

# Generate starter Pod YAML without creating it
kubectl run nginx --image=nginx:1.27 --dry-run=client -o yaml

# List and inspect Pods
kubectl get pods -A
kubectl get pod <pod-name> -n <namespace> -o yaml
kubectl describe pod <pod-name> -n <namespace>

# View logs (add -c <container-name> for multi-container Pods, -f to follow, --previous for crashed containers)
kubectl logs <pod-name> -c <container-name> -f

# Open an interactive shell or attach a debug container
kubectl exec -it <pod-name> -- /bin/sh
kubectl debug -it <pod-name> --image=busybox:1.36 --target=<container-name>
```

## Further Reading

- [`kubectl exec`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/) | [`kubectl debug`](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/#ephemeral-container)
- [Define Environment Variables for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)
- [Expose Pod Information Through Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
- [Create Static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/)
