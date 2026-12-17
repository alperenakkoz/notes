# `git rebase`

`git rebase` replays commits from your current branch on top of another base commit or branch, creating a clean, linear commit history.

## Common Commands

```bash
# Rebase the current branch onto another branch (e.g., main)
git rebase main

# Rebase and automatically update any stacked/dependent local branches (Git 2.38+)
git rebase --update-refs main

# Continue rebasing after resolving conflicts
git rebase --continue

# Abort the rebase and restore the original branch state
git rebase --abort

# Interactive rebase to squash, reorder, drop, or edit commits
git rebase -i <commit-hash>

# Interactively rebase the last 3 commits
git rebase -i HEAD~3

# Safely push a rebased feature branch without overwriting teammates' commits
git push --force-with-lease origin <branch-name>
```

## Interactive Rebase Actions

| Action | Short | Effect |
| --- | --- | --- |
| `pick` | `p` | Keep the commit as-is. |
| `reword` | `r` | Keep the commit changes, but edit its commit message. |
| `edit` | `e` | Pause to amend files or split the commit. |
| `squash` | `s` | Combine with the previous commit and edit the combined message. |
| `fixup` | `f` | Combine with the previous commit and discard this commit's message. |
| `drop` | `d` | Remove the commit from history. |

> **Warning:** **Never rebase shared/public branches** (like `main`) that others have pulled. Rebasing rewrites commit hashes, forcing everyone else to reconcile diverged histories. When pushing a rebased personal feature branch, prefer `git push --force-with-lease` over `--force`.

> **Tip:** Enable automatic stacked-branch updates globally with `git config --global rebase.updateRefs true`.

<figure><img src="../../../.gitbook/assets/Ilustração_simples_do_comando_git_rebase.png" alt="Simple illustration of git rebase"><figcaption></figcaption></figure>
