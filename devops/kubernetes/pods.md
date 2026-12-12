# Pods

[Pods | Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/)

_Pods_ are the smallest deployable units of computing that you can create and manage in Kubernetes.

A _Pod_ is a group of one or more [containers](https://kubernetes.io/docs/concepts/containers/), with **shared** storage and network resources, and a _specification for how to run the containers_. A Pod models an application-specific “logical host”: it contains one or more application containers which are relatively tightly coupled.

As well as application containers, a Pod can contain [init containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) that run during Pod startup. You can also inject [ephemeral containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/) for debugging a running Pod.

Pods in a Kubernetes cluster are used in two main ways:

* **Pods that run a single container**. The “one-container-per-Pod” model is the most common Kubernetes use case.
* **Pods that run multiple containers that need to work together**.

```bash
#from manifest file
kubectl apply -f https://k8s.io/examples/pods/simple-pod.yaml

kubectl run nginx --image=nginx --port=8080

#creates manifest file
kubectl run nginx --image=nginx --dry-run=client -o yaml

#get pods
kubectl get pods 
kubectl get pods -A
kubectl get pod podName -n namespaceName

kubectl edit pod 
```

[kubectl exec | Kubernetes](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_exec/)

[Init Containers | Kubernetes](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

* Init containers always run to completion.
* Each init container must complete successfully before the next one starts.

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

Troubleshooting;

```bash
#if multiple containers exists. -c <container_name>
kubectl logs <pod_name>
kubectl describe pods <pod_name> -n nameSpaceName
```

[kubectl set image | Kubernetes](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_set/kubectl_set_image/)

```bash
kubectl set image pod/podName containerName=nginx:1.19.0-alpine -n nameSpaceName
```

[Define Environment Variables for a Container | Kubernetes](https://kubernetes.io/docs/tasks/inject-data-application/define-environment-variable-container/)

[**Expose Pod Information to Containers Through Environment Variables | Kubernetes**](https://kubernetes.io/docs/tasks/inject-data-application/environment-variable-expose-pod-information/)

[Create static Pods | Kubernetes](https://kubernetes.io/docs/tasks/configure-pod-container/static-pod/) (use minikube ssh to enter)

[Get YAML for deployed Kubernetes services? — Stack Overflow](https://stackoverflow.com/questions/43941772/get-yaml-for-deployed-kubernetes-services)

```bash
kubectl get pod podName -o yaml
```

[Pod Api | Kubernetes](https://kubernetes.io/docs/reference/kubernetes-api/workload-resources/pod-v1/)
