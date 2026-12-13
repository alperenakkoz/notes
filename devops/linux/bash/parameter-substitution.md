# Parameter Substitution

Parameter expansion provides default values, alternate values, and error handling based on whether a variable is unset or empty.

```bash
# Default value (does not assign to parameter):
# ${parameter-default}  — use default if parameter is unset
# ${parameter:-default} — use default if parameter is unset or empty
var1=1
var2=2
echo "${var1-$var2}"   # 1
var1=""
echo "${var1-$var2}"   # (empty output)
echo "${var1:-$var2}"  # 2

# Assign default value (also sets parameter to default):
# ${parameter=default}  — assign and use default if parameter is unset
# ${parameter:=default} — assign and use default if parameter is unset or empty
echo "${varz=abc}"     # abc (and sets varz=abc)
echo "${varz=xyz}"     # abc (already set above)

# Alternate value:
# ${parameter+alt_value}  — use alt_value if parameter is set, else empty
# ${parameter:+alt_value} — use alt_value if parameter is set and non-empty, else empty
a="${p+xyz}"
echo "$a"              # (empty output)
p=5
a="${p+xyz}"
echo "$a"              # xyz

# Require value (abort with error if unset / empty):
# ${parameter?err_msg}  — print err_msg to STDERR and exit if parameter is unset
# ${parameter:?err_msg} — print err_msg to STDERR and exit if parameter is unset or empty
echo "${HOSTNAME?"Error happened"}"
```
