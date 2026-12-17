# `git rerere`

`git rerere` (**reuse recorded resolution**) automatically remembers how you resolved a merge conflict and reapplies that same resolution if the identical conflict occurs again later.

## How It Works

1. When you resolve a conflict during a merge or rebase, Git records the pre-conflict state and your resolution in `.git/rr-cache`.
2. If the same conflict reappears in a future merge or rebase, Git automatically applies the recorded resolution.

## Enabling `git rerere`

```bash
# Enable globally for all repositories
git config --global rerere.enabled true

# Automatically stage files resolved by rerere (optional)
git config --global rerere.autoUpdate true

# Enable only for the current repository
git config rerere.enabled true
```

## Useful Commands

```bash
# Show files with recorded resolutions for the current conflict
git rerere status

# Inspect the diff of the resolution rerere applied
git rerere diff

# Discard a bad recorded resolution for a file
git rerere forget <path>
```

> **Note:** Recorded resolutions are stored locally in `.git/rr-cache` and are not pushed to remote repositories.

## When to Use

* Repeatedly resolving the **same conflicts** across merges or rebases.
* Maintaining long-running feature branches that are frequently rebased onto `main`.
