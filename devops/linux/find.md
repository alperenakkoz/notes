# find

```bash
# 1. Find files by name
find /path/to/search -name "filename"

# 2. Find files with a specific extension
find /path/to/search -name "*.txt"

# 3. Find files by type (f = regular file, d = directory)
find /path/to/search -type f      # Find files
find /path/to/search -type d      # Find directories

# 4. Find files modified within the last N days
find /path/to/search -mtime -N    # Files modified in the last N days
find /path/to/search -mtime +N    # Files modified more than N days ago
find /path/to/search -mtime N     # Files modified exactly N days ago

# 5. Find files based on size
find /path/to/search -size +100M  # Files larger than 100MB
find /path/to/search -size -10k   # Files smaller than 10KB
find /path/to/search -size 1G     # Files exactly 1GB

# 6. Find files with specific permissions
find /path/to/search -perm 755    # Files with exact permissions (rwxr-xr-x)
find /path/to/search -perm /777   # Files with at least one of these permissions

# 7. Execute a command on each found file (e.g., delete)
find /path/to/search -type f -exec command {} \;     # Run a command on each file
find /path/to/search -type f -exec rm -f {} \;       # Delete each file found

# 8. Search by file owner or group
find /path/to/search -user username    # Files owned by a specific user
find /path/to/search -group groupname  # Files owned by a specific group

# 9. Find empty files or directories
find /path/to/search -empty            # Find empty files and directories

# 10. Combine multiple search criteria (e.g., name and size)
find /path/to/search -name "*.log" -size +50M   # Find .log files larger than 50MB

# 11. Find files and display results in a human-readable format
find /path/to/search -type f -exec ls -lh {} \;   # List found files with detailed info

```
