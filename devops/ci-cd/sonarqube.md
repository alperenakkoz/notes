# SonarQube

**SonarQube** is a platform for **continuous inspection of code quality and code security**. It performs static code analysis and tracks test coverage over time, surfacing bugs, code smells, security vulnerabilities, hotspots, and code duplication—and enforcing **Clean as You Code** quality gates in CI/CD pipelines.

> **Note:** Seven axes of code quality: comments, unit tests, duplication, complexity, coding rules, potential bugs, and architecture & design.

References:
* [Wikipedia — Software build](https://en.wikipedia.org/wiki/Software_build)
* [Wikipedia — Technical debt](https://en.wikipedia.org/wiki/Technical_debt)

## Editions & Product Lineup

Sonar unified its product lineup under the **SonarQube** brand (replacing the older *SonarCloud*, *SonarLint*, and *Community Edition* names):

| Product | Hosting / Model | Former Name | Description |
| --- | --- | --- | --- |
| **SonarQube Community Build** | Self-managed (Free, Open Source) | SonarQube Community Edition | Core static analysis for self-hosted teams. |
| **SonarQube Server** | Self-managed (Commercial: Developer, Enterprise, Data Center) | SonarQube | Adds branch/PR analysis, taint analysis, portfolio reporting, and HA clustering. |
| **SonarQube Cloud** | SaaS (Cloud-hosted) | SonarCloud | Managed cloud offering integrated with GitHub, GitLab, Bitbucket, and Azure DevOps. |
| **SonarQube for IDE** | Local IDE extension | SonarLint | Real-time in-editor linting synced with server quality profiles. |

## Benefits

* Early detection and alerting for bugs and security vulnerabilities (including AI-generated code)
* Long-term codebase sustainability and reduced technical debt via **Clean as You Code** (focusing quality gates on new/changed code)
* Higher overall code quality and consistency
* Continuous feedback that helps developers improve their skills
* Scales across large teams and multiple repositories

## Architecture Components

The self-managed SonarQube platform consists of four main parts: **analyzers (SonarScanners)**, the **SonarQube server**, **plugins**, and a **database**.

### SonarScanners

Run on build or CI servers to analyze project source code and send analysis reports to the SonarQube server.

### SonarQube Database

Stores:
* Instance configuration (security, plugins, quality gates, settings)
* Historical quality snapshots of projects and views

## Docker Compose Example

* [SonarSource/docker-sonarqube — PostgreSQL Docker Compose example](https://github.com/SonarSource/docker-sonarqube/blob/master/example-compose-files/sq-with-postgres/docker-compose.yml)
