# find

`find` searches directory trees recursively for files and directories matching specified criteria (name, type, size, modification time, permissions, etc.).

```bash
# 1. Find files by name (use -iname for case-insensitive)
find /path/to/search -name "filename"

# 2. Find files with a specific extension
find /path/to/search -name "*.txt"

# 3. Find by type (f = regular file, d = directory, l = symlink)
find /path/to/search -type f      # Find files
find /path/to/search -type d      # Find directories

# 4. Find files modified relative to N days ago
find /path/to/search -mtime -N    # Modified within the last N days
find /path/to/search -mtime +N    # Modified more than N days ago
find /path/to/search -mtime N     # Modified N days ago

# 5. Find files based on size
find /path/to/search -size +100M  # Larger than 100 MiB
find /path/to/search -size -10k   # Smaller than 10 KiB
find /path/to/search -size 1G     # Rounded size of 1 GiB

# 6. Find files with specific permissions
find /path/to/search -perm 755    # Exact permissions (rwxr-xr-x)
find /path/to/search -perm /777   # At least one of these permission bits set

# 7. Execute a command on each found file
find /path/to/search -type f -exec command {} \;     # Run a command on each file
find /path/to/search -type f -exec rm -f {} \;       # Delete each found file (or use -delete)

# 8. Search by file owner or group
find /path/to/search -user username    # Owned by a specific user
find /path/to/search -group groupname  # Owned by a specific group

# 9. Find empty files or directories
find /path/to/search -empty

# 10. Combine multiple search criteria (implicit AND)
find /path/to/search -name "*.log" -size +50M

# 11. Display found files with human-readable details
find /path/to/search -type f -exec ls -lh {} \;
```
