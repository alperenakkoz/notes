# SED

**`sed`** (*stream editor*) performs text transformations on input read from a file or a pipe.

**Addresses** determine which line(s) a `sed` command is applied to.

```bash
# Replace only on lines 5 through 10
sed '5,10s/hello/world/' input.txt > output.txt

# Replace only on lines matching "sea"
sed '/sea/s/hello/world/' input.txt > output.txt

# Replace only on lines that do NOT match "sea"
sed '/sea/!s/hello/world/' input.txt > output.txt

# Use an alternate delimiter (e.g., #) when patterns contain /
# -i edits the file in place without printing to stdout
sed -i '/^username:/ s#/usr/sbin/nologin#/bin/bash#' "$o_file"

# Substitution syntax: s/regexp/replacement/flags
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

[Sed Command in Linux/Unix with examples — GeeksforGeeks](https://www.geeksforgeeks.org/sed-command-in-linux-unix-with-examples/)
