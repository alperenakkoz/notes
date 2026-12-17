# find

`find` searches directory trees recursively for files and directories matching specified criteria such as name, type, size, modification time, ownership, or permissions.

## Common Options

| Option | Purpose | Example |
| --- | --- | --- |
| `-name` / `-iname` | Match filename (case-sensitive / case-insensitive) | `-iname "*.log"` |
| `-type` | Filter by type (`f` file, `d` directory, `l` symlink) | `-type f` |
| `-maxdepth N` | Limit directory traversal depth | `-maxdepth 2` |
| `-mtime` / `-mmin` | Filter by modification time (days / minutes) | `-mtime -7` |
| `-size` | Filter by file size (`c` bytes, `k` KiB, `M` MiB, `G` GiB) | `-size +100M` |
| `-perm` | Filter by permission mode | `-perm 755` |
| `-user` / `-group` | Filter by owner or group | `-user nginx` |
| `-empty` | Match empty files or directories | `-empty` |
| `-delete` | Delete matching entries (place at the end) | `-delete` |
| `-exec cmd {} +` | Run a command on batched results (`\;` runs once per match) | `-exec chmod 644 {} +` |

## Basic Searches

```bash
# Find files by name (use -iname for case-insensitive)
find /path/to/search -name "filename"

# Find files with a specific extension
find /path/to/search -name "*.txt"

# Find by type (f = regular file, d = directory, l = symlink)
find /path/to/search -type f
find /path/to/search -type d

# Limit search depth to 2 levels
find /path/to/search -maxdepth 2 -type f

# Find empty files or directories
find /path/to/search -empty
```

## Filtering by Time, Size, Permissions & Ownership

```bash
# Files modified relative to N days ago
find /path/to/search -mtime -N    # Modified within the last N days
find /path/to/search -mtime +N    # Modified more than N days ago
find /path/to/search -mtime N     # Modified N days ago

# Files based on size
find /path/to/search -size +100M  # Larger than 100 MiB
find /path/to/search -size -10k   # Smaller than 10 KiB
find /path/to/search -size 1G     # Rounded size of 1 GiB

# Files with specific permissions
find /path/to/search -perm 755    # Exact permissions (rwxr-xr-x)
find /path/to/search -perm /777   # At least one of these permission bits set

# Search by file owner or group
find /path/to/search -user username
find /path/to/search -group groupname

# Combine multiple criteria (implicit AND)
find /path/to/search -name "*.log" -size +50M
```

## Executing Actions

```bash
# Run a command once per file (\;) vs. batched (+)
find /path/to/search -type f -exec command {} \;
find /path/to/search -type f -exec ls -lh {} +

# Delete matching files (test without -delete first)
find /path/to/search -type f -name "*.tmp" -delete

# Safely pipe filenames containing spaces to xargs
find /path/to/search -type f -name "*.log" -print0 | xargs -0 rm -f
```

> **Tip:** Prefer `-exec command {} +` over `-exec command {} \;` when the target command accepts multiple arguments — it batches files into fewer invocations and runs significantly faster.
