# Solving merge conflicts

#### **1. Manual Conflict Resolution (Basic Strategy)**

When Git cannot merge files automatically, it marks the conflict and you'll see the following markers in the conflicted files:

```git
<<<<<<< HEAD
Changes from the current branch (your branch)
=======
Changes from the branch you're merging
>>>>>>> branch-name
```

**Steps:**

1. Open the conflicting file(s).
2. Review the code between `<<<<<<<`, `=======`, and `>>>>>>>`.
3. Choose which changes to keep or combine both manually.
4. Delete the conflict markers (`<<<<<<<`, `=======`, `>>>>>>>`).
5. Once you've resolved the conflict, stage the file with `git add`.
6.  Commit the changes:

    ```bash
    git commit
    ```

***

#### **2. Using `git mergetool` (Graphical Tool)**

You can use a graphical tool to assist with resolving conflicts. Git supports various merge tools (e.g., KDiff3, Meld, Beyond Compare).

**Steps:**

1.  Launch the merge tool:

    ```bash
    git mergetool
    ```
2. Use the tool’s interface to resolve conflicts (it will show three panes: current changes, incoming changes, and merged result).
3. Once resolved, Git will mark the conflicts as resolved, and you can commit the changes.

***

#### **3. Accepting One Side of the Conflict**

If you decide that you want to completely accept one side of the merge (either your branch or the other branch), you can use the following commands:

*   **Accept current changes (your branch):**

    ```bash
    git checkout --ours <conflicted-file>
    git add <conflicted-file>
    ```
*   **Accept changes from the other branch:**

    ```bash
    git checkout --theirs <conflicted-file>
    git add <conflicted-file>
    ```

After running one of the above, you can commit the changes.

***

#### **4. Aborting the Merge (When You Want to Start Over)**

If you realize you don’t want to continue with the merge, you can abort it:

```bash
git merge --abort
```

This command will stop the merge and restore the branch to its state before the merge attempt.

***

#### **5. Using Merge Strategies for Special Cases**

Git provides several built-in strategies that can be used during a merge, which can help automatically resolve conflicts in certain cases. Some of the most common strategies are:

* **`recursive`:** This is the default merge strategy, which tries to resolve conflicts intelligently but still requires manual intervention if the conflict cannot be resolved automatically.
*   **`ours`:** Keep your changes (current branch) and discard changes from the other branch.

    ```bash
    git merge -s ours branch-name
    ```
*   **`theirs`:** Keep the changes from the branch you're merging and discard your changes.

    ```bash
    git merge -s theirs branch-name
    ```

***

#### 6. [Git rerere](../git-commands/git-rerere.md)

`git rerere` is a tool that helps **automatically resolve recurring conflicts** by remembering how you previously resolved them.

***

#### **General Tips for Solving Merge Conflicts:**

1. **Review the Changes**: Always carefully review what each side of the conflict is trying to do. Look at the context and decide which changes make sense.
2. **Test After Resolving**: After resolving conflicts, run tests or check the application to ensure nothing was broken during the resolution process.
3. **Communicate with Team Members**: If you're working in a team, discuss with the team members who made the conflicting changes. This can help you make a more informed decision about how to resolve the conflict.
