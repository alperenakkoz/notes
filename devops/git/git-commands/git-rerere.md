# `git rerere`

`git rerere` (**reuse recorded resolution**) automatically remembers how you resolved a merge conflict and reapplies that same resolution if the identical conflict occurs again later.

## How It Works

1. When you resolve a conflict during a merge or rebase, Git records the pre-conflict state and your resolution in `.git/rr-cache`.
2. If the same conflict reappears in a future merge or rebase, Git automatically applies the recorded resolution.

## Enabling `git rerere`

```bash
# Enable globally for all repositories
git config --global rerere.enabled true

# Enable only for the current repository
git config rerere.enabled true
```

## When to Use

* Repeatedly resolving the **same conflicts** across merges or rebases.
* Maintaining long-running feature branches that are frequently rebased onto `main`.
