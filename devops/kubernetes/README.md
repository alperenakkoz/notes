# Kubernetes

Mainly from documents. I made this for personal use. You should read the documents

#### [Overview | Kubernetes](https://kubernetes.io/docs/concepts/overview/) <a href="#id-99a1" id="id-99a1"></a>

#### Why you need Kubernetes and what it can do <a href="#id-4414" id="id-4414"></a>

* **Service discovery and load balancing**
* **Storage orchestration**
* **Automated rollouts and rollbacks**
* **Automatic bin packing** : You tell Kubernetes how much CPU and memory (RAM) each container needs. Kubernetes can fit containers onto your nodes to make the best use of your resources.
* **Self-healing**
* **Secret and configuration management**
* **Batch execution** : In addition to services, Kubernetes can manage your batch and CI workloads, replacing containers that fail, if desired.
* **Horizontal scaling**
* **IPv4/IPv6 dual-stack**
* **Designed for extensibility**

#### [What Kubernetes is not](https://kubernetes.io/docs/concepts/overview/#what-kubernetes-is-not) <a href="#b4c9" id="b4c9"></a>

#### [Minikube ](https://minikube.sigs.k8s.io/docs/start/)is used for running k8s locally <a href="#id-440f" id="id-440f"></a>

### Kubernetes Components <a href="#id-98b6" id="id-98b6"></a>

Each server in the cluster is called _**node**_. It can be physical or virtual. The cluster must have _at least one master and one worker node_. Worker nodes has one or more _**pods**_ which holds containers.

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*FpVqckHCG7BUX6bRYNojwg.png" alt="" height="326" width="700"><figcaption><p><a href="https://kubernetes.io/docs/concepts/overview/components/">Kubernetes Components | Kubernetes</a></p></figcaption></figure>

#### Control Plane Components <a href="#bc03" id="bc03"></a>

[**kube-apiserver**](https://kubernetes.io/docs/concepts/architecture/#kube-apiserver) : The core component server that exposes the Kubernetes **HTTP** API.

[**etcd**](https://kubernetes.io/docs/concepts/architecture/#etcd) : Consistent and highly-available **key value store** for all API server data.

[**kube-scheduler**](https://kubernetes.io/docs/concepts/architecture/#kube-scheduler) : Looks for Pods not yet bound to a node, and assigns each Pod to a suitable node.

[**kube-controller-manager**](https://kubernetes.io/docs/concepts/architecture/#kube-controller-manager) : Runs [**controllers**](https://kubernetes.io/docs/concepts/architecture/controller/) **(**&#x61; non-terminating loop that regulates the state of a syste&#x6D;**)** to implement Kubernetes API behavior.

[cloud-controller-manager](https://kubernetes.io/docs/concepts/architecture/#cloud-controller-manager) (optional) : Integrates with underlying cloud provider(s).

#### Node Components <a href="#id-071f" id="id-071f"></a>

[**kubelet**](https://kubernetes.io/docs/concepts/architecture/#kubelet) **: Ensures** that Pods are **running**, including their containers.

[**kube-proxy**](https://kubernetes.io/docs/concepts/architecture/#kube-proxy) (optional) : Maintains network rules on nodes to implement [Services](https://kubernetes.io/docs/concepts/services-networking/service/).

[**Container runtime**](https://kubernetes.io/docs/concepts/architecture/#container-runtime) : Software responsible for running containers.

### Kubernetes API <a href="#id-3bf2" id="id-3bf2"></a>

[The Kubernetes API | Kubernetes](https://kubernetes.io/docs/concepts/overview/kubernetes-api/)

The Kubernetes API lets you query and manipulate the state of objects in Kubernetes. _The core of Kubernetes’ control plane_ is the API server and the HTTP API that it exposes. Users, the different parts of your cluster, and external components all communicate with one another through the API server.

#### [API Versioning | Kubernetes](https://kubernetes.io/docs/reference/using-api/#api-versioning) <a href="#b8e6" id="b8e6"></a>

```bash
kubectl get nodes -o wide
```

[https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_port-forward/)

```bash
  # Listen on ports 5000 and 6000 locally, forwarding data to/from ports 5000 and 6000 in the pod
  kubectl port-forward pod/mypod 5000 6000
  
  # Listen on ports 5000 and 6000 locally, forwarding data to/from ports 5000 and 6000 in a pod selected by the deployment
  kubectl port-forward deployment/mydeployment 5000 6000
  
  # Listen on port 8443 locally, forwarding to the targetPort of the service's port named "https" in a pod selected by the service
  kubectl port-forward service/myservice 8443:https
  
  # Listen on port 8888 locally, forwarding to 5000 in the pod
  kubectl port-forward pod/mypod 8888:5000
  
  # Listen on port 8888 on all addresses, forwarding to 5000 in the pod
  kubectl port-forward --address 0.0.0.0 pod/mypod 8888:5000
  
  # Listen on port 8888 on localhost and selected IP, forwarding to 5000 in the pod
  kubectl port-forward --address localhost,10.19.21.23 pod/mypod 8888:5000
  
  # Listen on a random port locally, forwarding to 5000 in the pod
  kubectl port-forward pod/mypod :5000
```

[https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/)

```bash
  # Wait for the pod "busybox1" to contain the status condition of type "Ready"
  kubectl wait --for=condition=Ready pod/busybox1
```
