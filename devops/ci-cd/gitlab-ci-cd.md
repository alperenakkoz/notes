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
  IMAGE: python:3.13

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
  needs:
    - build
  script:
    - .venv/bin/pytest
```

> **Tip:** Prefer `needs:` over `dependencies:` when building DAG (Directed Acyclic Graph) pipelines—`needs:` both passes artifacts and allows a job to start as soon as its upstream job finishes without waiting for the entire previous stage.

## Conditional Execution: `rules` vs. `only`/`except`

The legacy `only` and `except` keywords are **deprecated** in favor of `rules` (and top-level `workflow:rules` to prevent duplicate branch and merge request pipelines):

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never
    - if: $CI_COMMIT_BRANCH

deploy_prod:
  stage: deploy
  script:
    - ./deploy.sh
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
```

## CI/CD Components & Catalog

Modern GitLab pipelines favor **CI/CD Components** from the **CI/CD Catalog** over copy-pasted YAML templates. Components are versioned, reusable pipeline building blocks configured via typed `inputs`:

```yaml
include:
  - component: $CI_SERVER_FQDN/my-org/components/docker-build@1.2.0
    inputs:
      image_name: my-app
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
| **Reusable Components** | GitHub Marketplace actions & reusable workflows | CI/CD Catalog components & `include` templates |
| **Parallel Jobs** | Supports parallel and dependent (`needs`) jobs | Supports parallel and sequential/DAG (`needs`) jobs |
