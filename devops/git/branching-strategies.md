# Branching Strategies

Git branching strategies define how teams organize branches, collaborate, and manage releases. Choosing the right model depends on team size, release cadence, and CI/CD maturity.

## 1. Git Flow

A structured model built around long-lived `main` (or `master`) and `develop` branches with dedicated release and hotfix branches.

| Branch | Purpose | When to Use |
| --- | --- | --- |
| `main` / `master` | Production-ready releases only. | Always reflects a deployable release. |
| `develop` | Integration branch for upcoming features. | Active development; target for feature branches. |
| `feature/<name>` | Isolated work for individual features. | Branched from and merged back into `develop`. |
| `release/<name>` | Release stabilization (bug fixes, versioning). | Branched from `develop`; merged into both `main` and `develop`. |
| `hotfix/<name>` | Urgent production patches. | Branched from `main`; merged into both `main` and `develop`. |

**Best for:** Larger teams or products with scheduled, versioned releases (e.g., mobile apps, enterprise software) and multiple maintained versions.

> **Note:** In 2020, Git Flow creator Vincent Driessen updated his original post to recommend simpler workflows—such as **GitHub Flow** or **Trunk-Based Development**—for web applications and teams practicing continuous delivery, reserving Git Flow for software that must support multiple versioned releases simultaneously.

## 2. GitHub Flow

A lightweight model designed for continuous delivery with a single long-lived branch.

| Branch | Purpose | When to Use |
| --- | --- | --- |
| `main` | Production-ready code. | Always stable and deployable. |
| `feature/<name>` | Short-lived branches for features or fixes. | Branched from `main`; reviewed via pull request and merged back into `main`. |

**Best for:** Small-to-medium teams practicing continuous deployment and frequent releases.

## 3. GitLab Flow

Bridges GitHub Flow and Git Flow by combining feature branches with optional environment or release branches.

| Branch | Purpose | When to Use |
| --- | --- | --- |
| `main` | Primary integration branch. | Target for feature branches. |
| `feature/<name>` | Short-lived feature or fix branches. | Merged into `main` via merge request. |
| Environment branches | Represent deployment stages (e.g., `staging`, `production`). | Downstream promotion tied to CI/CD pipelines. |

**Best for:** Teams using automated CI/CD pipelines that promote code across distinct environments.

## 4. Trunk-Based Development

Developers integrate small, frequent changes into a single shared branch (`main` / `trunk`), using either direct commits or very short-lived branches (hours to a couple of days), often paired with feature flags.

| Branch | Purpose | When to Use |
| --- | --- | --- |
| `main` (trunk) | Single primary branch for development and releases. | Continuously integrated and kept deployable. |
| `feature/<name>` | Very short-lived branches (1–2 days max). | Small increments merged quickly with automated CI checks. |

**Best for:** High-velocity teams with strong automated testing and CI/CD pipelines practicing Continuous Integration and Continuous Delivery.

## Comparison Summary

| Strategy | Long-Lived Branches | Release Model | Complexity | Best Fit |
| --- | --- | --- | --- | --- |
| **Git Flow** | `main`, `develop` | Scheduled, versioned releases | High | Software maintaining multiple production versions |
| **GitHub Flow** | `main` | Continuous deployment from `main` | Low | Web apps and small-to-medium teams |
| **GitLab Flow** | `main` + environment/release branches | Staged promotion via CI/CD | Medium | Teams with multi-stage deployment pipelines |
| **Trunk-Based Development** | `main` (trunk) | Continuous integration & delivery (often with feature flags) | Low–Medium | High-velocity teams with strong automated CI/CD |

