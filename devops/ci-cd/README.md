# CI/CD

**CI/CD** automates building, testing, and delivering software through repeatable pipelines for **Continuous Integration** and **Continuous Delivery** (or **Continuous Deployment**).

Reference: [ByteByteGo — A Crash Course in CI/CD](https://blog.bytebytego.com/p/a-crash-course-in-cicd)

## CI vs. CD Comparison

| Practice | Scope | Production Release |
| --- | --- | --- |
| **Continuous Integration (CI)** | Merge changes frequently; automatically build and test every commit. | Not covered (produces verified builds). |
| **Continuous Delivery (CD)** | Automatically deploy verified builds to QA/staging so a release-ready artifact is always available. | Manual approval gate before production. |
| **Continuous Deployment** | Every change that passes the automated test suite deploys all the way to production. | Fully automated (no manual gate). |

## Continuous Integration (CI)

**Continuous Integration (CI)** is the practice of regularly merging code changes into a shared central repository, where automated builds and tests run on every commit.

Its main goal is to catch bugs early, improve software quality, and shorten validation time before releases.

Core principles:
* Maintain a **managed source repository**.
* **Integrate changes frequently** and build every commit.
* Make builds **self-testing** with automated tests.
* **Archive** every build so there is a traceable build history.

## Continuous Delivery (CD)

**Continuous Delivery** extends CI by automatically deploying verified builds to testing or staging environments for expanded validation (unit, integration, acceptance, and performance tests). The result is a release-ready artifact that can be deployed to production at any time.

```text
CI ──▶ Build & Test ──▶ QA / Staging ──▶ (Manual Approval) ──▶ Production
```

> **Note:** When deployment from staging to production is also fully automated (with no manual approval gate), it is called **Continuous Deployment**.

## Continuous Deployment

Establishing Continuous Deployment requires strong engineering foundations:
* Comprehensive **automated testing**
* **Rolling / zero-downtime deployments**
* **Monitoring, observability, and automated rollback/alerting**

Common deployment & GitOps tools:
* **Argo CD** & **Flux CD** (Kubernetes GitOps)
* **AWS CodeDeploy**
* **Octopus Deploy**

## CI/CD Pipelines

A **CI/CD pipeline** is the automated sequence of stages (e.g., build, test, security scan, package, deploy) executed to deliver a new version of software.

## Common CI/CD Platforms

* **GitHub Actions**
* **GitLab CI/CD**
* **Jenkins**
* **CircleCI**
* **TeamCity**
* **Azure Pipelines**
* **Atlassian Bamboo**
