# grep

`grep` searches text or files for lines matching a pattern or regular expression.

```bash
# 1. Basic text search (case-sensitive)
grep "search-term" filename

# 2. Search recursively in directories
grep -r "search-term" /path/to/directory

# 3. Case-insensitive search
grep -i "search-term" filename

# 4. Search for whole words only (not partial matches)
grep -w "search-term" filename

# 5. Show line numbers alongside matching lines
grep -n "search-term" filename

# 6. Invert match (show lines that do not match the pattern)
grep -v "search-term" filename

# 7. Search for multiple patterns (OR condition using extended regex)
grep -E "pattern1|pattern2" filename

# 8. Show only the matching part of each line
grep -o "search-term" filename

# 9. Search using extended regular expressions
grep -E "regex-pattern" filename

# 10. Search across multiple files
grep "search-term" file1 file2 file3

# 11. Display the count of matching lines
grep -c "search-term" filename

# 12. List filenames that contain a match (without printing lines)
grep -l "search-term" *

# 13. List filenames that do NOT contain a match (opposite of -l)
grep -L "search-term" *

# 14. Search in all files within a directory
grep "search-term" /path/to/directory/*

# 15. Show surrounding context lines around matches
grep -C 3 "search-term" filename  # 3 lines before and after
grep -B 2 "search-term" filename  # 2 lines before
grep -A 4 "search-term" filename  # 4 lines after

# 16. Treat binary files as text (show matches in binary files)
grep -a "search-term" binaryfile

# 17. Search inside gzip-compressed files
zgrep "search-term" filename.gz

# 18. Monitor logs in real time (flush output line-by-line in a pipeline)
tail -f /var/log/syslog | grep --line-buffered "search-term"
```
