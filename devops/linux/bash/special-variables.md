# Special Variables

```bash
# Local variable. visible only within a code block or function
func() {
  local var=$1
  echo $var
}
func Hello # Hello
```

**Environment variables:** Variables that affect the behavior of the shell and user interface.

Environment variables can be set:

system-wide:

* _/etc/environment_

for current session:

* _export MYVAR=value_

for all sessions of a user

* \~/.bashrc
* \~/.bash\_profile

during script execution:

```bash
. ~/my_vars
source ~/my_vars #use one. they are the same
env #print all env variables
```

**Positional parameters:** Arguments passed to the script from the command line.

```bash
# $0 is the script name
echo "Script name: $0"

# $1, $2, $3, ... ${11} ... are the arguments passed to the script. 
echo "First argument (param 1): $1"
echo "Second argument (param 2): $2"
echo "Third argument (param 3): $3"

# $# is the number of positional parameters passed
echo "Total number of arguments: $#"

# $* represents all positional parameters as a single string
echo "All arguments (as a single string): $*"

# $@ behaves similarly to $*, but it treats each argument as a separate word
echo "All arguments (each as a separate string): $@"

# You can also loop through all arguments
echo "Looping through all arguments:"
for arg in "$@"; do
  echo "Argument: $arg"
done

```

**Builtin variables**: $PATH, $HOME, $IFS…

```bash
# $PATH - List of directories where shell looks for executable files
echo "PATH: $PATH"

# $IFS - Internal Field Separator (used by shell to split input into fields)
echo "IFS: $IFS"

# $RANDOM - Generates a random number between 0 and 32767
echo "Random Number: $RANDOM"

# $SECONDS - Number of seconds since the shell was started
echo "SECONDS: $SECONDS"

# $? - Exit status of the last executed command (0 means success, non-zero means failure)
ls non_existent_file
echo "Exit status of last command: $?"

# $! - Process ID of the last background job
sleep 10 &
echo "Process ID of last background job: $!"

# $LINENO - The line number of the script where it is referenced
echo "Line number: $LINENO"

# $BASH_VERSION - The version of the bash shell
echo "Bash version: $BASH_VERSION"

# $PIPESTATUS - An array containing the exit status of each command in the pipeline
echo "PIPESTATUS: ${PIPESTATUS[@]}"
```
