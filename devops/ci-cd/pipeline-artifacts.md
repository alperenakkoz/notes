# Pipeline Artifacts

**Pipeline artifacts** are files or packages produced by a CI/CD pipeline (such as compiled binaries, container images, test reports, or packages).

## Artifact Storage

An **artifact repository** acts as both a source of dependencies needed during a build and a destination for build outputs ready to be deployed to testing, staging, or production environments.

Key capabilities:
* Fully traceable builds
* Artifact search and metadata lookup
* Artifact promotion and lifecycle management

Repository categories:
* **Local repository**: Stores internally built packages and artifacts.
* **Remote repository**: Proxies and caches external repositories (often split into immutable **Release** and mutable **Snapshot** repositories).
* **Virtual repository**: Aggregates multiple local and remote repositories behind a single URL.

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

Self-hosted / general-purpose:
* JFrog Artifactory
* Sonatype Nexus Repository
* GitLab Package Registry
* NuGet

Cloud-hosted:
* AWS CodeArtifact
* GitHub Packages
* Docker Hub

## Docker Registry

A **Docker registry** stores container images organized into repositories, where each repository holds tagged versions of an image.

Integrated with CI/CD, a commit to version control triggers the pipeline to build and push a new image to the registry, making it immediately available for deployment across servers or clusters.
