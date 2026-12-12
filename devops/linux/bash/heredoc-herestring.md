# heredoc, herestring

Read until encounter **delimeter** with no blanks. [Here Document and Here String | Baeldung on Linux](https://www.baeldung.com/linux/heredoc-herestring)

```bash
cat <<EOF > test.txt
pretty long
pretty long
pretty long
pretty long
pretty long
EOF
```

#### **here string** <a href="#id-40be" id="id-40be"></a>

```bash
WELCOME_MESSAGE="Welcome to dashboard"
cat <<< $WELCOME_MESSAGE
```

