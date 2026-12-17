# Ingress

Source: [Kubernetes Docs — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) | [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)

**Ingress** (`networking.k8s.io/v1`) is an API object that manages external HTTP and HTTPS access to Services in a cluster, routing traffic to backends based on hostnames, paths, and TLS rules.

> **Warning:** The Ingress API is **feature-frozen** (not removed, but receiving no new features), and the community-maintained **`kubernetes/ingress-nginx` controller reached End-of-Life in March 2026** (archived with no further security patches). For new deployments and migrations, Kubernetes recommends the **[Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)**.

## What Is Ingress?

[Ingress](https://kubernetes.io/docs/reference/kubernetes-api/service-resources/ingress-v1/) exposes HTTP and HTTPS routes from outside the cluster to [Services](./service.md) inside the cluster.

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*cYG6wZ5DXqjcKVtFf13reQ.png" alt="Ingress routing external traffic to cluster Services" height="251" width="700"><figcaption></figcaption></figure>

- Provides externally reachable URLs, load balancing, SSL/TLS termination, and name-based virtual hosting.
- Fulfilled by an [Ingress controller](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) deployed in the cluster.
- Does **not** expose arbitrary ports or non-HTTP/HTTPS protocols—use `Service` (`NodePort` / `LoadBalancer`) or Gateway API (`TCPRoute` / `UDPRoute`) for those.

## Manifest Example

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
spec:
  ingressClassName: example-class
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /testpath
            pathType: Prefix
            backend:
              service:
                name: test
                port:
                  number: 80
```

## Ingress Rules & Path Types

Each HTTP rule contains:

- **Host** *(optional)*: Exact match (e.g., `foo.bar.com`) or wildcard (e.g., `*.foo.com`).
- **Paths**: Each path maps to a backend (`service.name` + `service.port.name` or `service.port.number`, or a [custom resource backend](https://kubernetes.io/docs/concepts/services-networking/ingress/#resource-backend)). Both host and path must match for traffic to be routed to the backend.
- **`defaultBackend`**: Handles requests that do not match any rule's host or path. Usually configured globally on the controller; required if `.spec.rules` is omitted.

| `pathType` | Matching Behavior |
| --- | --- |
| **`Exact`** | Matches the URL path exactly (case-sensitive). |
| **`Prefix`** | Matches URL path prefixes split by `/` element-by-element (case-sensitive). |
| **`ImplementationSpecific`** | Matching behavior is left to the `IngressClass` controller. |

See [Path types examples](https://kubernetes.io/docs/concepts/services-networking/ingress/#examples).

## `IngressClass`

Each Ingress should reference an `IngressClass` (via `.spec.ingressClassName`) specifying which controller implements it and optional controller-specific `.spec.parameters`.

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: external-lb
spec:
  controller: example.com/ingress-controller
  parameters:
    apiGroup: k8s.example.com
    kind: IngressParameters
    name: external-lb
```

> **Note:** Depending on your Ingress controller, `.spec.parameters` can be scoped cluster-wide or to a single namespace.

## Common Ingress Patterns

- **Single Service** (`defaultBackend`)
- **Simple fanout**

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*1Ve6hmlsVE-3U037Zl7vUw.png" alt="Simple fanout Ingress routing different paths to separate Services" height="343" width="700"><figcaption></figcaption></figure>

- **Name-based virtual hosting**

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*MK4pdgjM1SDrYpr_CxSwTg.png" alt="Name-based virtual hosting Ingress routing different hostnames to separate Services" height="321" width="700"><figcaption></figcaption></figure>

- **TLS termination** (via `.spec.tls` referencing a `kubernetes.io/tls` Secret)
- **Load balancing**

## Ingress Controllers & `ingress-nginx` Retirement

Unlike built-in controllers in `kube-controller-manager`, an Ingress controller is **not** started automatically with a cluster—you must deploy at least one for Ingress resources to work.

- **Retired:** The community [`kubernetes/ingress-nginx`](https://github.com/kubernetes/ingress-nginx) project ended maintenance in **March 2026** and is archived with no further bug or CVE fixes. *(Note: F5's separate `nginxinc/kubernetes-ingress` and **NGINX Gateway Fabric** are distinct projects that remain maintained.)*
- **Maintained cloud & third-party controllers:** [AWS Load Balancer Controller](https://github.com/kubernetes-sigs/aws-load-balancer-controller), [GCE Ingress](https://git.k8s.io/ingress-gce), Traefik, HAProxy, and Gateway API implementations listed below.

## Modern Successor: Gateway API

The **Gateway API** is the official successor to Ingress, replacing controller-specific annotation sprawl with expressive, role-oriented CRDs:

| Feature | Ingress (`networking.k8s.io/v1`) | Gateway API (`gateway.networking.k8s.io/v1`) |
| --- | --- | --- |
| **API Status** | Feature-frozen | Actively developed standard |
| **Role Separation** | Single resource for infra + app teams | Split across `GatewayClass` (infra), `Gateway` (cluster ops), and `HTTPRoute` / `GRPCRoute` (app devs) |
| **Advanced Routing** | Requires vendor-specific annotations | Native traffic splitting/weights, header/query matching, request mirroring, URL rewrites |
| **Cross-Namespace** | Not supported natively | Explicitly controlled via `ReferenceGrant` |
| **Protocols** | HTTP/HTTPS only | HTTP, HTTPS, gRPC, TLS, TCP, UDP |
| **Popular Implementations** | Traefik, HAProxy, AWS ALB, GCE | Envoy Gateway, Cilium, NGINX Gateway Fabric, Kong, Istio, Traefik |

## Troubleshooting

```bash
kubectl describe ingress <ingress-name>
kubectl get ingressclass
kubectl -n <namespace> get service <service-name>
curl -H "Host: app.example.com" http://<address>/testpath
```
