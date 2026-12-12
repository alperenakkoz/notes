# Declarative vs Imperative Management of Kubernetes

## Declarative

"Defines _**what**_ you want the outcome to be."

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

"Defines _**how**_ to achieve the desired result."

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:1.14.2 \
  --port=80
```

| **Example Usage**        | <p><code>kubectl apply -f</code> </p><p><br><code>deployment.yaml</code></p>                             | `kubectl create deployment nginx --image=nginx:latest`                        |
| ------------------------ | -------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| **Configuration File**   | Requires YAML or JSON files that describe the desired state.                                             | No file is required, commands are executed directly.                          |
| **State Management**     | Kubernetes continuously ensures the desired state is maintained (e.g., ensuring the number of replicas). | Kubernetes performs a one-time operation without ensuring ongoing state.      |
| **Reusability**          | High—can reuse and version control the configuration files.                                              | Low—each command must be executed separately and manually.                    |
| **Idempotency**          | Idempotent—repeated application of the same configuration will not change the state.                     | Non-idempotent—repeated commands can create duplicates or unintended effects. |
| **Tracking Changes**     | Changes are tracked via GitOps, version control, or `kubectl diff`.                                      | Changes are not tracked unless manually recorded.                             |
| **Operational Overhead** | Lower operational overhead—Kubernetes manages state for you.                                             | Higher operational overhead—requires continuous manual management.            |
| **Complexity**           | Easier to scale and manage at large scale due to consistency.                                            | Can be simpler for small or one-off tasks but becomes complex at scale.       |
| **Updates**              | Changes are applied via `kubectl apply` or `kubectl replace`.                                            | Updates are performed with specific commands, e.g., `kubectl set image`.      |
| **Ideal Use Cases**      | Continuous deployments, Infrastructure as Code (IaC), large-scale environments.                          | Quick, one-time changes or for quick fixes.                                   |
| **Automation**           | Well-suited for CI/CD pipelines and automation tools.                                                    | Requires more manual intervention and is less suited for automation.          |
