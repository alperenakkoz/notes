# Parameter Substitution

```bash
# ${parameter-default} if $parameter not set, use default VARIABLE. 
# ${parameter:-default} if parameter declared and null use default VARIABLE
var1=1
var2=2
echo ${var1-$var2} #1
var1=
echo ${var1-$var2} # empty output
echo ${var1:-$var2} #2

# ${parameter=default} if $parameter not set, use default VALUE. 
# ${parameter:=default} if parameter declared and null use default VARIABLE
echo ${varz=abc} #abc
echo ${varz=xyz} #abc. Set abc above

# ${parameter+alt_value}, ${parameter:+alt_value}
# if $parameter set, use $alt_value, else use null string. if parameter declared and null use with :
a=${p+xyz}
echo $a # empty
p=5
a=${p+xyz}
echo $a # xyz

# ${parameter?err_msg}, ${parameter:?err_msg}
# if $parameter set, use it, else print $err_msg and abort the script with an exit status of 1
echo ${HOSTNAME?"Error happened"}
```
