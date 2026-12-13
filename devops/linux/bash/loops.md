# Loops

Use `continue` to skip to the next iteration and `break` to exit a loop early.

## `for` Loop

```bash
# C-style for loop
for (( i=0; i < ${#arr[*]}; i++ )); do
  # commands
done

# Iterate over a list of items
for arg in item1 item2 item3; do
  # commands
done
```

## `while` Loop

```bash
# Runs while the condition is true (stops when false)
while [ condition ]; do
  # commands
done
```

## `until` Loop

```bash
# Opposite of while: runs until the condition becomes true
until [ condition ]; do
  # commands
done
```
