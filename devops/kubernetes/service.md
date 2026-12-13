# Service

Source: [Kubernetes Docs — Service](https://kubernetes.io/docs/concepts/services-networking/service/)

A **Service** exposes a logical set of Pods behind a single stable network endpoint, decoupling clients from ephemeral Pod IPs. Target Pods are typically chosen via a [label selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) (see also [Services *without* selectors](https://kubernetes.io/docs/concepts/services-networking/service/#services-without-selectors)).

## Service Types

- [**`ClusterIP`**](https://kubernetes.io/docs/concepts/services-networking/service/#type-clusterip) *(default)*: Exposes the Service on a cluster-internal IP, reachable only from inside the cluster. Pair with an [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) or [Gateway](https://gateway-api.sigs.k8s.io/) for external HTTP(S) access.
- [**`NodePort`**](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport): Exposes the Service on each node's IP at a static port (backed by a `ClusterIP`).
- [**`LoadBalancer`**](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer): Exposes the Service externally via an external/cloud load balancer.
- [**`ExternalName`**](https://kubernetes.io/docs/concepts/services-networking/service/#externalname): Maps the Service to an external hostname via a DNS `CNAME` record (no proxying).

## Headless Services

When you don't need load balancing or a single Service IP, create a **headless Service** by setting `.spec.clusterIP: None` (with `type: ClusterIP`).

### With Selectors

The endpoints controller creates **EndpointSlices** and configures DNS to return `A`/`AAAA` records pointing **directly** to the backing Pods.

### Without Selectors

`port` must match `targetPort`. DNS returns:
- `CNAME` records for [`type: ExternalName`](https://kubernetes.io/docs/concepts/services-networking/service/#externalname) Services.
- `A`/`AAAA` records for all ready endpoint IPs for other Service types.

## Manifest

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
      image: nginx:stable
      ports:
        - containerPort: 80
          name: http-web-svc
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app.kubernetes.io/name: proxy
  ports:
    - name: name-of-service-port
      protocol: TCP
      port: 80
      targetPort: http-web-svc
```

## Cluster DNS Format

```text
<service-name>.<namespace>.svc.cluster.local:<service-port>
```

Related: [How to find the URL of a Service in Kubernetes — Stack Overflow](https://stackoverflow.com/questions/59558303/how-to-find-the-url-of-a-service-in-kubernetes)
