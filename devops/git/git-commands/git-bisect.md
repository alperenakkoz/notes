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

> **Info:** You can also automate the search with `git bisect run <test-script>`, where exit code `0` means `good` and non-zero (except `125` for skip) means `bad`.

## When to Use

* Tracking down regressions across a large commit history when the root cause is not immediately obvious.
