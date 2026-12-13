# Here Document & Here String

A **here document (heredoc)** passes a multi-line block of input to a command until a specified **delimiter** (such as `EOF`) appears alone on its own line.

[Here Document and Here String — Baeldung on Linux](https://www.baeldung.com/linux/heredoc-herestring)

```bash
cat <<EOF > test.txt
pretty long
pretty long
pretty long
pretty long
pretty long
EOF
```

## Here String

A **here string** (`<<<`) passes a single string or variable directly to a command's standard input.

```bash
WELCOME_MESSAGE="Welcome to dashboard"
cat <<< "$WELCOME_MESSAGE"
```
