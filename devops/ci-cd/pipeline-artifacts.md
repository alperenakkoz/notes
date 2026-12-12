# Pipeline Artifacts

Pipeline artifacts are files created by a CI/CD tool **after a pipeline finishes**. An **artifact** is any document or deliverable related to a project.&#x20;

#### Artifact Storage <a href="#id-0b35" id="id-0b35"></a>

It serves as a source of artifacts required for a build and a destination for artifacts generated during the build process. An artifact repository stores the results of the CI/CD process and, at the same time, is a source of packages for deployment to different environments, including production.

Using an artifact repository enables the following operations:

* Creating fully traceable builds
* Searching for artifacts
* Manipulating artifacts

According to the file location, artifact repositories fall into the following categories:

* Local repository
* Remote repository: Release Repository (immutable), Snapshot repository.
* Virtual repository

#### Tools for Managing Artifacts <a href="#id-28a6" id="id-28a6"></a>

Tools for managing artifacts are used to store, organize, and distribute artifacts in a **centralized** location. They help development teams find the right version of an artifact and download dependencies from public places faster.

Each artifact management tool performs the following basic functions:

* Versioning (stores metadata)
* Retention: like garbage collector
* Permission Configurations
* License Screening : limit artifact deployment to approved objects only
* Performance Enhancement

Artifact tools such as Maven have the coordinate standard for managing dependencies called a **GAV** coordinate. This standard includes such properties;

* **group id**: assembles artifacts into a logical group. Groups are created to indicate the organization that produces a specific software component. ex. org.apache.maven
* **artifact id**: is a designation of a software component in the form of an application or a library. The combination of groupId and artifactId must be unique for a project.
* Version
* packaging

Among the artifact management tools available, the following options are useful in the DevOps space:

* Jfrog artifactory
* Nexus repository OSS
* Gitlab Package Registry
* NuGet

Cloud — based;

* AWS CodeArtifact
* Github Package Registry
* DockerHub

#### The Docker Registry <a href="#a954" id="a954"></a>

The Docker registry is organized into Docker repositories, where a repository holds all the versions of a specific image.

Your own registry can be integrated with the CI/CD system. A commitment to your source revision control system initiates a build on the CI system and pushes a new image to the registry. From there, you can quickly deploy a new image across a group of servers and within an isolated network.

<br>
