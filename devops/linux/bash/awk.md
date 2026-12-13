# AWK

**`awk`** splits each line of input into **fields**. By default, a field is a sequence of non-whitespace characters separated by whitespace (customizable with `-F`).

```bash
awk '
  BEGIN { action }
  expression or /pattern/ { action }
  END   { action }
' input-file
```

## Built-in Variables

`awk` exposes field variables (`$1`, `$2`, `$3`, ..., with `$0` representing the entire line) along with several built-in variables:

- **`NR`**: Current count of input **records** (lines read so far).
- **`NF`**: **Number of fields** in the current record.
- **`FS`**: Input **field separator** (default: whitespace — spaces and tabs). Typically changed via `-F` or in `BEGIN`.
- **`RS`**: Input **record separator** (default: newline).
- **`OFS`**: **Output field separator** used when printing comma-separated fields (default: space).
- **`ORS`**: **Output record separator** appended to each `print` statement (default: newline).

## Examples

```bash
awk '{print}' poem.txt          # Print all lines
awk '/month/ {print}' poem.txt  # Print lines containing "month"
awk '{print $1, $4}' poem.txt   # Print the first and fourth fields
awk '{print NR, $0}' poem.txt   # Print line numbers followed by the line
awk '{print $NF}' poem.txt      # Print the last field of each line
```

[AWK command in Unix/Linux with examples — GeeksforGeeks](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/)

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*OMWnCCHWi95gWdPMEul4vA.png" alt="" height="459" width="700"><figcaption><p><a href="https://wizardzines.com/comics/awk/">awk</a></p></figcaption></figure>
