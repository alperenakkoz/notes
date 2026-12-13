# SQL Injection

**SQL Injection (SQLi)** is a security vulnerability that allows an attacker to alter the SQL queries an application sends to its database. It occurs when untrusted user input is concatenated directly into a query without parameterization or proper sanitization.

## Example

```sql
-- Vulnerable query template
SELECT * FROM Users WHERE username = 'user_input' AND password = 'user_input';

-- If attacker enters: ' OR 1=1 --
SELECT * FROM Users WHERE username = '' OR 1=1 --' AND password = '';
-- The password check is commented out and all rows are returned
```

## Prevention

- **Use Prepared Statements / Parameterized Queries** (primary defense).
- **Use ORM Frameworks** (with parameterized APIs, avoiding raw string interpolation).
- **Validate and Sanitize Input** (allowlists, strict types, length limits).
- **Apply Least Privilege** to the database account used by the application.
