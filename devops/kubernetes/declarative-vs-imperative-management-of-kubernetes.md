# Declarative vs. Imperative Management of Kubernetes

Kubernetes objects can be managed **declaratively** (defining desired state in manifests) or **imperatively** (running direct commands against live cluster objects). In production, declarative management—often paired with GitOps tools like Argo CD or Flux—is the standard approach.

## Declarative

Defines ***what*** the desired state should be in YAML/JSON manifest files. Kubernetes controllers continuously reconcile the cluster toward that state.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  selector:
    matchLabels:
      app: nginx
  minReadySeconds: 5
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
```

```bash
# Apply manifest (client-side apply)
kubectl apply -f deployment.yaml

# Apply manifest with Server-Side Apply (recommended for multi-controller / CI workflows)
kubectl apply --server-side -f deployment.yaml

# Preview changes before applying
kubectl diff -f deployment.yaml
```

> **Tip:** **Server-Side Apply** (`--server-side`) tracks field ownership directly on the API server, avoiding conflicts when multiple controllers or tools manage different fields of the same object.

## Imperative

Defines ***how*** to achieve the desired result via direct `kubectl` commands against live cluster objects.

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:1.27 \
  --port=80
```

> **Tip:** You can combine imperative speed with declarative workflows by generating starter YAML without mutating the cluster:
> `kubectl create deployment nginx-deployment --image=nginx:1.27 --port=80 --dry-run=client -o yaml > deployment.yaml`

## Comparison

| Aspect | Declarative | Imperative |
| --- | --- | --- |
| **Example Usage** | `kubectl apply -f deployment.yaml` | `kubectl create deployment nginx --image=nginx:1.27` |
| **Configuration File** | Uses YAML/JSON manifests describing desired state. | No file required; commands execute directly on live objects. |
| **Source of Truth** | Manifests in version control define desired state; changes reconcile cleanly. | Live cluster state is mutated directly with no manifest source of truth. |
| **Reusability** | High — manifests can be reused, templated (Helm/Kustomize), and version-controlled. | Low — commands must be re-run manually. |
| **Idempotency** | Idempotent — re-applying the same manifest produces the same state. | Non-idempotent — re-running `create` fails or causes unintended changes. |
| **Tracking Changes** | Tracked via Git, GitOps, or `kubectl diff`. | Not tracked unless manually recorded. |
| **Operational Overhead** | Lower at scale — consistent and repeatable. | Higher at scale — requires manual tracking. |
| **Updates** | Applied via `kubectl apply` (or `--server-side`). | Performed via targeted commands (e.g., `kubectl set image`, `kubectl scale`). |
| **Ideal Use Cases** | Production workloads, Infrastructure as Code (IaC), GitOps. | Quick experiments, debugging, and generating starter manifests. |
| **Automation** | Well-suited for CI/CD pipelines. | Less suited for automated pipelines. |
