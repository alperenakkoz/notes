# Pipeline Artifacts

**Pipeline artifacts** are files or packages produced by a CI/CD pipeline—such as compiled binaries, container images, Helm charts, SBOMs, test reports, or language packages.

## Artifact Storage

An **artifact repository** acts as both a source of dependencies needed during a build and a destination for build outputs ready to be promoted to testing, staging, or production environments.

Key capabilities:
* Fully traceable builds
* Artifact search and metadata lookup
* Artifact promotion and lifecycle management

### Repository Categories

| Repository Type | Role |
| --- | --- |
| **Local** | Stores internally built packages and artifacts (often split into immutable **Release** and mutable **Snapshot** repositories). |
| **Remote (Proxy)** | Proxies and caches external public registries to improve build speed and reliability. |
| **Virtual (Group)** | Aggregates multiple local and remote repositories behind a single unified URL. |

## Artifact Management Tools

Artifact managers centralize storage, organization, and distribution of build outputs and dependencies. Core functions include:
* **Versioning**: Tracks versions and build metadata.
* **Retention**: Automatically cleans up old or unused artifacts.
* **Access control**: Manages read/write permissions.
* **License & security screening**: Restricts deployments to approved, compliant artifacts.
* **Caching & performance**: Speeds up dependency downloads compared to fetching from public registries every time.

### GAV Coordinates (Maven)

Tools like Maven identify dependencies using **GAV** coordinates:
* `groupId`: Logical organization/namespace (e.g., `org.apache.maven`).
* `artifactId`: Name of the library or application (unique within its `groupId`).
* `version`: Specific release or snapshot version.
* `packaging`: Artifact format (e.g., `jar`, `war`, `pom`).

### Common Tools

| Category | Tools |
| --- | --- |
| **Self-hosted / Universal** | JFrog Artifactory, Sonatype Nexus Repository, Harbor (OCI/containers) |
| **Platform-integrated** | GitHub Packages & Container Registry (`ghcr.io`), GitLab Package & Container Registry |
| **Cloud-managed** | AWS CodeArtifact, Amazon ECR, Google Artifact Registry, Azure Artifacts / ACR |
| **Ecosystem-specific** | Docker Hub, NuGet, npm, PyPI |

## Container & OCI Registries

A **container registry** (such as Docker Hub, `ghcr.io`, ECR, or Harbor) stores container images organized into repositories, where each repository holds tagged versions (and immutable SHA-256 digests) of an image. Modern **OCI-compliant registries** can also store non-image artifacts such as Helm charts, WebAssembly modules, SBOMs, and cryptographic signatures.

Integrated with CI/CD, a commit to version control triggers the pipeline to build, scan, sign, and push a new image to the registry, making it immediately available for deployment across servers or clusters.
