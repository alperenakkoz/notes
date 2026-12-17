# Service

Source: [Kubernetes Docs — Service](https://kubernetes.io/docs/concepts/services-networking/service/)

A **Service** (`v1`) exposes a logical set of [Pods](./pods.md) behind a single stable virtual IP and DNS name, decoupling clients from ephemeral Pod IPs. Target Pods are typically selected via a [label selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) (see also [Services *without* selectors](https://kubernetes.io/docs/concepts/services-networking/service/#services-without-selectors)).

Kubernetes tracks Service backend Pod IPs using **`EndpointSlice`** objects (`discovery.k8s.io/v1`), which replaced the legacy `Endpoints` API for better scalability and dual-stack IPv4/IPv6 support.

## Service Types

| Type | Reachability | Behavior & Typical Use Case |
| --- | --- | --- |
| [**`ClusterIP`**](https://kubernetes.io/docs/concepts/services-networking/service/#type-clusterip) *(default)* | Internal to the cluster | Assigns a cluster-internal virtual IP. Pair with [Gateway API](https://gateway-api.sigs.k8s.io/) or [Ingress](./ingress.md) for external HTTP(S) access. |
| [**`NodePort`**](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) | External via `<NodeIP>:<NodePort>` | Opens a static port (default range `30000–32767`) on every node, forwarding to a backing `ClusterIP`. |
| [**`LoadBalancer`**](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer) | External via cloud/external LB | Provisions an external load balancer (via `cloud-controller-manager` or MetalLB/Cilium on bare metal). |
| [**`ExternalName`**](https://kubernetes.io/docs/concepts/services-networking/service/#externalname) | Internal DNS alias | Maps the Service to an external hostname via a DNS `CNAME` record (no proxying or selectors). |

## Headless Services

When you do not need load balancing or a single virtual IP (for example, with [StatefulSets](./statefulsets.md) or peer-to-peer service discovery), create a **headless Service** by setting `.spec.clusterIP: None` (with `type: ClusterIP`).

- **With selectors**: The controller creates **EndpointSlices** and Cluster DNS returns `A`/`AAAA` records pointing **directly** to each ready backing Pod's IP.
- **Without selectors**: `port` must match `targetPort`. DNS returns `CNAME` records for `ExternalName` Services, or `A`/`AAAA` records for manually created `EndpointSlice` IPs.

## Manifest Example

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app.kubernetes.io/name: proxy
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
          name: http-web-svc
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: proxy
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: http-web-svc
```

## Cluster DNS Format

```text
<service-name>.<namespace>.svc.cluster.local:<service-port>
```

## Common Commands

```bash
# List Services and their EndpointSlices
kubectl get svc
kubectl get endpointslices -l kubernetes.io/service-name=nginx-service

# Inspect Service routing and backend endpoints
kubectl describe svc nginx-service
```

Related: [How to find the URL of a Service in Kubernetes — Stack Overflow](https://stackoverflow.com/questions/59558303/how-to-find-the-url-of-a-service-in-kubernetes)
