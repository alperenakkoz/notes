# Service

Expose an application running in your cluster behind a single outward-facing endpoint, even when the workload is split across multiple backends.

You can run code in Pods, whether this is a code designed for a cloud-native world, or an older app you’ve containerized. You use a Service to make that set of Pods available on the network so that clients can interact with it.

The Service API, part of Kubernetes, is an abstraction to help you expose groups of Pods over a network. Each Service object defines a logical set of endpoints (usually these endpoints are Pods) along with a policy about how to make those pods accessible.

The set of Pods targeted by a Service is usually determined by a [selector](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/) that you define. To learn about other ways to define Service endpoints, see [Services _without_ selectors](https://kubernetes.io/docs/concepts/services-networking/service/#services-without-selectors).

#### Service types <a href="#fe60" id="fe60"></a>

[`ClusterIP`](https://kubernetes.io/docs/concepts/services-networking/service/#type-clusterip) : Exposes the Service on a cluster-internal IP. Choosing this value makes the Service _only reachable from within the cluster_. This is the **default** that is used if you don’t explicitly specify a `type` for a Service. You can expose the Service to the public internet using an [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) or a [Gateway](https://gateway-api.sigs.k8s.io/).

[`NodePort`](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport) : Exposes the Service _on each Node’s IP at a static port_ (the `NodePort`). To make the node port available, Kubernetes sets up a cluster IP address, the same as if you had requested a Service of `type: ClusterIP`.

[`LoadBalancer`](https://kubernetes.io/docs/concepts/services-networking/service/#loadbalancer) : _Exposes the Service externally using an external load balancer_. Kubernetes does not directly offer a load balancing component; you must provide one, or you can integrate your Kubernetes cluster with a cloud provider.

[`ExternalName`](https://kubernetes.io/docs/concepts/services-networking/service/#externalname) : Maps the Service to the contents of the `externalName` field (for example, to the hostname `api.foo.bar.example`). The mapping configures your cluster's DNS server to return a `CNAME` record with that external hostname value. No proxying of any kind is set up.

**Headless Services** : Sometimes you don’t need load-balancing and a single Service IP. In this case, you can create what are termed _headless Services._ To define a headless Service, you make a Service with `.spec.type` set to ClusterIP (which is also the default for `type`), and you additionally set `.spec.clusterIP` to None.

How DNS is automatically configured depends on whether the Service has selectors defined:

#### With selectors <a href="#id-16c4" id="id-16c4"></a>

For headless Services that define selectors, the endpoints controller creates **EndpointSlices** in the Kubernetes API, and modifies the DNS configuration to return A or AAAA records (IPv4 or IPv6 addresses) **that point directly** to the Pods backing the Service.

#### Without selectors <a href="#adc4" id="adc4"></a>

When you define a headless Service without a selector, the `port` must match the `targetPort`.

The DNS system looks for and configures either:

* DNS CNAME records for [`type: ExternalName`](https://kubernetes.io/docs/concepts/services-networking/service/#externalname) Services.
* DNS A / AAAA records for all IP addresses of the Service’s ready endpoints, for all Service types other than `ExternalName`.

#### Manifest <a href="#id-0ed0" id="id-0ed0"></a>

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

[**How to find the url of a service in kubernetes? — Stack Overflow**](https://stackoverflow.com/questions/59558303/how-to-find-the-url-of-a-service-in-kubernetes)

```bash
<service-name>.<namespace>.svc.cluster.local:<service-port>
```

<br>
