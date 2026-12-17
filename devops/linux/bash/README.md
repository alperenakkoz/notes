# Bash

**Bash** (*Bourne Again Shell*) is a command-line shell and scripting language used on Unix-like operating systems such as Linux and macOS for file manipulation, running programs, and automating tasks.

> **Tip:** Use shell scripts for small utilities and simple wrappers. For complex logic, data structures, or error handling, prefer a general-purpose language like Python. Run **[ShellCheck](https://www.shellcheck.net/)** (`shellcheck script.sh`) to catch common scripting bugs automatically.

## Shebang (`#!`)

Placed on the first line of a script, the shebang tells the system which interpreter should execute the file.

```bash
#!/usr/bin/env bash    # Portable across systems (e.g., Linux, macOS, Nix)
#!/bin/bash            # Direct path on standard Linux systems
#!/usr/bin/env python3
```

## Running Scripts

```bash
bash scriptname.sh
sh scriptname.sh

# Make executable and run directly
chmod +x scriptname.sh
./scriptname.sh

# Execute in the current shell environment (variables persist)
source scriptname.sh
. scriptname.sh
```

## Bash Options & Strict Mode

Options control shell and script execution behavior. Adding `set -euo pipefail` at the top of scripts is the standard "strict mode" to fail fast on errors.

| Option | Long Form | Effect |
| --- | --- | --- |
| `-e` | `-o errexit` | Exit immediately if a command exits with a non-zero status |
| `-u` | `-o nounset` | Treat references to unset variables as an error |
| `-o pipefail` | `-o pipefail` | Return the exit status of the last failing command in a pipeline |
| `-x` | `-o xtrace` | Print each expanded command before executing it (debugging) |
| `-C` | `-o noclobber` | Prevent overwriting existing files with `>` redirection |

```bash
# Recommended strict mode at the top of Bash scripts
set -euo pipefail

# Enable / disable an option dynamically
set -x   # Enable debug tracing
set +x   # Disable debug tracing
```

- [The set Command in Linux — Baeldung on Linux](https://www.baeldung.com/linux/set-command)

## Exit Codes

Exit codes range from `0` to `255`; only `0` indicates success.

- [How to use exit codes in Linux — GeeksforGeeks](https://www.geeksforgeeks.org/how-to-use-exit-code-to-read-from-terminal-from-script-and-with-logical-operators/)

```bash
echo "It will print 0"
# Print the exit code of the previous command
echo $?
```

## Quotes & Command Substitution

```bash
name="Hello"

# Double quotes expand variables and command substitutions
echo "This is $name"
# Output: This is Hello

# Single quotes preserve literal text
echo 'This is $name'
# Output: This is $name

# Command substitution: always prefer $(...) over legacy backticks (`...`)
echo "$(pwd)"
```

> **Note:** Always prefer `$(...)` over backticks (`` `...` ``) — it nests cleanly and avoids subtle escaping issues.

## Variables

Bash variables are stored as strings by default, though Bash supports integer arithmetic inside `(( ... ))` and numeric comparisons depending on context.

```bash
# Assignment (no spaces around =)
var=5
var2="1 2 3"

# Always quote variable expansions to prevent word splitting
echo "$var" "$var2"
```

### Arrays

```bash
# Declare an indexed array
my_array=( 0 one two 3 four )
declare -a new_array

# Assign by index
my_array[5]=5

# All elements as separate words (use this in loops)
echo "${my_array[@]}"   # 0 one two 3 four 5

# All elements as a single string
echo "${my_array[*]}"   # 0 one two 3 four 5

# Number of elements
echo "${#my_array[@]}"  # 6

# Slice: ${array[@]:offset:length}
echo "${my_array[@]:3:10}"  # 3 four 5

# Associative array (key-value map, Bash 4+)
declare -A ports=( [http]=80 [https]=443 )
echo "${ports[https]}"      # 443
```

- [Bash `read` Builtin Command — Linuxize](https://linuxize.com/post/bash-read/)
