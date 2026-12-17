# Style

Concise Bash scripting style and safety guidelines (based on the [Google Shell Style Guide](https://google.github.io/styleguide/shellguide.html)).

## Safety & Linting

- Start Bash scripts with a portable shebang and strict mode:

```bash
#!/usr/bin/env bash
set -euo pipefail
```

- Lint every script with **[ShellCheck](https://www.shellcheck.net/)** (`shellcheck script.sh`) and optionally format with **`shfmt`** (`shfmt -i 2 -w script.sh`).
- Prefer **`[[ ... ]]`** over `[ ... ]` for tests, **`(( ... ))`** for integer arithmetic, and **`$(...)`** over legacy backticks (`` `...` ``) for command substitution.

## Comments & Documentation

- Send all error messages to `STDERR` (`>&2`).
- Start each script with a brief description of its purpose.
- Document functions with:
  - Description of what the function does
  - **Globals**: Global variables read or modified
  - **Arguments**: Expected parameters
  - **Outputs**: Output written to `STDOUT` or `STDERR`
  - **Returns**: Non-default return/exit codes
- Use `TODO` comments for temporary workarounds or code that needs improvement.

## Formatting

- Indent with **2 spaces**; do not use tabs (except inside `<<-EOF` indented heredocs).
- For strings longer than 80 characters, prefer a here document or embedded newlines.
- Split long pipelines across multiple lines:

```bash
command1 \
  | command2 \
  | command3 \
  | command4
```

- Stay consistent with existing code in the repository.

## Naming & Variables

- Always quote variable expansions; prefer `"${var}"` over `"$var"`.
- Avoid brace-delimiting single-character shell specials or positional parameters (`$1`, `$?`, `$@`) unless needed to prevent ambiguity.
- **Function names**: Lowercase with underscores (`snake_case`). The `function` keyword is optional, but use it consistently.
- **Loop variables**: Name them to match the collection being iterated over.
- **Constants & environment variables**: `ALL_CAPS_WITH_UNDERSCORES`, declared at the top of the file.
- **Source filenames**: Lowercase, with underscores to separate words if needed.
- **Read-only variables**: Use `readonly` or `declare -r`.
- **Local variables**: Declare function-specific variables with `local`, keeping declaration and command-substitution assignment on separate lines so exit codes aren't masked:

```bash
local output
output="$(my_command)"
```

## Structure & Best Practices

- **Function placement**: Group all functions together just below constants; avoid mixing executable code between functions.
- **`main` function**: Required for scripts that contain at least one other function, invoked on the last line:

```bash
main "$@"
```

- Always check return values and return informative exit codes.
- Remember that `[` (and any subsequent command) resets `PIPESTATUS` — save it first if needed.
- Prefer shell built-ins (such as parameter expansion for string substitution) over spawning external processes like `sed`.
