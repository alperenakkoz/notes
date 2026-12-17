# Here Document & Here String

Here documents (`<<`) and here strings (`<<<`) pass inline text directly to a command's standard input (`STDIN`) without creating a temporary file.

## Quick Comparison

| Syntax | Input Type | Variable & Command Expansion | Notes |
| --- | --- | --- | --- |
| `<<EOF` | Multi-line block | Yes (`$var`, `$(cmd)`) | Closing `EOF` must be at column 0 |
| `<<'EOF'` | Multi-line block | No (literal text) | Quoting the delimiter disables all expansion |
| `<<-EOF` | Multi-line block | Yes (or `<<-'EOF'` for literal) | Strips leading **tab** characters for indented scripts |
| `<<< "str"` | Single string | Follows normal quoting rules | Bash/Zsh extension (not POSIX `sh`) |

## Here Document (Heredoc)

A **here document** passes a multi-line block of input to a command until a specified delimiter (commonly `EOF`) appears alone on its own line.

```bash
# Unquoted delimiter: expands $USER and $(date)
cat <<EOF > greeting.txt
Hello, $USER!
Generated on: $(date)
EOF

# Quoted delimiter: preserves literal text (no expansion)
cat <<'EOF' > script.sh
echo "Current user is $USER"
EOF

# Indented heredoc (<<- strips leading tabs, not spaces)
if true; then
	cat <<-EOF
		Indented block
	EOF
fi
```

## Here String

A **here string** (`<<<`) passes a single string or variable directly to a command's standard input.

```bash
WELCOME_MESSAGE="Welcome to dashboard"
cat <<< "$WELCOME_MESSAGE"

# Useful for feeding a variable into read, grep, or awk without spawning echo
read -r first second <<< "hello world"
```

- [Here Document and Here String — Baeldung on Linux](https://www.baeldung.com/linux/heredoc-herestring)
