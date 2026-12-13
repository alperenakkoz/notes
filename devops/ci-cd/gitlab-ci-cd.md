# GitLab CI/CD

**GitLab CI/CD** is a built-in CI/CD platform integrated directly into GitLab repositories, offering granular control and high customizability over software delivery workflows.

## Key Concepts

* **Pipeline**: A collection of jobs executed across stages (sequentially or in parallel).
* **Stage**: A logical phase in the pipeline, such as `build`, `test`, or `deploy`.
* **Job**: An individual task (e.g., installing dependencies, running tests, building artifacts).
* **Runner**: An agent that executes pipeline jobs.

## Example Pipeline

Create a `.gitlab-ci.yml` file at the root of your repository:

```yaml
stages:
  - build
  - test

variables:
  IMAGE: python:3.12

build:
  stage: build
  image: $IMAGE
  script:
    - python -m venv .venv
    - .venv/bin/pip install --upgrade pip
    - .venv/bin/pip install -r requirements.txt
  artifacts:
    paths:
      - .venv/

test:
  stage: test
  image: $IMAGE
  dependencies:
    - build
  script:
    - .venv/bin/pytest
```

## Benefits

* Fine-grained control over complex pipelines and job dependencies.
* Native Docker and Kubernetes integration.
* Built-in security scanning, code quality checks, and monitoring.

## GitHub Actions vs. GitLab CI/CD

| Feature | GitHub Actions | GitLab CI/CD |
| --- | --- | --- |
| **Integration** | Built into GitHub | Built into GitLab |
| **Configuration File** | YAML files in `.github/workflows/` | `.gitlab-ci.yml` at repository root |
| **Triggers** | Events such as `push`, `pull_request`, `schedule` | Events such as `push`, `merge_request_event`, schedules |
| **Custom Runners** | Supports self-hosted runners | Supports self-hosted runners |
| **Reusable Components** | GitHub Marketplace actions & reusable workflows | Built-in CI/CD templates & components |
| **Parallel Jobs** | Supports parallel and dependent (`needs`) jobs | Supports parallel and sequential/DAG (`needs`) jobs |
