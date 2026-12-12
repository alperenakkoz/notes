# GitLab CI/CD

**GitLab CI/CD** is a comprehensive CI/CD tool integrated into GitLab repositories. It provides more granular control over workflows and is highly customizable.

**Key Concepts:**

* **Pipeline**: A collection of jobs that run in sequence or parallel.
* **Job**: A task (like running tests or building artifacts).
* **Runner**: An agent that executes the jobs.
* **Stages**: Different phases of the pipeline, such as build, test, and deploy.

**Example GitLab CI/CD Pipeline**

This is a similar example to the GitHub Actions example above, but this time for GitLab CI/CD.

1. **Create the file** `.gitlab-ci.yml` in your repository.

```yaml
stages:
  - build
  - test

variables:
  IMAGE: python:3.8

build:
  stage: build
  image: $IMAGE
  script:
    - pip install --upgrade pip
    - pip install -r requirements.txt

test:
  stage: test
  image: $IMAGE
  script:
    - pytest
  dependencies:
    - build
```

**Benefits:**

* Powerful pipelines with fine-grained control over jobs.
* Supports Docker and Kubernetes natively.
* Offers built-in security scanning, code quality, and monitoring features.

***

| Feature                | GitHub Actions                             | GitLab CI/CD                                    |
| ---------------------- | ------------------------------------------ | ----------------------------------------------- |
| **Integration**        | Fully integrated within GitHub             | Built into GitLab, integrates with GitLab tools |
| **Configuration File** | `.github/workflows/` directory, YAML files | `.gitlab-ci.yml` at the root of the repository  |
| **Triggers**           | Events like `push`, `pull_request`, etc.   | Similar triggers, including `push`, `merge`     |
| **Custom Runners**     | Supports self-hosted runners               | Supports self-hosted runners                    |
| **Marketplaces**       | GitHub Marketplace with reusable actions   | GitLab provides pre-built CI templates          |
| **Parallel Jobs**      | Supports parallel jobs                     | Supports parallel and sequential jobs           |
