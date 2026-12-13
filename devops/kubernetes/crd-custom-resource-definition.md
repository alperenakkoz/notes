# CRD (Custom Resource Definition)

Source: [Kubernetes Docs — Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)

In the Kubernetes API, a **resource** is an endpoint that stores a collection of API objects of a certain kind (for example, the built-in `pods` resource stores `Pod` objects).

- A **Custom Resource (CR)** extends the Kubernetes API so you can define your own API objects in a cluster.
- A **Custom Resource Definition (CRD)** registers new object kinds so the Kubernetes API server creates a RESTful endpoint and handles their storage and lifecycle automatically.
- CRDs can be scoped to either `Cluster` or `Namespaced`. Deleting a namespace also deletes all namespaced custom objects inside it.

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
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              properties:
                cronSpec:
                  type: string
                image:
                  type: string
                replicas:
                  type: integer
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
apiVersion: "stable.example.com/v1"
kind: CronTab
metadata:
  name: my-new-cron-object
spec:
  cronSpec: "* * * * */5"
  image: my-awesome-cron-image
```
