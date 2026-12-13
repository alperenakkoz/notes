# `git rebase`

`git rebase` replays commits from your current branch on top of another base commit or branch, maintaining a clean, linear commit history.

## Common Commands

```bash
# Rebase the current branch onto another branch
git rebase <branch-name>

# Continue rebasing after resolving conflicts
git rebase --continue

# Abort the rebase and restore the original branch state
git rebase --abort

# Interactive rebase to squash, reorder, drop, or edit commits
git rebase -i <commit-hash>

# Interactively rebase the last 3 commits
git rebase -i HEAD~3

# Quick alternative to squash the last 3 commits into one:
git reset --soft HEAD~3
git commit -m "Squashed commit"
```

<figure><img src="../../../.gitbook/assets/Ilustração_simples_do_comando_git_rebase.png" alt="Simple illustration of git rebase"><figcaption></figcaption></figure>
