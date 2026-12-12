# Git cherry pick

`git cherry-pick` allows you to apply a specific commit from one branch to another without merging the entire branch.

1.  **Identify the Commit:**\
    Use `git log` to find the commit hash you want to cherry-pick from another branch.

    ```bash
    git log feature-branch
    ```
2.  **Checkout the Target Branch (e.g., `main`):**\
    Switch to the branch where you want to apply the commit.

    ```bash
    git checkout main
    ```
3.  **Cherry-Pick the Commit:**\
    Apply the specific commit from the other branch.

    ```bash
    git cherry-pick <commit-hash>
    ```
4.  **Resolve Conflicts (if any):**\
    If conflicts occur, resolve them manually, then:

    ```bash
    git add <resolved-files>
    git cherry-pick --continue
    ```
5.  **Push Changes:**\
    Push the changes to the remote repository.

    ```bash
    git push origin main
    ```

#### **Cherry-Pick a Range of Commits:**

```bash
git cherry-pick <start-commit>^..<end-commit>
```

#### **When to Use:**

* To apply **specific commits** from one branch to another without merging.
* To **port bug fixes** or **small changes** across branches.
