# Git bisect

`git bisect` is a tool for **binary searching** your commit history to quickly find which commit introduced a bug. This is incredibly useful when dealing with regressions or issues in a large codebase.

**How it works:**

1. You provide a "bad" commit (where the bug exists).
2. You provide a "good" commit (where the bug does not exist).
3. Git will check out commits in between and ask you to test each one to narrow down where the bug was introduced.

**Steps:**

```bash
# Start the bisect process
git bisect start

# Mark the current commit as "bad" (commit where the bug exists)
git bisect bad

# Mark a known good commit
git bisect good <commit-hash>

# Git will checkout a commit between the good and bad commits for testing
# You test the code, and then:
# If the bug is present, you mark it as "bad"
# If the bug is not present, you mark it as "good"

# Repeat the process until Git finds the exact commit that introduced the bug

# End the bisect process
git bisect reset
```

**Example:**

Let's say commit `d4e5f6` is where the bug appeared, and `a1b2c3` is where it wasn’t present:

```bash
git bisect start
git bisect bad d4e5f6
git bisect good a1b2c3
```

Git will now check out commits between `a1b2c3` and `d4e5f6`, and you will continue marking them as `good` or `bad` until the problematic commit is found.

#### When to use `git bisect`:

* When you want to **narrow down** the commit where a bug was introduced, especially when it's hard to pinpoint the exact cause.
