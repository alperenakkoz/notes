# AWK

**`awk`** processes structured text line by line, splitting each input record into **fields**. By default, fields are separated by whitespace (customizable with `-F`).

## Program Structure

```bash
awk '
  BEGIN { action }                    # Runs once before reading input
  expression or /pattern/ { action }  # Runs for each matching line
  END   { action }                    # Runs once after all input is read
' input-file
```

## Built-in Variables

| Variable | Meaning | Default |
| --- | --- | --- |
| `$0` | Entire current input line | — |
| `$1`, `$2`, … | Individual fields in the current line | — |
| `NR` | Total number of input records (lines) read so far | `0` |
| `FNR` | Record number within the current input file | `0` |
| `NF` | Number of fields in the current record (`$NF` is the last field) | — |
| `FS` | Input field separator (set via `-F` or in `BEGIN`) | Whitespace |
| `RS` | Input record separator | Newline (`\n`) |
| `OFS` | Output field separator (used between comma-separated `print` args) | Space (`" "`) |
| `ORS` | Output record separator (appended to each `print`) | Newline (`\n`) |

## Common Examples

```bash
# Print all lines
awk '{print}' poem.txt

# Print lines matching a regex pattern
awk '/month/ {print}' poem.txt

# Print the first and fourth fields
awk '{print $1, $4}' poem.txt

# Print line numbers followed by the full line
awk '{print NR, $0}' poem.txt

# Print the last field of each line
awk '{print $NF}' poem.txt

# Use a custom field delimiter (-F)
awk -F: '{print $1, $7}' /etc/passwd

# Sum values in column 2 and print the total
awk '{sum += $2} END {print "Total:", sum}' numbers.txt
```

- [AWK command in Unix/Linux with examples — GeeksforGeeks](https://www.geeksforgeeks.org/awk-command-unixlinux-examples/)

<figure><img src="https://miro.medium.com/v2/resize:fit:770/1*OMWnCCHWi95gWdPMEul4vA.png" alt="" height="459" width="700"><figcaption><p><a href="https://wizardzines.com/comics/awk/">awk</a></p></figcaption></figure>
