# Git

**Git** is a distributed version control system (VCS) for tracking changes in source code, enabling collaboration while preserving a complete history of the codebase.

## Key Features

1. **Version Control**: Tracks every change over time so you can compare versions or roll back to earlier states.
2. **Distributed**: Every developer has a full local copy of the repository and its history, enabling offline work and flexible workflows.
3. **Branching and Merging**: Lightweight branches let developers work on features or fixes in isolation and merge them back cleanly.
4. **Collaboration**: Unique commit hashes, remotes, pull requests, and code reviews allow teams to work together without overwriting each other's work.
5. **Staging Area (Index)**: Lets you selectively review and group changes before committing them to history.

## Basic Concepts

* **Repository (Repo)**: Storage for a project's files and full version history—either local or hosted on a remote platform (GitHub, GitLab, Bitbucket).
* **Commit**: An immutable snapshot of your staged changes at a point in time, identified by a unique SHA hash.
* **Branch**: A movable pointer to a line of development (e.g., `main`, `feature/login`), allowing independent work.
* **Clone**: Creates a local copy of a remote repository, automatically configuring `origin` as the default remote.
* **Remote**: A hosted version of the repository (typically named `origin`) used to share and synchronize changes.
* **Pull**: Fetches changes from a remote repository and integrates them (merge or rebase) into your current branch.
* **Push**: Uploads your local commits to a remote repository.
* **Merge**: Integrates changes from one branch into another, prompting manual resolution only when conflicts occur.
* **Fork**: A server-side copy of another user's or organization's repository, commonly used for open-source contributions.
* **Pull Request (PR) / Merge Request (MR)**: A proposal to merge one branch into another, enabling code review, discussion, and CI checks before merging.
