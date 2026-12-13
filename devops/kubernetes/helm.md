# Helm

**Helm** is a package manager for Kubernetes that manages **Charts**—packages of pre-configured Kubernetes resources consisting of:

- A package description (`Chart.yaml`)
- One or more templates that render Kubernetes manifest files

Sources: [Helm Docs — Charts](https://helm.sh/docs/topics/charts/) | [freeCodeCamp — What is a Helm Chart?](https://www.freecodecamp.org/news/what-is-a-helm-chart-tutorial-for-kubernetes-beginners/) | [Helm GitHub README](https://github.com/helm/helm/blob/main/README.md)

Use Helm to:

- Find and deploy [popular software packaged as Helm Charts](https://artifacthub.io/packages/search?kind=0)
- Share your own applications as Helm Charts
- Create reproducible builds of Kubernetes applications
- Manage templated Kubernetes manifests cleanly
- Track, upgrade, and roll back Helm releases

## Chart Directory Structure

```text
wordpress/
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

```yaml
apiVersion: The chart API version (required)
name: The name of the chart (required)
version: A SemVer 2 version (required)
kubeVersion: A SemVer range of compatible Kubernetes versions (optional)
description: A single-sentence description of this project (optional)
type: The type of the chart (optional)
keywords:
  - A list of keywords about this project (optional)
home: The URL of this project's home page (optional)
sources:
  - A list of URLs to source code for this project (optional)
dependencies: # A list of the chart requirements (optional)
  - name: The name of the chart (nginx)
    version: The version of the chart ("1.2.3")
    repository: (optional) The repository URL ("https://example.com/charts") or alias ("@repo-name")
    condition: (optional) A YAML path resolving to a boolean, used for enabling/disabling charts (e.g. subchart1.enabled)
    tags: # (optional)
      - Tags can be used to group charts for enabling/disabling together
    import-values: # (optional)
      - ImportValues holds the mapping of source values to parent key to be imported
    alias: (optional) Alias to be used for the chart (useful when adding the same chart multiple times)
maintainers: # (optional)
  - name: The maintainer's name (required for each maintainer)
    email: The maintainer's email (optional for each maintainer)
    url: A URL for the maintainer (optional for each maintainer)
icon: A URL to an SVG or PNG image to be used as an icon (optional)
appVersion: The version of the app that this contains (optional; quotes recommended)
deprecated: Whether this chart is deprecated (optional, boolean)
annotations:
  example: A list of annotations keyed by name (optional)
```

## Common Helm Commands

```bash
helm search hub wordpress
helm repo add <name> <url>
helm search repo <name>
helm install happy-panda bitnami/wordpress
helm list
helm uninstall happy-panda
```
