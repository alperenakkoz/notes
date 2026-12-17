# GitHub Actions

**GitHub Actions** is a CI/CD and automation platform integrated directly into GitHub. Workflows live in your repository and run automatically in response to GitHub events such as pushes, pull requests, schedules, or manual triggers.

## Key Concepts

* **Workflows**: Configurable automated processes defined in YAML files inside `.github/workflows/`. A repository can have multiple workflows, triggered by an [event](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows), [manually](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow?tool=webui), or on a [schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule). Workflows can also call other workflows ([Reusing workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)).
* **Events**: Specific repository activities (e.g., `push`, `pull_request`, `issues`), cron schedules, manual triggers (`workflow_dispatch`), or [REST API dispatches](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event) that start a workflow run.
* **Jobs**: Sets of **steps** that run sequentially on the same **runner**, allowing steps to share filesystem data. By default, jobs run in parallel unless dependencies are defined with `needs`. A **matrix** strategy runs the same job across multiple combinations of variables (e.g., OS or language versions).
* **Steps**: Individual tasks inside a job—either a shell command (`run`) or a reusable action (`uses`).
* **Actions**: Reusable units of automation (from the GitHub Marketplace or custom-built) that reduce repetitive workflow boilerplate ([Creating actions](https://docs.github.com/en/actions/creating-actions)).
* **Runners**: Servers that execute jobs (one job per runner at a time). GitHub provides fresh Ubuntu, Windows, and macOS VMs, [larger runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-larger-runners), or you can host your own [self-hosted runners](https://docs.github.com/en/actions/how-tos/managing-self-hosted-runners).

## Variables & Secrets

References:
* [GitHub Docs — Using variables](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#defining-configuration-variables-for-multiple-workflows)
* [GitHub Docs — Using secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

```yaml
env:
  MY_ENV_VAR: ${{ vars.MY_CONFIG_VAR }}
  PERSONAL_ACCESS_TOKEN: ${{ secrets.TOKEN }}
```

## Job Dependencies (`needs`)

```yaml
jobs:
  job1:
    runs-on: ubuntu-latest
    steps:
      - run: echo "Job 1"
  job2:
    needs: job1
    runs-on: ubuntu-latest
    steps:
      - run: echo "Job 2"
  job3:
    needs: [job1, job2]
    runs-on: ubuntu-latest
    steps:
      - run: echo "Job 3"
```

## Example Workflow

Create `.github/workflows/ci.yml` to run tests on every push or pull request to `main`:

```yaml
name: CI Workflow

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v7

      - name: Set up Python
        uses: actions/setup-python@v7
        with:
          python-version: '3.13'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: pytest
```

> **Note:** Keep official action major versions up to date (`actions/checkout@v6`/`v7`, `actions/setup-python@v6`/`v7`)—older versions (`v4` and earlier, and `setup-python@v5`) are deprecated due to Node.js runner runtime updates and newer fork-PR security defaults.

## Security Best Practices

* **Least-privilege `permissions:`**: Explicitly scope `GITHUB_TOKEN` permissions (e.g., `contents: read`) at the workflow or job level.
* **Pin third-party actions by commit SHA**: Use full 40-character commit SHAs instead of mutable tags for third-party actions to guard against supply-chain tampering.
* **Prefer OIDC over static secrets**: Use OpenID Connect (`id-token: write`) for short-lived cloud credentials (AWS, Azure, GCP) instead of long-lived API keys.

## Benefits

* Natively integrated into GitHub.
* Quick to set up and scale with GitHub-hosted runners.
* Large marketplace of community and official actions.

## Further Reading

* [Writing workflows](https://docs.github.com/en/actions/using-workflows)
* [Using jobs](https://docs.github.com/en/actions/using-jobs)
* [Using a matrix strategy with a reusable workflow](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-a-matrix-strategy-with-a-reusable-workflow)
* [Managing environments for deployment](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
