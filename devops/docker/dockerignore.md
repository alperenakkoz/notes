# `.dockerignore`

Use a `.dockerignore` file to exclude files or directories from the build context. This avoids sending unnecessary files to the builder, improving build speed—especially with remote builders.

```text
# .dockerignore
node_modules
bar
```

| Rule | Behavior |
| --- | --- |
| `# comment` | Ignored. |
| `*/temp*` | Exclude files and directories starting with `temp` in any immediate subdirectory of the root (e.g., `/somedir/temporary.txt`, `/somedir/temp`). |
| `*/*/temp*` | Exclude files and directories starting with `temp` in any subdirectory two levels below the root (e.g., `/somedir/subdir/temporary.txt`). |
| `temp?` | Exclude files and directories in the root directory whose names are `temp` followed by a single character (e.g., `/tempa`, `/tempb`). |

## [Negating Matches](https://docs.docker.com/build/concepts/context/#negating-matches)

Prepend a line with `!` to make an exception to an exclusion rule:

```text
*.md
!README.md
```

All Markdown files directly in the context root *except* `README.md` are excluded. Markdown files inside subdirectories are still included.
