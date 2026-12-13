# Manipulating Strings

Bash provides built-in parameter expansion for common string operations without spawning external tools.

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
# Use # or % after / to anchor replacement to the start or end (e.g., ${s/#a/z}, ${s/%c/z})

# Case conversion (Bash 4+): ^ / ^^ for uppercase, , / ,, for lowercase
echo "${s^^}"        # ABCDEFC  (all uppercase)
echo "${s^}"         # Abcdefc  (first character uppercase)
echo "${s,,}"        # abcdefc  (all lowercase)

# Concatenation
echo "${s}${s}"      # abcdefcabcdefc
```
