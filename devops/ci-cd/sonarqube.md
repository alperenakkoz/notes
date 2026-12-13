# SonarQube

**SonarQube** is an open-source platform for **continuous inspection of code quality**. It performs static code analysis and tracks test coverage over time, producing reports on bugs, code smells, security vulnerabilities, and code duplication.

> **Info:** Seven axes of code quality: comments, unit tests, duplication, complexity, coding rules, potential bugs, and architecture & design.

References:
* [Wikipedia — Software build](https://en.wikipedia.org/wiki/Software_build)
* [Wikipedia — Technical debt](https://en.wikipedia.org/wiki/Technical_debt)

## Benefits

* Early detection and alerting for bugs and vulnerabilities
* Long-term codebase sustainability and reduced technical debt
* Higher overall code quality and consistency
* Continuous feedback that helps developers improve their skills
* Scales across large teams and multiple repositories

## Architecture Components

The SonarQube platform consists of four main parts: **analyzers (SonarScanners)**, the **SonarQube server**, **plugins**, and a **database**.

### SonarScanners

Run on build or CI servers to analyze project source code and send analysis reports to the SonarQube server.

### SonarQube Database

Stores:
* Instance configuration (security, plugins, quality gates, settings)
* Historical quality snapshots of projects and views

## Docker Compose Example

* [SonarSource/docker-sonarqube — PostgreSQL Docker Compose example](https://github.com/SonarSource/docker-sonarqube/blob/master/example-compose-files/sq-with-postgres/docker-compose.yml)
