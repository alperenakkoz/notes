# Solving Merge Conflicts

A merge conflict occurs when Git cannot automatically reconcile competing changes to the same lines (or file paths) across branches.

## 1. Manual Conflict Resolution

When Git cannot merge changes automatically, it inserts conflict markers into the affected files:

```text
<<<<<<< HEAD
Changes from your current branch
=======
Changes from the branch you're merging
>>>>>>> branch-name
```

> **Tip:** Enable `zdiff3` conflict markers (`git config --global merge.conflictStyle zdiff3`) to also display the common ancestor (`|||||||`), making it much easier to see what each side changed.

Steps:
1. Open the conflicted file(s) and inspect the sections between `<<<<<<<`, `=======`, and `>>>>>>>`.
2. Edit the file to keep the desired changes (or combine both) and remove all conflict markers.
3. Stage the resolved file(s) with `git add <file>`.
4. Complete the merge:

   ```bash
   git commit
   ```

## 2. Using `git mergetool`

Launch a configured graphical merge tool (e.g., KDiff3, Meld, VS Code, Beyond Compare) to resolve conflicts side by side:

```bash
git mergetool
```

Once saved and closed, stage any remaining changes and commit.

## 3. Accepting One Side of a Conflicted File

To resolve a specific conflicted file by taking one side completely:

* **Keep your current branch's version (`--ours`):**

  ```bash
  git restore --ours <conflicted-file>    # classic: git checkout --ours <conflicted-file>
  git add <conflicted-file>
  ```

* **Keep the incoming branch's version (`--theirs`):**

  ```bash
  git restore --theirs <conflicted-file>  # classic: git checkout --theirs <conflicted-file>
  git add <conflicted-file>
  ```

## 4. Aborting a Merge

Stop an in-progress merge and restore the branch to its pre-merge state:

```bash
git merge --abort
```

## 5. Merge Strategies and Strategy Options

Git provides built-in merge strategies (`-s`) and strategy options (`-X`) to control conflict handling (see [Merge Strategies](merge-strategies.md)):

* **`ort`** *(default since Git 2.34, replacing `recursive`)*: Performs a three-way merge and handles renames accurately; requires manual resolution when hunks conflict.
* **`-X ours`**: Merges non-conflicting changes normally, but automatically favors your current branch on conflicting hunks:

  ```bash
  git merge -X ours <branch-name>
  ```
* **`-X theirs`**: Merges non-conflicting changes normally, but automatically favors the incoming branch on conflicting hunks:

  ```bash
  git merge -X theirs <branch-name>
  ```
* **`-s ours`**: Records a merge commit while completely discarding all changes from the incoming branch:

  ```bash
  git merge -s ours <branch-name>
  ```

## 6. [`git rerere`](../git-commands/git-rerere.md)

Enable `git rerere` to automatically reuse previously recorded conflict resolutions during recurring merges or rebases.

## General Tips

1. **Review carefully**: Understand the intent behind both sides before choosing or combining changes.
2. **Test after resolving**: Run your test suite and build to confirm nothing broke.
3. **Communicate**: Check with the author of the conflicting changes when intent is unclear.
