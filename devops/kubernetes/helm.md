# Helm

**Helm** is the package manager for Kubernetes. It packages pre-configured Kubernetes resources into **Charts**—reusable bundles consisting of:

- A package description (`Chart.yaml`)
- Default configuration (`values.yaml`)
- Go templates (`templates/`) that render into Kubernetes manifests

Sources: [Helm Docs — Charts](https://helm.sh/docs/topics/charts/) | [Helm OCI Registries](https://helm.sh/docs/topics/registries/) | [Helm GitHub](https://github.com/helm/helm)

## Why Use Helm?

- Discover and deploy [community and vendor software packaged as Helm Charts](https://artifacthub.io/packages/search?kind=0)
- Package and share your own applications across environments (dev, staging, prod)
- Create reproducible, versioned releases of Kubernetes applications
- Manage templated manifests cleanly with `values.yaml` overrides
- Track, upgrade, diff, and roll back Kubernetes releases

## Helm Versions (v3 vs. v4)

| Version | Status | Highlights |
| --- | --- | --- |
| **Helm 4** *(released Nov 2025)* | Current GA | Defaults to **Server-Side Apply (SSA)** for installs, adds **WebAssembly (Wasm) plugins**, requires post-renderers as registered plugins, and enhances OCI digest & caching support. Existing Chart API `v2` charts remain compatible. |
| **Helm 3** | Maintenance *(feature freeze Sept 2026; EOL Feb 2027)* | Widely deployed; client-side 3-way merge apply. Plan migrations to Helm 4 for CLI/SDK and CI/CD pipelines. |

> **Note:** Existing Helm 3 charts (`apiVersion: v2` in `Chart.yaml`) work in Helm 4 without rewriting templates, though some CLI flags, plugins, and SDK calls changed.

## Chart Directory Structure

```text
my-app/
  Chart.yaml          # Metadata about the chart
  LICENSE             # OPTIONAL: Plain text license file
  README.md           # OPTIONAL: Human-readable README
  values.yaml         # Default configuration values for this chart
  values.schema.json  # OPTIONAL: JSON Schema validating values.yaml
  charts/             # Subcharts this chart depends on
  crds/               # Custom Resource Definitions
  templates/          # Templates rendered with values into K8s manifests
  templates/NOTES.txt # OPTIONAL: Short post-install usage notes
```

## `Chart.yaml` Reference

| Field | Required | Description |
| --- | --- | --- |
| `apiVersion` | Yes | Chart API version (`v2` for Helm 3 & 4). |
| `name` | Yes | Name of the chart. |
| `version` | Yes | SemVer 2 version of the chart itself (e.g., `1.2.0`). |
| `appVersion` | No | Version of the application packaged by the chart (quote as a string, e.g., `"2.4.1"`). |
| `type` | No | `application` *(default)* or `library` (provides reusable template helpers only). |
| `kubeVersion` | No | SemVer range of compatible Kubernetes versions (e.g., `>=1.30.0-0`). |
| `dependencies` | No | List of subcharts (`name`, `version`, `repository`, `condition`, `tags`, `alias`). |
| `deprecated` | No | Boolean marking whether the chart is deprecated. |

```yaml
apiVersion: v2
name: my-app
description: A Helm chart for my-app
type: application
version: 0.1.0
appVersion: "1.0.0"
kubeVersion: ">=1.30.0-0"
dependencies:
  - name: redis
    version: "20.x.x"
    repository: "oci://registry-1.docker.io/bitnamicharts"
    condition: redis.enabled
```

## OCI Registries vs. Classic Chart Repositories

Modern Helm workflows increasingly distribute charts via **OCI-compliant container registries** (`oci://...`, such as GHCR, ECR, GAR, ACR, or Docker Hub) rather than traditional HTTP `index.yaml` chart repositories—reusing the same registry auth, signing, and mirroring infrastructure as container images.

```bash
# Authenticate to an OCI registry (Helm 4 takes the registry hostname)
helm registry login ghcr.io -u <username>

# Package and push a chart to an OCI registry
helm package ./my-app
helm push my-app-0.1.0.tgz oci://ghcr.io/my-org/charts

# Install or upgrade directly from an OCI registry (no `helm repo add` needed)
helm upgrade --install my-release oci://ghcr.io/my-org/charts/my-app \
  --version 0.1.0 \
  --namespace prod --create-namespace \
  -f values-prod.yaml
```

## Common Helm Commands

```bash
# Classic chart repositories
helm search hub wordpress
helm repo add <name> <url>
helm repo update
helm search repo <name>

# Render templates locally without installing (useful for debugging / GitOps)
helm template my-release ./my-app -f values-prod.yaml

# Install or idempotently upgrade a release
helm upgrade --install my-release ./my-app -n default -f values.yaml

# Inspect releases, history, and roll back
helm list -A
helm history my-release
helm rollback my-release 1

# Uninstall a release
helm uninstall my-release
```
