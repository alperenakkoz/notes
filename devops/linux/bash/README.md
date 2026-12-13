# Bash

**Bash** (*Bourne Again Shell*) is a command-line shell and scripting language used on Unix-like operating systems such as Linux and macOS for file manipulation, running programs, and automating tasks.

> **Info:** Use shell scripts for small utilities and simple wrappers. For complex logic, prefer a general-purpose language like Python.

## Shebang (`#!`)

Placed on the first line of a script, the shebang tells the system which interpreter should execute the file.

```bash
#!/bin/bash
#!/usr/bin/env python3
```

## Running Scripts

```bash
bash scriptname.sh
sh scriptname.sh

# Make executable and run directly
chmod +x scriptname.sh
./scriptname.sh

# Execute in the current shell environment
source scriptname.sh
. scriptname.sh
```

## Bash Options

Options control shell and script execution behavior.

[The set Command in Linux — Baeldung on Linux](https://www.baeldung.com/linux/set-command)

```bash
# Enable an option (equivalent forms)
set -o errexit
set -e

# Disable an option (equivalent forms)
set +o errexit
set +e

# Common flags:
# -e : Exit immediately if a command returns a non-zero status
# -C : Prevent overwriting existing files with output redirection (noclobber)
# -x : Print each command before executing it (debugging)
# -u : Treat unset variables as an error
```

## Exit Codes

Exit codes range from `0` to `255`; only `0` indicates success.

[How to use exit codes in Linux — GeeksforGeeks](https://www.geeksforgeeks.org/how-to-use-exit-code-to-read-from-terminal-from-script-and-with-logical-operators/)

```bash
echo "It will print 0"
# Print the exit code of the previous command
echo $?
```

## Quotes

Bash has three quoting styles: double quotes, single quotes, and backticks (legacy command substitution; prefer `$(...)`).

```bash
name="Hello"

# Double quotes expand variables
echo "This is $name"
# Output: This is Hello

# Single quotes preserve literal text
echo 'This is $name'
# Output: This is $name

# Command substitution: $(...) is preferred over backticks
echo "$(pwd)"
echo `pwd`
```

## Variables

Bash variables are stored as character strings, though Bash supports arithmetic operations and numeric comparisons depending on context.

```bash
# Assignment (no spaces around =)
var=5
var2="1 2 3"

# Referencing variables
echo "$var" "$var2"
```

### Arrays

```bash
# Declare an array
my_array=( 0 one two 3 four )
declare -a new_array

# Assign by index
my_array[5]=5

# All elements as separate words
echo "${my_array[@]}"   # 0 one two 3 four 5

# All elements as a single string
echo "${my_array[*]}"   # 0 one two 3 four 5

# Number of elements
echo "${#my_array[@]}"  # 6
echo "${#my_array[*]}"  # 6

# Slice: ${array[@]:offset:length}
echo "${my_array[@]:3:10}"  # 3 four 5
```

[Bash `read` Builtin Command — Linuxize](https://linuxize.com/post/bash-read/)
