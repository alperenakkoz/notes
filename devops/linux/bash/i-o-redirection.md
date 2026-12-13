# I/O Redirection

Every process starts with three standard file descriptors:

- **`STDIN` (`0`)** — Standard input
- **`STDOUT` (`1`)** — Standard output
- **`STDERR` (`2`)** — Standard error

These (and any other open file descriptors) can be redirected to capture output, send it to files, or feed files as input.

```bash
# Input redirection
while read -r p; do
  echo "$p"
done < a.txt

# Output redirection
ls -a > list.txt    # Overwrite file
ls -a >> list.txt   # Append to file

# Redirect both STDOUT and STDERR to the same file
command &> filename
command >& filename         # Equivalent (Bash)
command > filename 2>&1     # Portable POSIX equivalent
```

## Pipes

Pipes (`|`) connect the `STDOUT` of one command to the `STDIN` of the next.

```bash
cat *.txt | sort
echo "${PIPESTATUS[@]}"
```
