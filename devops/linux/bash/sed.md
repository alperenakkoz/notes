# SED

**`sed`** (*stream editor*) performs non-interactive text transformations on input read from a file or a pipe.

## Common Flags

| Flag | Purpose |
| --- | --- |
| `-n` | Suppress automatic printing of every line (pair with `p`) |
| `-E` | Enable Extended Regular Expressions (ERE) |
| `-i` | Edit files in place (GNU `sed`: `-i`; BSD/macOS `sed`: `-i ''`) |
| `-e 'cmd'` | Supply multiple `sed` expressions in one invocation |
| `s/pat/rep/g` | `g` flag replaces **all** matches on each line (default is first match only) |
| `s/pat/rep/I` | Case-insensitive match (GNU `sed`) |

> **Note:** `sed -i` works on Linux (GNU `sed`), while macOS/BSD `sed` requires an explicit empty backup extension: `sed -i '' 's/old/new/g' file.txt`.

## Addresses & Substitution

**Addresses** determine which line(s) a `sed` command applies to.

```bash
# Replace first match on lines 5 through 10
sed '5,10s/hello/world/' input.txt > output.txt

# Replace all matches (g) on lines matching "sea"
sed '/sea/s/hello/world/g' input.txt > output.txt

# Replace only on lines that do NOT match "sea"
sed '/sea/!s/hello/world/g' input.txt > output.txt

# Use an alternate delimiter (e.g., #) when patterns contain /
# -i edits the file in place without printing to stdout
sed -i '/^username:/ s#/usr/sbin/nologin#/bin/bash#' "$o_file"

# Print only lines 10 through 20
sed -n '10,20p' input.txt

# Delete blank lines and comment lines
sed -E '/^\s*($|#)/d' config.conf
```

## Common Commands

| Command | Description |
| --- | --- |
| `a text` | Append `text` below the current line. |
| `c text` | Replace (change) the current line with `text`. |
| `d` | Delete the current line. |
| `i text` | Insert `text` above the current line. |
| `p` | Print the current pattern space. |
| `r filename` | Read and insert the contents of `filename`. |
| `s/regexp/replacement/flags` | Search and replace text. |
| `w filename` | Write the current pattern space to `filename`. |
| `y/source-chars/dest-chars/` | Transliterate each character in `source-chars` to the corresponding character in `dest-chars`. |

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*shvRKdUdTF2qdoHyM6qNZQ.png" alt="" height="459" width="700"><figcaption><p><a href="https://wizardzines.com/comics/sed/">sed</a></p></figcaption></figure>

- [Sed Command in Linux/Unix with examples — GeeksforGeeks](https://www.geeksforgeeks.org/sed-command-in-linux-unix-with-examples/)
