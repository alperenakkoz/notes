# Parameter Substitution

Parameter expansion provides default values, default assignments, alternate values, and required-variable checks depending on whether a variable is **unset**, **set but empty**, or **set and non-empty**.

## Operator Matrix

Adding a colon (`:`) treats an **empty** string (`""`) the same as **unset**.

| Expression | `p` is set & non-empty | `p` is set & empty (`""`) | `p` is unset |
| --- | --- | --- | --- |
| `${p-default}` | `$p` | `""` | `default` |
| `${p:-default}` | `$p` | `default` | `default` |
| `${p=default}` | `$p` | `""` | assigns `p=default`, returns `default` |
| `${p:=default}` | `$p` | assigns `p=default`, returns `default` | assigns `p=default`, returns `default` |
| `${p+alt}` | `alt` | `alt` | `""` |
| `${p:+alt}` | `alt` | `""` | `""` |
| `${p?msg}` | `$p` | `""` | prints `msg` to `STDERR` and exits |
| `${p:?msg}` | `$p` | prints `msg` to `STDERR` and exits | prints `msg` to `STDERR` and exits |

## Examples

### Default Value (`-` / `:-`)

Uses a fallback value without modifying the variable.

```bash
var1=1
var2=2
echo "${var1-$var2}"   # 1

var1=""
echo "${var1-$var2}"   # (empty output — var1 is set)
echo "${var1:-$var2}"  # 2 (var1 is empty, so default is used)
```

### Assign Default Value (`=` / `:=`)

Assigns the default to the variable if unset (or empty with `:=`) and returns it.

```bash
echo "${varz=abc}"     # abc (and sets varz=abc)
echo "${varz=xyz}"     # abc (already set above)
```

### Alternate Value (`+` / `:+`)

Returns an alternate value only when the variable is set (and non-empty with `:+`).

```bash
a="${p+xyz}"
echo "$a"              # (empty output — p is unset)

p=5
a="${p+xyz}"
echo "$a"              # xyz
```

### Require Value (`?` / `:?`)

Prints an error message to `STDERR` and aborts a non-interactive script if the variable is missing.

```bash
# Abort with a helpful message if API_TOKEN is unset or empty
: "${API_TOKEN:?API_TOKEN must be set}"
```
