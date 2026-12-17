# Resource Management & Dynamic Resource Allocation (ResourceClaims)

Sources: [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) | [Dynamic Resource Allocation (DRA)](https://kubernetes.io/docs/concepts/scheduling-eviction/dynamic-resource-allocation/)

Kubernetes provides two complementary mechanisms for allocating compute and hardware resources to Pods:

1. **Resource Requests & Limits** (`resources.requests` / `resources.limits`): Standard model for countable compute resources (CPU, memory, ephemeral storage).
2. **Dynamic Resource Allocation (DRA) & `ResourceClaim`** (`resource.k8s.io/v1`, GA in Kubernetes 1.34): Modern, structured model for specialized devices such as GPUs, TPUs, FPGAs, and high-performance NICs.

## Requests vs. Limits (CPU & Memory)

| Concept | Enforced By | Behavior |
| --- | --- | --- |
| **Requests** | `kube-scheduler`, `kubelet` | Guaranteed minimum capacity used to select a node. Containers may burst above their request if the node has spare capacity. |
| **CPU Limits** | Linux kernel (`cgroups`) | Hard ceiling enforced via **CPU throttling** (containers are slowed down, never killed). |
| **Memory Limits** | Linux kernel (`cgroups`) | Hard ceiling—exceeding it triggers an **OOM kill** (`OOMKilled`). Pods exceeding their *request* may also be evicted under node memory pressure. |

### Quality of Service (QoS) Classes

Kubernetes assigns a QoS class based on requests and limits, which determines eviction priority under resource pressure:

| QoS Class | Condition | Eviction Priority |
| --- | --- | --- |
| **`Guaranteed`** | Every container sets both CPU and memory `requests == limits`. | Evicted last. |
| **`Burstable`** | At least one container sets a CPU or memory request or limit, not meeting `Guaranteed`. | Evicted after `BestEffort`. |
| **`BestEffort`** | No container specifies any CPU or memory request or limit. | Evicted first. |

### Example Manifest (Container & Pod-Level Resources)

> **Note:** Container-level `resources` work in all Kubernetes versions, and **in-place vertical Pod resizing** for containers graduated to GA in Kubernetes 1.35. **Pod-level `spec.resources`** (sharing a resource budget across containers in a Pod) graduated to Beta (enabled by default) in Kubernetes 1.34 and GA in 1.38.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-resources-demo
spec:
  # Optional Pod-level resource budget shared across containers
  resources:
    requests:
      cpu: "1"
      memory: "100Mi"
    limits:
      cpu: "1"
      memory: "200Mi"
  containers:
    - name: app
      image: nginx:1.27
      resources:
        requests:
          cpu: "500m"
          memory: "50Mi"
        limits:
          cpu: "500m"
          memory: "100Mi"
    - name: helper
      image: busybox:1.36
      command: ["sleep", "infinity"]
```

## Dynamic Resource Allocation (DRA) & `ResourceClaim`

**Dynamic Resource Allocation (DRA)** (`resource.k8s.io/v1`, **GA in Kubernetes 1.34**) replaces opaque integer extended resources (like `nvidia.com/gpu: 1`) with a declarative, attribute-based API for requesting and sharing hardware devices—similar in ergonomics to how PVCs request storage.

| DRA Object | Role |
| --- | --- |
| **`ResourceSlice`** | Published by node DRA drivers to advertise available hardware devices and their attributes (model, VRAM, topology, driver version). |
| **`DeviceClass`** | Cluster-scoped class defined by administrators (analogous to `StorageClass`) selecting matching devices via CEL expressions and default driver config. |
| **`ResourceClaim`** | Namespaced request for one or more devices; can be shared across containers or Pods. |
| **`ResourceClaimTemplate`** | Template referenced by a Pod or workload controller so each Pod gets its own dynamically created `ResourceClaim`. |

### Requests/Limits vs. DRA `ResourceClaim`

| Aspect | `resources.requests` / `limits` | DRA (`ResourceClaim`) |
| --- | --- | --- |
| **Best For** | CPU, memory, ephemeral storage | GPUs, TPUs, FPGAs, SR-IOV NICs, custom hardware |
| **Selection** | Opaque integer counts only | Rich CEL filtering on device attributes (VRAM, architecture, interconnect) |
| **Device Sharing & Config** | Limited | Native cross-container/Pod sharing and vendor driver parameters |

### DRA Example (`ResourceClaimTemplate` + Pod)

```yaml
apiVersion: resource.k8s.io/v1
kind: ResourceClaimTemplate
metadata:
  name: gpu-claim-template
spec:
  spec:
    devices:
      requests:
        - name: gpu
          exactly:
            deviceClassName: gpu.example.com
            selectors:
              - cel:
                  expression: "device.attributes['gpu.example.com'].memory >= quantity('16Gi')"
---
apiVersion: v1
kind: Pod
metadata:
  name: ml-training-pod
spec:
  resourceClaims:
    - name: my-gpu
      resourceClaimTemplateName: gpu-claim-template
  containers:
    - name: trainer
      image: my-ml-image:latest
      resources:
        claims:
          - name: my-gpu
```
