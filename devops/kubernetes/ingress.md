# Ingress

Source: [Kubernetes Docs — Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)

**Ingress** is an API object that manages external HTTP and HTTPS access to Services in a cluster, routing traffic to backends based on hostnames, paths, and TLS rules.

> **Info:** Ingress is feature-frozen. New routing features are being developed in the [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/).

## What Is Ingress?

[Ingress](https://kubernetes.io/docs/reference/generated/kubernetes-api/v1.32/#ingress-v1-networking-k8s-io) exposes HTTP and HTTPS routes from outside the cluster to [Services](https://kubernetes.io/docs/concepts/services-networking/service/) inside the cluster.

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*cYG6wZ5DXqjcKVtFf13reQ.png" alt="" height="251" width="700"><figcaption></figcaption></figure>

- Provides externally reachable URLs, load balancing, SSL/TLS termination, and name-based virtual hosting.
- Fulfilled by an [Ingress controller](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/) (e.g., NGINX, AWS Load Balancer Controller, GCE).
- Does **not** expose arbitrary ports or non-HTTP/HTTPS protocols—use `Service.type=NodePort` or `Service.type=LoadBalancer` for those.

## Manifest

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: minimal-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx-example
  rules:
    - http:
        paths:
          - path: /testpath
            pathType: Prefix
            backend:
              service:
                name: test
                port:
                  number: 80
```

## Ingress Rules

Each HTTP rule contains:

- **Host** *(optional)*: Exact match (e.g., `foo.bar.com`) or wildcard (e.g., `*.foo.com`).
- **Paths**: Each path maps to a backend (`service.name` + `service.port.name` or `service.port.number`, or a [custom resource backend](https://kubernetes.io/docs/concepts/services-networking/ingress/#resource-backend)). Both host and path must match for traffic to be routed to the backend.

## `defaultBackend`

Handles requests that do not match any rule's host or path. Usually configured globally on the Ingress controller rather than in individual Ingress resources. If `.spec.rules` is omitted, `.spec.defaultBackend` must be specified.

## Path Types

- **`ImplementationSpecific`**: Matching behavior is left to the `IngressClass`.
- **`Exact`**: Matches the URL path exactly (case-sensitive).
- **`Prefix`**: Matches URL path prefixes split by `/` element-by-element (case-sensitive).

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

> **Info:** Depending on your Ingress controller, `.spec.parameters` can be scoped cluster-wide or to a single namespace.

## Types of Ingress

- **Single Service** (`defaultBackend`)
- **Simple fanout**

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*1Ve6hmlsVE-3U037Zl7vUw.png" alt="" height="343" width="700"><figcaption></figcaption></figure>

- **Name-based virtual hosting**

<figure><img src="https://miro.medium.com/v2/resize:fit:700/1*MK4pdgjM1SDrYpr_CxSwTg.png" alt="" height="321" width="700"><figcaption></figcaption></figure>

- **TLS**
- **Load Balancing**

## [Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)

Unlike built-in controllers in `kube-controller-manager`, an Ingress controller is **not** started automatically with a cluster—you must deploy at least one for Ingress resources to work.

Kubernetes officially maintains [AWS](https://github.com/kubernetes-sigs/aws-load-balancer-controller#readme), [GCE](https://git.k8s.io/ingress-gce/README.md#readme), and [NGINX](https://git.k8s.io/ingress-nginx/README.md#readme) Ingress controllers.

## Troubleshooting

```bash
kubectl describe ingress <ingress-name>
kubectl get ingressclass
kubectl -n <namespace> get service <service-name>
curl <address>
```
