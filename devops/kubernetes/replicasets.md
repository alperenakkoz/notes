# ReplicaSets

[ReplicaSet | Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)

A ReplicaSet’s purpose is to _maintain a stable set of replica Pods running at any given time_. As such, it is often used to **guarantee the availability** of a specified number of identical Pods. Usually, you define a Deployment and let that Deployment manage ReplicaSets automatically.

#### When to use a ReplicaSet <a href="#id-5d5b" id="id-5d5b"></a>

Use Deployments instead of directly using ReplicaSets, unless you require custom update orchestration or don’t require updates at all.

#### Working with RS <a href="#id-7313" id="id-7313"></a>

```bash
#scale either modify manifest file or 
# https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/
kubectl scale --replicas=2 rs/foo

# rs = ReplicaSet
kubectl delete rs nameOfRs

# get all
kubectl get rs
```

apiVersion is “apps/v1” unlike pod which was “v1”.

```yaml
#raw.githubusercontent.com/kubernetes/website/main/content/en/examples/controllers/frontend.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  # modify replicas according to your case
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
```
