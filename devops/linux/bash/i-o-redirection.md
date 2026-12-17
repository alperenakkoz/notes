# I/O Redirection

Every Linux process starts with three standard file descriptors that can be redirected to files, discarded, or connected via pipes.

## Standard File Descriptors

| FD | Name | Description |
| --- | --- | --- |
| `0` | `STDIN` | Standard input |
| `1` | `STDOUT` | Standard output |
| `2` | `STDERR` | Standard error |

## Redirection Operators

| Operator | Effect |
| --- | --- |
| `cmd < file` | Read `STDIN` from `file` |
| `cmd > file` | Redirect `STDOUT` to `file` (overwrite) |
| `cmd >> file` | Redirect `STDOUT` to `file` (append) |
| `cmd 2> file` | Redirect `STDERR` to `file` |
| `cmd > file 2>&1` | Redirect both `STDOUT` and `STDERR` to `file` (POSIX portable) |
| `cmd &> file` | Redirect both `STDOUT` and `STDERR` to `file` (Bash shorthand) |
| `cmd &>> file` | Append both `STDOUT` and `STDERR` to `file` (Bash shorthand) |
| `cmd > /dev/null 2>&1` | Discard all output (silence command) |

## Examples

```bash
# Input redirection (read a file line by line)
while IFS= read -r line; do
  echo "$line"
done < a.txt

# Output redirection
ls -a > list.txt    # Overwrite file
ls -a >> list.txt   # Append to file

# Separate STDOUT and STDERR
command > out.log 2> err.log

# Redirect both STDOUT and STDERR to the same file
command &> combined.log         # Bash shorthand
command > combined.log 2>&1     # Portable POSIX equivalent
```

## Pipes

Pipes (`|`) connect the `STDOUT` of one command to the `STDIN` of the next (use `|&` in Bash to pipe both `STDOUT` and `STDERR`).

```bash
cat *.txt | sort

# Inspect exit codes of every command in the last pipeline
echo "${PIPESTATUS[@]}"
```

> **Tip:** By default, a pipeline's exit status is only that of its **last** command. Enable `set -o pipefail` in scripts so a failure in an earlier stage is not silently ignored.
