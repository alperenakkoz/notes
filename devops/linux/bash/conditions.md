# Conditions

In terms of conditions bash has:

* **test** command or square brackets **\[ ].**

**!** for not, **-a** AND, **-o** OR, **-d** directory exists, **-f** regular file exists, **-w** file exists and have write permission.

```bash
# test synonym of [ ]
test -f file.txt && echo "File exists"
[ -f file.txt ] && echo "File exists"
```

* extended testcommand **\[\[ ]]**

&&, ||, <, and > operators work within a **\[\[ ]]** test, despite giving an error within a **\[ ]** construct.

* double parentheses **(( ))** and **let** command

for _arithmetic operations_

```bash
a=5
b=3
(( result = a + b ))
echo "Addition: $result"  # Output: 8

let result=a+b
echo "Addition: $result"  # Output: 8
```

* **if/then** construct

```bash
if [ condition1 ]; then
  .....
elif [ condition2 ]; then
  .....
else
  ....
fi
```

* **case** statements

```bash
case EXPRESSION in

  PATTERN_1)
    STATEMENTS
    ;;

  PATTERN_2)
    STATEMENTS
    ;;

  PATTERN_N)
    STATEMENTS
    ;;

  *)
    STATEMENTS
    ;;
esac
```

* list constructs

```bash
# AND list
echo 1 && echo 2 && echo 3 && echo 4 && echo n 
# run until exit code other than 0 (fail)

# OR list
echo 1 || echo 2 || echo 3 || echo 4 || echo n 
# run until exit code is 0. if a command success then stops.
```

<br>
