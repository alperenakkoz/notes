# Git commands

Initializing GIT

```bash
# Initialize a new Git repository
git init

# Clone a remote repository to your local machine
git clone <repository-url>
```

#### Staging and commit

```bash
# Stage a specific file (add changes to the staging area)
git add <file-name>
git add . # stages new files and modifications, without deletions
git add -A # stages all changes

# Commit the staged changes with a message
git commit -m "Commit message"
git commit # open editor to write message
#(modify the previous commit message and/or include changes
git commit --amend -m "hello"
```

#### Branch commands

```bash
# Create a new branch
git branch <branch-name>
git branch -a # List all branches (local and remote)

# Switch to a different branch
git checkout <branch-name>
# Create and switch to a new branch in one command
git checkout -b <branch-name>

# Merge changes from another branch into the current branch
git merge <branch-name>

# Delete a branch (local)
git branch -d <branch-name>

# Rename a branch (local)
git branch -m <new-branch-name>

# Delete the remote branch
git push origin --delete <branch_name>

# Show the current branch you're on
git branch

# Push a new branch to the remote repository
git push -u origin <branch-name>
```

#### Reset commands

```bash
# Remove a file from the staging area but keep it in the working directory
git reset <file-name> # --mixed
# Undo the last commit but keep changes in the working directory (staged)
git reset --soft HEAD~1 # or <commit-hash>
# Undo the last commit and discard changes in the working directory
git reset --hard HEAD~1
#only affects the working directory and does not touch the staging area.
git checkout -- <file-name> # or . instead of -- <file-name> 
#-x: Remove all untracked files, including ignored files
#-d: Remove untracked directories in addition to untracked files.
#-f: Force the clean operation.Git won’t remove files unless you explicitly pass -f
git clean -xdf

# Discard changes in a file (revert to the last commit's state)
git checkout -- <file-name>

# Remove a file from both the staging area and working directory
git rm <file-name>

# Revert a specific commit by its hash
# It’s different from git reset because git revert does not alter the commit history
# new commit
git revert <commit-hash>
git revert HEAD~0
```

#### Git remote commands

```bash
# Push changes to the remote repository (usually to 'origin')
git push <remote repo alias> <remote branch>

# Pull changes from the remote repository
git pull origin <branch-name>

# Fetch changes from the remote without merging them (updates refs)
git fetch

# View detailed information about a repository's remotes
git remote -v

# Add a new remote to your repository
git remote add <name> <url>

# Remove a remote from your repository
git remote remove <name>

# List all remote branches
git branch -r

# Set up tracking for a remote branch
git branch --set-upstream-to=origin/<branch-name> <branch-name>
```

#### Git stashing : useful when you want to temporarily save your changes without committing them

```bash
# Save changes in the stash
git stash

# Save changes and include untracked files
git stash -u

# List all stashed changes
git stash list

# Apply the most recent stash
git stash apply

# Apply a specific stash
git stash apply stash@{n}

# Drop the most recent stash
git stash drop

# Clear all stashes
git stash clear

# Pop the most recent stash (apply and remove it from the stash)
git stash pop
```

#### other commands

```bash
# Check the status of your working directory (modified, staged, etc.)
git status

# View commit history (log of commits)
git log --name-only #for looking filenames
git log -n 1 # the last commit

# Show differences between the working directory and the last commit
git diff # --cached for staging instead of working directory

# View details about a specific commit
git show <commit-hash>

# Create a tag at the current commit
git tag <tag-name>

# List all tags in the repository
git tag

# Show a summary of all changes in a repository
git status -uall

# View configuration settings for Git
git config --list

# Show the author and commit for each line of a file
git blame <file-name>

```
