# `git bisect`

`git bisect` uses **binary search** across commit history to quickly pinpoint the exact commit that introduced a bug or regression.

## How It Works

1. Mark a known **bad** commit (where the bug exists).
2. Mark a known **good** commit (where the bug did not exist).
3. Git checks out the midpoint commit; you test it and mark it `good` or `bad` until Git isolates the first bad commit.

## Usage

```bash
# Start a bisect session
git bisect start

# Mark the current commit as bad
git bisect bad

# Mark a known good commit
git bisect good <commit-hash>

# Test the checked-out commit, then mark it:
git bisect good   # if the bug is absent
git bisect bad    # if the bug is present

# Repeat until Git identifies the offending commit, then restore your original branch:
git bisect reset
```

## Example

If commit `d4e5f6` has the bug and `a1b2c3` did not:

```bash
git bisect start
git bisect bad d4e5f6
git bisect good a1b2c3
```

## Automating with `git bisect run`

If you have a test command or script that reproduces the bug, Git can run the binary search automatically:

```bash
git bisect start HEAD a1b2c3
git bisect run npm test
```

* Exit code `0` marks the commit as **good**.
* Exit codes `1`–`127` (except `125`) mark the commit as **bad**.
* Exit code `125` tells Git to **skip** an untestable commit (e.g., a broken build).

> **Tip:** During manual bisecting, use `git bisect skip` to bypass a commit that fails to build, and `git bisect log` to view the history of steps taken so far.

## When to Use

* Tracking down regressions across a large commit history when the root cause is not immediately obvious.
