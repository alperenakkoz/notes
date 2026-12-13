# Pods

Source: [Kubernetes Docs — Pods](https://kubernetes.io/docs/concepts/workloads/pods/) | [Pod API](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)

**Pods** are the smallest deployable units of computing in Kubernetes.

A **Pod** is a group of one or more [containers](https://kubernetes.io/docs/concepts/containers/) with **shared storage and network resources**, plus a specification for how to run them—acting as a "logical host" for tightly coupled containers. A Pod can also include [init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) (run during startup) and [ephemeral containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) (for live debugging).

Two common patterns:
- **Single-container Pod**: Most common ("one-container-per-Pod" model).
- **Multi-container Pod**: Co-located helper/sidecar containers that share resources.

## Common Commands

```bash
# Create from a manifest file
kubectl apply -f https://k8s.io/examples/pods/simple-pod.yaml

# Run a Pod imperatively
kubectl run nginx --image=nginx --port=8080

# Generate a Pod YAML manifest without creating it
kubectl run nginx --image=nginx --dry-run=client -o yaml

# List and inspect Pods
kubectl get pods
kubectl get pods -A
kubectl get pod <pod-name> -n <namespace>
kubectl get pod <pod-name> -o yaml

# Edit a live Pod
kubectl edit pod <pod-name>

# Update a container image
kubectl set image pod/<pod-name> <container-name>=nginx:1.19.0-alpine -n <namespace>
```

## [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

- Init containers always run to completion before application containers start.
- Each init container must succeed before the next one begins.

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
      image: busybox:1.28
      command: ['sh', '-c', 'echo The app is running! && sleep 3600']
  initContainers:
    - name: init-myservice
      image: busybox:1.28
      command: ['sh', '-c', "until nslookup myservice.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for myservice; sleep 2; done"]
    - name: init-mydb
      image: busybox:1.28
      command: ['sh', '-c', "until nslookup mydb.$(cat /var/run/secrets/kubernetes.io/serviceaccount/namespace).svc.cluster.local; do echo waiting for mydb; sleep 2; done"]
```

## Troubleshooting

```bash
# View logs (add -c <container-name> for multi-container Pods)
kubectl logs <pod-name>

# Inspect Pod events and status
kubectl describe pod <pod-name> -n <namespace>
```

## Further Reading

- [`kubectl exec`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)
- [`kubectl set image`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_set/kubectl_set_image/)
- [Define Environment Variables for a Container](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)
- [Expose Pod Information Through Environment Variables](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)
- [Create Static Pods](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/) *(use `minikube ssh` to access the node)*
- [Get YAML for deployed Kubernetes resources — Stack Overflow](https://stackoverflow.com/questions/43941772/get-yaml-for-deployed-kubernetes-services)
