# Loops

Bash supports `for`, `while`, and `until` loops for iterating over lists, arrays, numeric ranges, and command output.

## `for` Loop

```bash
# Iterate over a list of items
for arg in item1 item2 item3; do
  echo "$arg"
done

# Iterate over an array safely (preserves elements containing spaces)
arr=("first item" "second item" "third")
for item in "${arr[@]}"; do
  echo "$item"
done

# C-style numeric for loop
for (( i = 0; i < ${#arr[@]}; i++ )); do
  echo "$i: ${arr[i]}"
done
```

## `while` Loop

Runs as long as the condition succeeds (exit code `0`).

```bash
# Numeric counter
count=0
while (( count < 5 )); do
  echo "$count"
  (( count++ ))
done

# Idiomatic way to read a file line by line
while IFS= read -r line; do
  echo "$line"
done < input.txt
```

> **Note:** Setting `IFS=` prevents trimming leading/trailing whitespace, and `-r` prevents backslash escapes from being interpreted.

## `until` Loop

Opposite of `while`: runs until the condition succeeds (exit code `0`).

```bash
# Wait until a service port responds
until curl -sf http://localhost:8080/health > /dev/null; do
  echo "Waiting for service..."
  sleep 2
done
```

## Loop Control

- `continue` — Skip the remainder of the current iteration and proceed to the next.
- `break` — Exit the loop immediately (optional numeric argument `break 2` exits nested loops).
