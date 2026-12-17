# CRD (Custom Resource Definition)

Source: [Kubernetes Docs — Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

In the Kubernetes API, a **resource** is an endpoint that stores a collection of API objects of a certain kind (for example, the built-in `pods` resource stores `Pod` objects).

- A **Custom Resource (CR)** extends the Kubernetes API so you can define your own API objects in a cluster.
- A **Custom Resource Definition (CRD)** registers new object kinds so `kube-apiserver` automatically creates a RESTful endpoint and handles storage, validation, and lifecycle.
- Combining a CRD with a custom **controller** (reconciliation loop) forms the **Operator pattern**, allowing Kubernetes to manage complex domain-specific applications declaratively.

## Key CRD Fields

| Field | Description |
| --- | --- |
| `metadata.name` | Must follow `<plural>.<group>` (e.g., `crontabs.stable.example.com`). |
| `spec.group` | API group used in the REST path `/apis/<group>/<version>`. |
| `spec.versions` | List of served API versions (`served: true`), with exactly one marked `storage: true`. |
| `spec.versions[*].schema` | OpenAPI v3 structural schema used to validate CR instances (supports **CEL** `x-kubernetes-validations` rules for complex validation without webhooks). |
| `spec.scope` | `Namespaced` (deleted when its namespace is deleted) or `Cluster`. |
| `spec.names` | `plural`, `singular`, `kind` (CamelCase), and optional `shortNames` for `kubectl`. |
| `spec.versions[*].subresources` | Optional `status` and `scale` subresources for controller status updates and HPA support. |

## CRD Manifest

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  # Name must match the spec fields below: <plural>.<group>
  name: crontabs.stable.example.com
spec:
  # Group name for REST API: /apis/<group>/<version>
  group: stable.example.com
  versions:
    - name: v1
      # Enable or disable this version via the served flag
      served: true
      # Exactly one version must be marked as the storage version
      storage: true
      subresources:
        status: {}
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: ["cronSpec", "image"]
              properties:
                cronSpec:
                  type: string
                image:
                  type: string
                replicas:
                  type: integer
                  minimum: 1
                  maximum: 10
            status:
              type: object
              properties:
                lastRunTime:
                  type: string
                  format: date-time
  # Either Namespaced or Cluster
  scope: Namespaced
  names:
    # Plural name used in the URL: /apis/<group>/<version>/<plural>
    plural: crontabs
    # Singular name used as an alias on the CLI and for display
    singular: crontab
    # CamelCased singular type used in manifests
    kind: CronTab
    # Short alias for kubectl
    shortNames:
      - ct
```

## Custom Resource Instance

```yaml
apiVersion: stable.example.com/v1
kind: CronTab
metadata:
  name: my-new-cron-object
spec:
  cronSpec: "* * * * */5"
  image: my-awesome-cron-image
  replicas: 2
```

## Common Commands

```bash
# List installed CRDs
kubectl get crds

# List custom resource instances using the shortName
kubectl get ct

# Inspect the schema of a custom resource
kubectl explain crontab.spec
```
