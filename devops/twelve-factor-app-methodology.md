# Twelve-Factor App Methodology

The **Twelve-Factor App methodology** is a set of best practices for building software-as-a-service (SaaS) applications that are portable, scalable, and resilient when deployed to cloud platforms.

Source: [Wikipedia — Twelve-Factor App methodology](https://en.wikipedia.org/wiki/Twelve-Factor_App_methodology) | [12factor.net](https://12factor.net/)

## The Twelve Factors

| # | Factor | Description |
| --- | --- | --- |
| I | **Codebase** | One codebase tracked in version control, deployed across many environments. |
| II | **Dependencies** | Explicitly declare and isolate all dependencies, with no implicit reliance on system-wide packages or tools. |
| III | **Config** | Store configuration that varies between deployments in environment variables. |
| IV | **Backing services** | Treat backing services (databases, queues, caches) as attached resources that can be swapped without code changes. |
| V | **Build, release, run** | Strictly separate the build, release, and run stages of the delivery pipeline. |
| VI | **Processes** | Execute the app as one or more stateless processes; store persistent data in a stateful backing service. |
| VII | **Port binding** | Export services via port binding so the app is completely self-contained. |
| VIII | **Concurrency** | Scale out via the process model by running multiple independent processes. |
| IX | **Disposability** | Maximize robustness with fast startup and graceful shutdown. |
| X | **Dev/prod parity** | Keep development, staging, and production environments as similar as possible. |
| XI | **Logs** | Treat logs as event streams written to `stdout`/`stderr`, leaving aggregation to the execution environment. |
| XII | **Admin processes** | Run admin or management tasks (such as database migrations) as one-off processes in an identical environment, kept in source control with the app. |

## Modern Cloud-Native Mapping

> **Tip:** In containerized and Kubernetes environments, these factors map directly to standard primitives: **container images** isolate dependencies and separate build/release/run, **ConfigMaps and Secrets** supply environment config, **Kubernetes Deployments + HPA** handle stateless concurrency, **log collectors / OpenTelemetry** consume `stdout`/`stderr` streams, and **Kubernetes Jobs** run one-off admin tasks.
