# Conditions

Bash provides several constructs for evaluating conditions and branching.

## `test` and `[ ]`

Common operators: `!` (NOT), `-a` (AND), `-o` (OR), `-d` (directory exists), `-f` (regular file exists), `-w` (file exists and is writable).

```bash
# test is a synonym for [ ]
test -f file.txt && echo "File exists"
[ -f file.txt ] && echo "File exists"
```

## Extended Test (`[[ ]]`)

`[[ ]]` is a Bash keyword that supports `&&`, `||`, `<`, `>`, and pattern/regex matching without word-splitting issues that occur in `[ ]`.

## Arithmetic Evaluation (`(( ))` and `let`)

Used for integer arithmetic operations and numeric comparisons.

```bash
a=5
b=3
(( result = a + b ))
echo "Addition: $result"  # Output: 8

let result=a+b
echo "Addition: $result"  # Output: 8
```

## `if` / `then`

```bash
if [ condition1 ]; then
  # commands
elif [ condition2 ]; then
  # commands
else
  # commands
fi
```

## `case` Statements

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

## List Constructs (`&&` and `||`)

```bash
# AND list: runs commands sequentially until one fails (non-zero exit code)
echo 1 && echo 2 && echo 3

# OR list: runs commands sequentially until one succeeds (exit code 0)
echo 1 || echo 2 || echo 3
```
