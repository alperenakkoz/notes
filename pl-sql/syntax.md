# Syntax

A PL/SQL program is organized into **blocks** with up to three sections:

- **`DECLARE`** *(optional)* — Declares variables, constants, cursors, and user-defined exceptions.
- **`BEGIN ... END;`** *(mandatory)* — Contains executable SQL and procedural statements.
- **`EXCEPTION`** *(optional)* — Handles runtime errors (`WHEN ... THEN`).
- **`/`** — Executes the block in tools such as SQL*Plus, SQLcl, and SQL Developer.

## Block Structure

```plsql
DECLARE
    -- Variable declarations (assignment uses :=)
    v_message VARCHAR2(50) := 'Hello, PL/SQL!';
BEGIN
    /* Executable statements */
    DBMS_OUTPUT.PUT_LINE(v_message);
EXCEPTION
    WHEN OTHERS THEN
        DBMS_OUTPUT.PUT_LINE('Error: ' || SQLERRM);
END;
/
```

## Comments

- `--` starts a single-line comment.
- `/* ... */` encloses a multi-line comment.

## Source

- [PL/SQL Block Structure (Oracle Docs)](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/plsql-language-fundamentals.html)
