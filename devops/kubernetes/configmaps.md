# ConfigMaps

Source: [Kubernetes Docs — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)

A **ConfigMap** is an API object used to store **non-confidential** data in **key-value pairs**, keeping configuration separate from container images and application code. [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) can consume ConfigMaps as environment variables, command-line arguments, or configuration files in a [volume](https://kubernetes.io/docs/concepts/storage/volumes/).

> **Note:** A ConfigMap cannot exceed **1 MiB**. For larger datasets, mount a volume or use a database or file service. Never store passwords, tokens, or keys in a ConfigMap—use a [Secret](./secrets.md) instead.

## Key Properties

- Has optional `data` (UTF-8 strings) and `binaryData` (base64-encoded binary data) fields.
- Keys must contain only alphanumeric characters, `-`, `_`, or `.`, and keys in `data` and `binaryData` must not overlap.
- The ConfigMap name must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).
- **Immutable ConfigMaps**: Setting `immutable: true` prevents accidental modifications and reduces load on `kube-apiserver` by disabling watch requests for that ConfigMap. To change an immutable ConfigMap, delete and recreate it (or create a versioned one).

## Ways to Consume a ConfigMap in a Pod

| Method | Auto-Updates When ConfigMap Changes? | Typical Use Case |
| --- | --- | --- |
| **Volume mount** (`volumes` + `volumeMounts`) | Yes *(eventually synced, unless `subPath` is used)* | Application config files (`.properties`, `.yaml`, `.json`) |
| **Environment variables** (`env` / `envFrom`) | No *(requires Pod restart)* | Simple key-value settings (`LOG_LEVEL`, feature flags) |
| **Container `command` / `args`** | No *(requires Pod restart)* | Passing CLI flags from env vars |
| **Kubernetes API** | Real-time via watch | Apps designed to read ConfigMaps directly from the API server |

## Manifest Example

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: game-demo
immutable: false
data:
  # Property-like keys; each key maps to a simple value
  player_initial_lives: "3"
  ui_properties_file_name: "user-interface.properties"

  # File-like keys
  game.properties: |
    enemy.types=aliens,monsters
    player.maximum-lives=5
  user-interface.properties: |
    color.good=purple
    color.bad=yellow
    allow.textmode=true
```

### Consuming in a Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-demo-pod
spec:
  containers:
    - name: demo
      image: busybox:1.36
      command: ["sleep", "3600"]
      envFrom:
        - configMapRef:
            name: game-demo
      volumeMounts:
        - name: config
          mountPath: /etc/config
          readOnly: true
  volumes:
    - name: config
      configMap:
        name: game-demo
        items:
          - key: game.properties
            path: game.properties
```

## Common Commands

```bash
# Create from literal key-value pairs
kubectl create configmap app-config --from-literal=LOG_LEVEL=info --from-literal=PORT=8080

# Create from a file or directory
kubectl create configmap app-config --from-file=config.yaml

# Inspect a ConfigMap
kubectl describe configmap game-demo
```
