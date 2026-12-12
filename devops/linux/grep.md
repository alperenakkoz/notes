# Grep

```bash
# 1. Basic text search (case-sensitive)
grep "search-term" filename

# 2. Search recursively in directories
grep -r "search-term" /path/to/directory

# 3. Case-insensitive search
grep -i "search-term" filename

# 4. Search for whole words (not partial matches)
grep -w "search-term" filename

# 5. Show line numbers along with matching lines
grep -n "search-term" filename

# 6. Invert match (show lines that do not match the pattern)
grep -v "search-term" filename

# 7. Search for multiple patterns (OR condition)
grep -E "pattern1|pattern2" filename  # Use -E for extended regex

# 8. Show only matching part of the line
grep -o "search-term" filename

# 9. Search for patterns with regular expressions
grep -E "regex-pattern" filename

# 10. Search for patterns in multiple files
grep "search-term" file1 file2 file3

# 11. Display count of matching lines
grep -c "search-term" filename

# 12. Display files with matches (without showing the lines)
grep -l "search-term" *

# 13. Display lines not matching a pattern (opposite of -v)
grep -L "search-term" *

# 14. Search for patterns in all files of a directory
grep "search-term" /path/to/directory/*

# 15. Search and show matching lines with a specified context (before/after lines)
grep -C 3 "search-term" filename  # 3 lines before/after match
grep -B 2 "search-term" filename  # 2 lines before match
grep -A 4 "search-term" filename  # 4 lines after match

# 16. Search for binary files (show matches in binary files)
grep -a "search-term" binaryfile

# 17. Search in compressed files (gzip)
zgrep "search-term" filename.gz

# 18. Search through logs and continuously display matches (useful for monitoring logs)
grep --line-buffered "search-term" /var/log/syslog

```
