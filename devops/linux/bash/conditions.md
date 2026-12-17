# Conditions

Bash provides test expressions (`[[ ... ]]`, `[ ... ]`), arithmetic evaluation (`(( ... ))`), `if`/`elif`/`else`, `case`, and logical list constructs (`&&`, `||`) for branching.

## `[[ ... ]]` vs. `[ ... ]`

> **Tip:** Prefer **`[[ ... ]]`** in Bash scripts. It is a shell keyword that avoids word-splitting and pathname-expansion pitfalls, supports `&&` / `||` directly, and allows glob (`==`) and regex (`=~`) matching. Use `[ ... ]` (a synonym for `test`) only when you need POSIX `sh` portability.

```bash
# Extended test (recommended in Bash)
[[ -f "$file" && -r "$file" ]] && echo "Readable file"

# Pattern (glob) and regex matching inside [[ ... ]]
[[ "$name" == prod-* ]] && echo "Production host"
[[ "$version" =~ ^[0-9]+\.[0-9]+$ ]] && echo "Valid version"

# POSIX-compatible test (note: avoid deprecated -a / -o; chain separate [ ] instead)
[ -f "$file" ] && [ -r "$file" ] && echo "Readable file"
```

## Common Test Operators

| Category | Operator | Meaning |
| --- | --- | --- |
| **File** | `-e file` | Path exists |
| **File** | `-f file` | Regular file exists |
| **File** | `-d dir` | Directory exists |
| **File** | `-r` / `-w` / `-x` | File is readable / writable / executable |
| **File** | `-s file` | File exists and is non-empty |
| **String** | `-z str` / `-n str` | String is empty / non-empty |
| **String** | `==` / `!=` | String equality / inequality (`=` in POSIX `[ ]`) |
| **Integer** | `-eq` / `-ne` | Equal / not equal |
| **Integer** | `-lt` / `-le` | Less than / less than or equal |
| **Integer** | `-gt` / `-ge` | Greater than / greater than or equal |

## Arithmetic Evaluation (`(( ... ))`)

Use `(( ... ))` for integer math and numeric comparisons (preferred over the older `let` builtin). Inside `(( ... ))`, `$` is optional on variable names and standard operators (`<`, `<=`, `>`, `>=`, `==`, `!=`) work natively.

```bash
a=5
b=3
(( result = a + b ))
echo "Addition: $result"  # Output: 8

if (( a > b )); then
  echo "$a is greater than $b"
fi
```

## `if` / `elif` / `else`

```bash
if [[ "$env" == "prod" ]]; then
  echo "Running in production"
elif [[ "$env" == "staging" ]]; then
  echo "Running in staging"
else
  echo "Running in development"
fi
```

## `case` Statements

```bash
case "$EXPRESSION" in
  PATTERN_1)
    STATEMENTS
    ;;
  PATTERN_2|PATTERN_3)
    STATEMENTS
    ;;
  *)
    # Default fallback
    STATEMENTS
    ;;
esac
```

## List Constructs (`&&` and `||`)

```bash
# AND list: runs commands sequentially until one fails (non-zero exit code)
echo 1 && echo 2 && echo 3

# OR list: runs commands sequentially until one succeeds (exit code 0)
command_a || command_b || echo "Both failed"
```
