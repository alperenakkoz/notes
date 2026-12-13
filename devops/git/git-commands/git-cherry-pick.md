# `git cherry-pick`

`git cherry-pick` applies one or more specific commits from another branch onto your current branch without merging the entire branch.

## Steps

1. **Find the commit hash** on the source branch:

   ```bash
   git log feature-branch
   ```

2. **Switch to the target branch** (e.g., `main`):

   ```bash
   git checkout main
   ```

3. **Apply the commit**:

   ```bash
   git cherry-pick <commit-hash>
   ```

4. **Resolve conflicts** (if any), then continue:

   ```bash
   git add <resolved-files>
   git cherry-pick --continue
   ```

5. **Push the updated branch**:

   ```bash
   git push origin main
   ```

## Cherry-Picking a Range of Commits

```bash
git cherry-pick <start-commit>^..<end-commit>
```

## When to Use

* Applying **specific commits** from one branch to another without a full merge.
* Backporting **bug fixes** or small hotfixes across release branches.
