# Deployments

[Deployments | Kubernetes](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

A Deployment manages a set of Pods _to run an application workload_, usually one that doesn’t maintain state.

A _Deployment_ provides _declarative updates_ for [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) and [ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/).

You describe a _desired state_ in a Deployment, and the Deployment [Controller](https://kubernetes.io/docs/concepts/architecture/controller/) changes the actual state to the desired state at a controlled rate. You can define Deployments to create new ReplicaSets, or to remove existing Deployments and adopt all their resources with new Deployments.

#### Use Case <a href="#c113" id="c113"></a>

* [Create a Deployment to rollout a ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#creating-a-deployment).
* [Declare the new state of the Pods](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#updating-a-deployment)
* [Rollback to an earlier Deployment revision](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#rolling-back-a-deployment)
* [Scale up the Deployment to facilitate more load](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#scaling-a-deployment).
* [Clean up older ReplicaSets](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#clean-up-policy) that you don’t need anymore.

#### Imperative mode <a href="#ab35" id="ab35"></a>

```bash
# create a Deployment
kubectl create deployment nameofDeployment --image=nginx --replicas=2
kubectl create deployment deploymentName --image=nginx --replicas=4 --dry-run=client -o yaml > output.yaml

# Describe a Deployment
kubectl describe deployment nameofDeployment

# List all Deployments
kubectl get deployments -A

# Set new Deployment image
kubectl set image deployment/nameofDeployment nginx=nginx:1.16.1

# Scale Deployment
kubectl scale deployment/nameofDeployment --replicas=10

#Remove a Deployment
kubectl delete deployment deploymentname
```

apiVersion is “apps/v1” unlike pod which was “v1” and has strategy.

#### [Strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy) <a href="#aa9a" id="aa9a"></a>

`.spec.strategy` specifies the strategy used to replace old Pods by new ones. `.spec.strategy.type` can be "Recreate" or "RollingUpdate". "RollingUpdate" is the default value.

**Recreate Deployment :** All existing Pods are killed before new ones are created.

**Rolling Update Deployment** : The Deployment updates Pods in a rolling update fashion. You can specify `maxUnavailable` and `maxSurge` to control the rolling update process.

<br>
