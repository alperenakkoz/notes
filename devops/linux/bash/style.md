# Style

All error messages should go to `STDERR`.\
Start each file with a description of its contents.\
Functions;

* Description of the function.
* Globals: List of global variables used and modified.
* Arguments: Arguments taken.
* Outputs: Output to STDOUT or STDERR.
* Returns: Returned values other than the default exit status of the last command run.

Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect codes.

Indent 2 spaces. No tabs.

If you have to write strings that are longer than 80 characters, this should be done with a here document or an embedded newline if possible.

```bash
# if not fit in oneline
command1 \
  | command2 \
  | command3 \
  | command4
```

* Stay consistent with what you find for existing code.
* Quote variables. prefer `"${var}"` over `"$var"`.
* Don’t brace-delimit single character shell specials / positional parameters, unless strictly necessary or avoiding deep confusion.

**Function Names:** Lower-case, with underscores to separate words (snake case). The keyword `function` is optional, but must be used consistently throughout a project.

Variables names for loops should be similarly named for any variable you’re looping through.

**Constants and Environment Variable Names:** All caps, separated with underscores, declared at the top of the file.

**Source Filenames:** Lowercase, with underscores to separate words if desired.

**Read-only Variables:** Use `readonly` or `declare -r` to ensure they’re read only.

Declare function-specific variables with `local`. Declaration and assignment should be on different lines.

**Function Location:** Put all functions together in the file just below constants. Don’t hide executable code between functions.

**main:** A function called `main` is required for scripts long enough to contain at least one other function.

```bash
#last line must be
main "$@"
```

Always check return values and give informative return values.

`[` is a command and will wipe out `PIPESTATUS`

Given the choice between invoking a shell builtin and invoking a separate process, choose the builtin. Choose default string substitution over sed.

<br>
