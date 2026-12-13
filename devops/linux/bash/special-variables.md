# Special Variables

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

Variables that affect shell and process behavior. They can be set at different scopes:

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

```bash
# $0 is the script name
echo "Script name: $0"

# $1, $2, ..., ${10}, ${11} are the positional arguments
echo "First argument (param 1): $1"
echo "Second argument (param 2): $2"
echo "Third argument (param 3): $3"

# $# is the total number of positional parameters
echo "Total number of arguments: $#"

# $* represents all positional parameters as a single string (when quoted)
echo "All arguments (single string): $*"

# $@ treats each positional parameter as a separate quoted word
echo "All arguments (separate words): $@"

# Iterate over all arguments safely
for arg in "$@"; do
  echo "Argument: $arg"
done
```

## Built-in Variables

Common built-in shell variables include `$PATH`, `$HOME`, `$IFS`, `$RANDOM`, `$SECONDS`, `$?`, `$!`, `$LINENO`, `$BASH_VERSION`, and `$PIPESTATUS`.

```bash
# $PATH — Colon-separated directories searched for executable commands
echo "PATH: $PATH"

# $IFS — Internal Field Separator (used for word splitting)
echo "IFS: $IFS"

# $RANDOM — Random integer between 0 and 32767
echo "Random Number: $RANDOM"

# $SECONDS — Seconds elapsed since the shell started
echo "SECONDS: $SECONDS"

# $? — Exit status of the last executed command (0 = success, non-zero = failure)
ls non_existent_file
echo "Exit status of last command: $?"

# $! — PID of the last background job
sleep 10 &
echo "PID of last background job: $!"

# $LINENO — Current line number in the script
echo "Line number: $LINENO"

# $BASH_VERSION — Version of the running Bash shell
echo "Bash version: $BASH_VERSION"

# $PIPESTATUS — Array of exit statuses for each command in the last pipeline
echo "PIPESTATUS: ${PIPESTATUS[@]}"
```
