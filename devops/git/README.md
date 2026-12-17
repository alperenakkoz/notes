# Git

**Git** is a distributed version control system (VCS) for tracking changes in source code, enabling collaboration while preserving a complete, tamper-evident history of a codebase.

## Key Features

1. **Version Control**: Tracks every change over time so you can inspect diffs, compare versions, or roll back to earlier states.
2. **Distributed**: Every developer has a full local copy of the repository and its history, enabling offline work and flexible workflows.
3. **Branching and Merging**: Lightweight branches let developers work on features or fixes in isolation and integrate them back cleanly.
4. **Collaboration**: Unique commit hashes (SHA-1, with optional SHA-256 support), remotes, pull requests, and code reviews allow teams to collaborate without overwriting each other's work.
5. **Staging Area (Index)**: Lets you selectively review and group changes before committing them to history.

## Core Concepts

| Concept | Description |
| --- | --- |
| **Repository (Repo)** | Storage for a project's files and full version history—either local or hosted on a remote platform (GitHub, GitLab, Bitbucket). |
| **Commit** | An immutable snapshot of staged changes at a point in time, identified by a unique hash. |
| **Branch** | A movable pointer to a line of development (e.g., `main`, `feature/login`), enabling isolated work. |
| **Clone** | Creates a local copy of a remote repository and automatically configures `origin` as the default remote. |
| **Remote** | A hosted version of the repository (typically named `origin`) used to share and synchronize commits. |
| **Fetch / Pull** | `fetch` downloads remote updates without modifying your branch; `pull` fetches and integrates (merges or rebases) them into your current branch. |
| **Push** | Uploads local commits to a remote repository. |
| **Merge / Rebase** | Integrates changes from one branch into another, prompting manual resolution only when conflicts occur. |
| **Fork** | A server-side copy of another user's or organization's repository, commonly used for open-source contributions. |
| **Pull Request (PR) / Merge Request (MR)** | A proposal to merge one branch into another, enabling code review, discussion, and automated CI checks. |

## Typical Workflow

```bash
git clone <repository-url>
git switch -c feature/my-change
# Make edits, then stage and commit
git add <files>
git commit -m "Add my change"
git push -u origin feature/my-change
```
