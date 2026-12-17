# `git cherry-pick`

`git cherry-pick` applies one or more specific commits from another branch onto your current branch without merging the entire branch.

## Steps

1. **Find the commit hash** on the source branch:

   ```bash
   git log feature-branch
   ```

2. **Switch to the target branch** (e.g., `main`):

   ```bash
   git switch main
   ```

3. **Apply the commit**:

   ```bash
   git cherry-pick <commit-hash>
   ```

4. **Resolve conflicts** (if any), then continue (or abort with `--abort`):

   ```bash
   git add <resolved-files>
   git cherry-pick --continue
   ```

5. **Push the updated branch**:

   ```bash
   git push origin main
   ```

## Useful Options

```bash
# Cherry-pick a range of commits (inclusive of <start-commit>)
git cherry-pick <start-commit>^..<end-commit>

# Append "(cherry picked from commit <hash>)" to the commit message
git cherry-pick -x <commit-hash>

# Apply changes to working tree and index without creating a commit
git cherry-pick --no-commit <commit-hash>

# Cherry-pick a merge commit by specifying the mainline parent (usually 1)
git cherry-pick -m 1 <merge-commit-hash>
```

> **Note:** Because `git cherry-pick` creates a new commit with a different hash, prefer `-x` when backporting to release branches so commit provenance remains traceable.

## When to Use

* Applying **specific commits** from one branch to another without a full merge.
* Backporting **bug fixes** or small hotfixes across release branches.
