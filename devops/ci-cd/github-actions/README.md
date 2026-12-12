# Github actions

**GitHub Actions** is a CI/CD and automation tool integrated into GitHub. It allows you to create workflows directly within your GitHub repository. Workflows can be triggered by various GitHub events like pushing code to the repository, opening issues, pull requests, etc.

**Key Concepts:**

*   **Workflows**: A **workflow** is a configurable automated process that will run one or more jobs. Workflows are defined by a YAML file checked in to your repository and will run when triggered by an [event ](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)in your repository, or they can be[ triggered manually](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/manually-run-a-workflow?tool=webui), or at a defined [schedule](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule).

    Workflows are defined in the `.github/workflows` directory in a repository. A repository can have multiple workflows.

    You can reference a workflow within another workflow. For more information, see [Reuse workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows).

    For more information, see [Writing workflows](https://docs.github.com/en/actions/using-workflows).
*   **Events**: An **event** is a specific activity in a repository that triggers a **workflow** run. For example, an activity can originate from GitHub when someone creates a pull request, opens an issue, or pushes a commit to a repository. You can also trigger a workflow to run on a [schedule](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows#schedule), by [posting to a REST API](https://docs.github.com/en/rest/repos/repos#create-a-repository-dispatch-event), or manually.

    For a complete list of events that can be used to trigger workflows, see [Events that trigger workflows](https://docs.github.com/en/actions/using-workflows/events-that-trigger-workflows).
*   **Jobs**: A **job** is a set of **steps** in a workflow that is executed on the same **runner**. Each step is either a shell script that will be executed, or an **action** that will be run. Steps are executed in order and are dependent on each other. Since each step is executed on the same runner, you can share data from one step to another.&#x20;

    You can configure a job's dependencies with other jobs; by default, jobs have no dependencies and run in parallel. When a job takes a dependency on another job, it waits for the dependent job to complete before running.

    You can also use a **matrix** to run the same job multiple times, each with a different combination of variables—like operating systems or language versions.

    For more information, see [Choosing what your workflow does](https://docs.github.com/en/actions/using-jobs).
* **Steps**: Individual tasks like running tests or deploying code.
*   **Actions**: An **action** is a pre-defined, reusable set of jobs or code that performs specific tasks within a **workflow**, reducing the amount of repetitive code you write in your workflow files.&#x20;

    You can write your own actions, or you can find actions to use in your workflows in the GitHub Marketplace.

    For more information on actions, see [Reusing automations](https://docs.github.com/en/actions/creating-actions).
*   Runners: A **runner** is a server that runs your workflows when they're triggered. Each runner can run a single **job** at a time. GitHub provides Ubuntu Linux, Microsoft Windows, and macOS runners to run your **workflows**. Each workflow run executes in a fresh, newly-provisioned virtual machine.

    GitHub also offers larger runners, which are available in larger configurations. For more information, see [Using larger runners](https://docs.github.com/en/actions/using-github-hosted-runners/using-larger-runners).

    If you need a different operating system or require a specific hardware configuration, you can host your own runners. For more information about self-hosted runners, see [Managing self-hosted runners](https://docs.github.com/en/actions/how-tos/managing-self-hosted-runners).

[https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#defining-configuration-variables-for-multiple-workflows](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-variables#defining-configuration-variables-for-multiple-workflows)

[https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets)

{% raw %}
```yaml
env:
  MY_ENV_VAR: ${{ <expression> }}
  personal_access_token: ${{ secrets.token }}
```
{% endraw %}

[https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-a-matrix-strategy-with-a-reusable-workflow](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows#using-a-matrix-strategy-with-a-reusable-workflow)

**Needs:**

```yaml
jobs:
  job1:
  job2:
    needs: job1
  job3:
    needs: [job1, job2]
```

**Example GitHub Actions Workflow**

This example demonstrates how to set up a basic CI pipeline that runs tests every time a push is made to the `main` branch.

1. **Create the file** `.github/workflows/ci.yml` in your repository.

```yaml
name: CI Workflow

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
        
      - name: Set up Python
        uses: actions/setup-python@v3
        with:
          python-version: '3.8'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run tests
        run: |
          pytest
```

**Benefits:**

* Fully integrated into GitHub.
* Easy to set up and scale.
* Huge marketplace of pre-built actions.

***

[https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments](https://docs.github.com/en/actions/how-tos/deploy/configure-and-manage-deployments/manage-environments)
