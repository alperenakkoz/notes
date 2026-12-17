# `.dockerignore`

A `.dockerignore` file excludes files and directories from the Docker build context before it is sent to BuildKit—reducing build transfer time, avoiding cache invalidation, and preventing secrets or local artifacts from leaking into images.

Source: [Docker Docs — `.dockerignore` files](https://docs.docker.com/build/concepts/context/#dockerignore-files)

## Common Example

```text
# Dependencies and build artifacts
node_modules
dist
**/__pycache__

# Version control and IDE files
.git
.gitignore
.vscode

# Local secrets and environment files
.env
*.pem
```

## Pattern Rules

| Rule | Behavior |
| --- | --- |
| `# comment` | Ignored. |
| `*/temp*` | Excludes files/directories starting with `temp` in any immediate subdirectory of the root (e.g., `/somedir/temporary.txt`, `/somedir/temp`). |
| `*/*/temp*` | Excludes files/directories starting with `temp` two levels below the root (e.g., `/somedir/subdir/temporary.txt`). |
| `**/temp*` | Excludes files/directories starting with `temp` at **any** directory depth (including root). |
| `temp?` | Excludes files/directories in the root whose names are `temp` followed by a single character (e.g., `/tempa`, `/tempb`). |

## [Negating Matches](https://docs.docker.com/build/concepts/context/#negating-matches)

Prepend a line with `!` to re-include a path excluded by an earlier rule:

```text
*.md
!README.md
```

All Markdown files directly in the context root *except* `README.md` are excluded. Markdown files inside subdirectories are still included unless matched with `**/*.md`.

> **Tip:** With BuildKit, you can define Dockerfile-specific ignore files by naming them `<Dockerfile-name>.dockerignore` (for example, `prod.Dockerfile.dockerignore`). If present, BuildKit uses it instead of the default `.dockerignore`.
