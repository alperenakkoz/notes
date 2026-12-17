# Git Commands

A quick reference for everyday Git commands, covering modern subcommands (`git switch`, `git restore`, `git maintenance`) alongside classic equivalents.

## Initializing Git

```bash
# Initialize a new Git repository
git init

# Clone a remote repository to your local machine
git clone <repository-url>
```

## Staging and Committing

```bash
# Stage a specific file
git add <file-name>

# Stage all changes (new, modified, deleted) in the current directory and subdirectories
git add .

# Stage all changes across the entire repository
git add -A

# Commit staged changes with a message
git commit -m "Commit message"

# Open default editor to write the commit message
git commit

# Modify the previous commit message and/or include newly staged changes
git commit --amend -m "Updated commit message"
```

## Branch Commands

```bash
# Show local branches (highlights current branch)
git branch

# List all branches (local and remote)
git branch -a

# Create a new branch
git branch <branch-name>

# Switch to an existing branch (modern: git switch; classic: git checkout)
git switch <branch-name>
git checkout <branch-name>

# Create and switch to a new branch
git switch -c <branch-name>
git checkout -b <branch-name>

# Merge another branch into the current branch
git merge <branch-name>

# Delete a merged local branch (-D to force delete)
git branch -d <branch-name>

# Rename the current local branch
git branch -m <new-branch-name>

# Push a new branch and set upstream tracking
git push -u origin <branch-name>

# Delete a remote branch
git push origin --delete <branch-name>
```

## Reset, Revert, and Clean

```bash
# Unstage a file while keeping working directory changes
git restore --staged <file-name>  # classic: git reset <file-name>

# Undo the last commit but keep changes staged
git reset --soft HEAD~1

# Undo the last commit and discard all working directory and staged changes
git reset --hard HEAD~1

# Discard unstaged changes in a file (does not touch the staging area)
git restore <file-name>           # classic: git checkout -- <file-name>

# Remove untracked files and directories (-x includes ignored files, -d directories, -f force)
git clean -xdf

# Remove a file from both the staging area and working directory
git rm <file-name>

# Revert a commit safely by creating a new inverse commit (does not rewrite history)
git revert <commit-hash>
git revert HEAD
```

## Remote Commands

```bash
# Push changes to a remote branch
git push <remote> <branch-name>

# Safely force-push after a rebase or amend (fails if remote has unexpected new commits)
git push --force-with-lease origin <branch-name>

# Fetch and merge changes from a remote branch
git pull origin <branch-name>

# Fetch remote updates without merging
git fetch

# View configured remotes and their URLs
git remote -v

# Add or remove a remote
git remote add <name> <url>
git remote remove <name>

# List remote-tracking branches
git branch -r

# Set upstream tracking for a local branch
git branch --set-upstream-to=origin/<branch-name> <branch-name>
```

## Stashing

Temporarily save uncommitted changes without creating a commit:

```bash
# Stash tracked changes
git stash

# Stash changes including untracked files
git stash -u

# List all stashes
git stash list

# Apply the most recent stash (keeps it in the stash list)
git stash apply

# Apply a specific stash
git stash apply stash@{n}

# Apply and remove the most recent stash
git stash pop

# Delete the most recent stash
git stash drop

# Delete all stashes
git stash clear
```

## Inspection & Other Commands

```bash
# Check working directory and staging status
git status
git status -uall # Show all untracked files individually

# View commit history
git log --oneline --graph --decorate  # Compact visual branch graph
git log --name-only                   # Include changed filenames
git log -n 1                          # Show only the latest commit

# View reference log (useful for recovering lost commits or branches)
git reflog

# View unstaged differences (--staged / --cached for staged changes)
git diff
git diff --staged

# Show details and diff of a specific commit
git show <commit-hash>

# Create and list tags
git tag <tag-name>
git tag

# View Git configuration
git config --list

# Show the author and commit for each line of a file
git blame <file-name>

# Enable scheduled background repo maintenance (prefetch, commit-graph, gc)
git maintenance start
```

> **Tip:** Set `main` as your default branch name for new repositories with `git config --global init.defaultBranch main`.
