# Git rerere

`git rerere` stands for "reuse recorded resolution" and is a Git feature that helps you **automatically resolve conflicts** that you have previously resolved. It’s particularly useful when you are frequently merging branches or rebasing and encounter the same conflicts multiple times.

**How it works:**

1. When you resolve a conflict in Git, `git rerere` can remember how you resolved that conflict.
2. Later, if you encounter the same conflict again, Git will automatically apply your previous resolution.

**Enable `git rerere`:**

```bash
# Enable rerere globally
git config --global rerere.enabled true

#for a specific repository
git config rerere.enabled true
```

**Example:**

* You are working with a feature branch, and you encounter a conflict during a merge or rebase.
* After resolving it, Git stores the resolution in `.git/rr-cache`.
* If the same conflict appears in future merges or rebases, `git rerere` will automatically apply the stored resolution.

#### When to use `git rerere`:

* When you encounter the **same conflict** multiple times during merges or rebases.
* Especially useful in long-running branches that need to be regularly rebased.
