# Merge Strategies

Source: [Git Documentation — Merge Strategies](https://git-scm.com/docs/merge-strategies)

Git provides built-in **merge strategies** (`-s <strategy>`) and **strategy options** (`-X <option>`) to control how branches are combined and how conflicts are handled.

## Built-In Strategies (`-s`)

| Strategy | Description |
| --- | --- |
| `ort` | **Default** strategy for two-head merges (since Git 2.34). Fast, accurate three-way merge algorithm ("Ostensibly Recursive's Twin") with improved rename detection. |
| `recursive` | Legacy default two-head merge strategy (replaced by `ort`). Handles multiple merge bases by creating a virtual merge base. |
| `resolve` | Simple three-way merge between two heads; avoids criss-cross merge edge cases but does not detect renames as well as `ort`. |
| `octopus` | Default when merging **more than two branches** at once. Refuses to proceed if manual conflict resolution is required. |
| `ours` | Creates a merge commit using **only** the current branch's tree, completely ignoring all changes from the other branch(es). Useful for superseding an old development history. |
| `subtree` | Modified `ort` strategy where one tree is adjusted to match a subdirectory of the other (used when merging a subproject into a subdirectory). |

## Common Strategy Options (`-X`)

Used with `ort` (or legacy `recursive`) to fine-tune conflict resolution:

| Option | Behavior |
| --- | --- |
| `-X ours` | Automatically resolves conflicting hunks in favor of the current branch while still merging non-conflicting incoming changes. |
| `-X theirs` | Automatically resolves conflicting hunks in favor of the incoming branch while still merging non-conflicting current changes. |
| `-X ignore-space-change` | Ignores changes in the amount of whitespace when resolving conflicting hunks. |
| `-X ignore-all-space` | Ignores all whitespace differences when resolving conflicting hunks. |
| `-X patience` / `-X histogram` | Uses an alternative diff algorithm that often produces cleaner merges around moved or refactored blocks. |

> **Note:** Do not confuse `-s ours` with `-X ours`. `-s ours` discards **every** change from the incoming branch, whereas `-X ours` merges clean changes from both sides and only prefers yours on conflicting lines. There is no `-s theirs` strategy—use `-X theirs` instead.

## Examples

```bash
# Resolve conflicting hunks in favor of the incoming branch
git merge -X theirs feature-branch

# Merge multiple branches at once (uses octopus automatically)
git merge branch-a branch-b

# Record a merge while keeping only the current branch's files
git merge -s ours legacy-branch
```
