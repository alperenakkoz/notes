# Manipulating Strings

Bash provides built-in parameter expansion for common string operations (slicing, trimming, search-and-replace, and case conversion) without spawning external tools like `sed` or `awk`.

## Cheat Sheet

| Operation | Syntax | Description |
| --- | --- | --- |
| Length | `${#s}` | Number of characters in `s` |
| Substring | `${s:offset:length}` | Extract `length` chars starting at `offset` (0-indexed) |
| Strip shortest prefix | `${s#pattern}` | Remove shortest match of glob `pattern` from the front |
| Strip longest prefix | `${s##pattern}` | Remove longest match of glob `pattern` from the front |
| Strip shortest suffix | `${s%pattern}` | Remove shortest match of glob `pattern` from the back |
| Strip longest suffix | `${s%%pattern}` | Remove longest match of glob `pattern` from the back |
| Replace first | `${s/pattern/replacement}` | Replace first match of `pattern` |
| Replace all | `${s//pattern/replacement}` | Replace all matches of `pattern` |
| Anchor replace | `${s/#pat/rep}` / `${s/%pat/rep}` | Replace only at the start (`#`) or end (`%`) |
| Uppercase (Bash 4+) | `${s^}` / `${s^^}` | Uppercase first character (`^`) or all characters (`^^`) |
| Lowercase (Bash 4+) | `${s,}` / `${s,,}` | Lowercase first character (`,`) or all characters (`,,`) |

## Examples

```bash
s="abcdefc"

# Length
echo "${#s}"         # 7

# Substring: ${var:offset:length}
echo "${s:1:2}"      # bc

# Delete matching prefix from the front (# = shortest, ## = longest)
echo "${s#a*c}"      # defc
echo "${s##a*c}"     # (empty string)

# Delete matching suffix from the back (% = shortest, %% = longest)
echo "${s%c*}"       # abcdef
echo "${s%%c*}"      # ab

# Replace: ${var/pattern/replacement} (omit replacement to delete)
echo "${s/c/z}"      # abzdefc  (replace first match)
echo "${s//c/z}"     # abzdefz  (replace all matches)
echo "${s//c}"       # abdef    (delete all matches)
echo "${s/#a/z}"     # zbcdefc  (anchored at start)
echo "${s/%c/z}"     # abcdefz  (anchored at end)

# Case conversion (Bash 4+)
echo "${s^^}"        # ABCDEFC  (all uppercase)
echo "${s^}"         # Abcdefc  (first character uppercase)
echo "${s,,}"        # abcdefc  (all lowercase)

# Concatenation
echo "${s}${s}"      # abcdefcabcdefc
```
