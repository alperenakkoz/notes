# ConfigMaps

Source: [Kubernetes Docs — ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)

A **ConfigMap** is an API object used to store **non-confidential** data in **key-value pairs**, keeping configuration separate from application code. [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) can consume ConfigMaps as environment variables, command-line arguments, or configuration files in a [volume](https://kubernetes.io/docs/concepts/storage/volumes/).

> **Info:** A ConfigMap cannot exceed **1 MiB**. For larger datasets, mount a volume or use a database or file service.

- A ConfigMap has optional `data` (UTF-8 strings) and `binaryData` (base64-encoded binary data) fields.
- Keys must contain only alphanumeric characters, `-`, `_`, or `.`, and keys in `data` and `binaryData` must not overlap.
- The ConfigMap name must be a valid [DNS subdomain name](https://kubernetes.io/docs/concepts/overview/working-with-objects/names/#dns-subdomain-names).

## Ways to Consume a ConfigMap in a Pod

1. Inside a container's `command` and `args`
2. As environment variables for a container
3. As read-only files mounted in a volume
4. Directly via the Kubernetes API from application code running inside the Pod

## Manifest

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: game-demo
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
