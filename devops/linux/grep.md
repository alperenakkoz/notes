# grep

`grep` searches text streams or files for lines matching a pattern or regular expression.

> **Note:** `egrep` and `fgrep` are deprecated (GNU `grep` 3.8+ emits warnings when invoking them). Use `grep -E` for extended regular expressions and `grep -F` for fixed literal strings instead.

## Common Flags

| Flag | Purpose |
| --- | --- |
| `-i` | Case-insensitive match |
| `-r` / `-R` | Recursive search (`-R` also follows symlinks) |
| `-n` | Print line numbers alongside matches |
| `-v` | Invert match (lines that do **not** match) |
| `-w` | Match whole words only |
| `-o` | Print only the matched portion of each line |
| `-c` | Print the count of matching lines per file |
| `-l` / `-L` | List filenames with matches (`-l`) or without matches (`-L`) |
| `-E` | Extended regular expressions (replaces `egrep`) |
| `-F` | Fixed literal string match — no regex (replaces `fgrep`) |
| `-P` | Perl-compatible regular expressions (GNU `grep`) |
| `-C N` / `-B N` / `-A N` | Show `N` lines of context around / before / after each match |
| `--include` / `--exclude-dir` | Filter files or skip directories during recursive search |

## Basic & Pattern Matching

```bash
# Basic text search (case-sensitive)
grep "search-term" filename

# Case-insensitive search
grep -i "search-term" filename

# Match whole words only (not partial matches)
grep -w "search-term" filename

# Invert match (show lines that do NOT match)
grep -v "search-term" filename

# Extended regex (OR condition)
grep -E "pattern1|pattern2" filename

# Fixed literal string search (ignores regex metacharacters)
grep -F "192.168.1.1" filename
```

## Output Formatting & Context

```bash
# Show line numbers alongside matching lines
grep -n "search-term" filename

# Show only the matching part of each line
grep -o "search-term" filename

# Display the count of matching lines
grep -c "search-term" filename

# Show surrounding context lines around matches
grep -C 3 "search-term" filename  # 3 lines before and after
grep -B 2 "search-term" filename  # 2 lines before
grep -A 4 "search-term" filename  # 4 lines after
```

## Files, Directories & Logs

```bash
# Search recursively in a directory
grep -r "search-term" /path/to/directory

# Recursive search filtering by extension and skipping .git
grep -rn --include="*.py" --exclude-dir=".git" "search-term" .

# Search across multiple files
grep "search-term" file1 file2 file3

# List filenames that contain (or do not contain) a match
grep -l "search-term" *
grep -L "search-term" *

# Treat binary files as text
grep -a "search-term" binaryfile

# Search inside gzip-compressed files
zgrep "search-term" filename.gz

# Monitor logs in real time (flush output line-by-line in a pipeline)
tail -f /var/log/syslog | grep --line-buffered "search-term"
```

> **Tip:** For fast recursive searches across large source-code repositories, `rg` (**ripgrep**) is a popular modern alternative that respects `.gitignore` automatically.
