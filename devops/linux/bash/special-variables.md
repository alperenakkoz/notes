# Special Variables

Reference for Bash variable scopes, positional parameters, and built-in shell variables.

## Local Variables

Visible only within the function where they are declared.

```bash
func() {
  local var="$1"
  echo "$var"
}
func Hello  # Hello
```

## Environment Variables

Variables inherited by child processes that control shell and application behavior:

- **System-wide**: `/etc/environment`
- **Current session**: `export MYVAR=value`
- **All sessions for a user**: `~/.bashrc` or `~/.bash_profile`
- **During script execution**:

```bash
. ~/my_vars
source ~/my_vars  # Equivalent to .
env               # Print all environment variables
```

## Positional Parameters

Arguments passed to a script or function from the command line.

| Parameter | Meaning |
| --- | --- |
| `$0` | Name / path of the script or shell |
| `$1`, `$2`, …, `${10}` | Individual positional arguments (use braces for `10` and above) |
| `$#` | Total number of positional arguments |
| `"$@"` | All arguments as **separate quoted words** (preferred for forwarding/looping) |
| `"$*"` | All arguments joined into a **single string** separated by the first char of `IFS` |

```bash
echo "Script name: $0"
echo "First argument: $1"
echo "Total number of arguments: $#"

# Iterate over all arguments safely
for arg in "$@"; do
  echo "Argument: $arg"
done
```

## Special & Built-in Variables

| Variable | Meaning |
| --- | --- |
| `$?` | Exit status of the most recently executed foreground command (`0` = success) |
| `$$` | PID of the current shell process |
| `$!` | PID of the most recent background job (`&`) |
| `$_` | Last argument of the previous command |
| `$PATH` | Colon-separated directories searched for executable commands |
| `$HOME` | Current user's home directory |
| `$IFS` | Internal Field Separator used for word splitting (default: space, tab, newline) |
| `$RANDOM` | Random integer between `0` and `32767` on each reference |
| `$SECONDS` | Seconds elapsed since the shell started |
| `$LINENO` | Current line number in the executing script |
| `$BASH_VERSION` | Version string of the running Bash shell |
| `${PIPESTATUS[@]}` | Array of exit statuses for every command in the last pipeline |

```bash
# Exit status of the last command
ls non_existent_file 2>/dev/null
echo "Exit status: $?"

# PID of the last background job
sleep 10 &
echo "Background PID: $!"

# Pipeline exit statuses
true | false | true
echo "PIPESTATUS: ${PIPESTATUS[*]}"
```
