# Git rebase

#### Rebasing : powerful tool for maintaining a clean and linear history

```bash
# Rebase your current branch onto another branch
git rebase <branch-name>

# Continue rebase after resolving conflicts
git rebase --continue

# Abort the rebase if things go wrong
git rebase --abort

# Rebase interactively to squash commits, reorder, or edit messages
git rebase -i <commit-hash>

git rebase -i HEAD~3
#equivalent of
git reset --soft HEAD~3
git commit -m "Squashed commit"
```

<figure><img src="../../../.gitbook/assets/Ilustração_simples_do_comando_git_rebase.png" alt=""><figcaption></figcaption></figure>
