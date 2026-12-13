# Declarative vs. Imperative Management of Kubernetes

## Declarative

Defines ***what*** the desired state should be.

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
          image: nginx:1.14.2
          ports:
            - containerPort: 80
```

```bash
kubectl apply -f https://k8s.io/examples/application/simple_deployment.yaml
```

## Imperative

Defines ***how*** to achieve the desired result via direct commands.

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:1.14.2 \
  --port=80
```

## Comparison

| Aspect | Declarative | Imperative |
| --- | --- | --- |
| **Example Usage** | `kubectl apply -f deployment.yaml` | `kubectl create deployment nginx --image=nginx:latest` |
| **Configuration File** | Uses YAML/JSON manifests describing desired state. | No file required; commands execute directly on live objects. |
| **Source of Truth** | Manifests in version control define desired state; changes reconcile cleanly. | Live cluster state is mutated directly with no manifest source of truth. |
| **Reusability** | High — manifests can be reused and version-controlled. | Low — commands must be re-run manually. |
| **Idempotency** | Idempotent — re-applying the same manifest produces the same state. | Non-idempotent — re-running `create` fails or causes unintended changes. |
| **Tracking Changes** | Tracked via Git, GitOps, or `kubectl diff`. | Not tracked unless manually recorded. |
| **Operational Overhead** | Lower at scale — consistent and repeatable. | Higher at scale — requires manual tracking. |
| **Updates** | Applied via `kubectl apply` or `kubectl replace`. | Performed via targeted commands (e.g., `kubectl set image`). |
| **Ideal Use Cases** | Production workloads, Infrastructure as Code (IaC), GitOps. | Quick experiments, debugging, and one-off tasks. |
| **Automation** | Well-suited for CI/CD pipelines. | Less suited for automated pipelines. |
