# PL/SQL

**PL/SQL** (Procedural Language/SQL) is Oracle's procedural extension to SQL, adding variables, control flow, loops, functions, procedures, and exception handling.

## Case Sensitivity

In Oracle, string comparisons are **case-sensitive** by default (unlike SQL Server or MySQL's default case-insensitive collations):

```plsql
SELECT * FROM city WHERE countrycode = 'JPN';
SELECT * FROM city WHERE countrycode = 'jpn';
-- Returns different results
```

## Modulo Operator

Oracle SQL and PL/SQL use the `MOD(dividend, divisor)` function rather than the `%` operator:

```plsql
SELECT * FROM table_name WHERE MOD(id, 2) = 0;
```

## Limiting Rows

```plsql
-- Oracle 12c and later (recommended)
SELECT column_name
FROM table_name
ORDER BY column_name
FETCH FIRST 1 ROWS ONLY;

-- Pre-12c (without ORDER BY)
SELECT column_name
FROM table_name
WHERE ROWNUM <= 1;

-- Pre-12c (with ORDER BY — must sort in a subquery first)
SELECT *
FROM (
    SELECT column_name
    FROM table_name
    ORDER BY column_name
)
WHERE ROWNUM <= 1;
```

## String Concatenation

Use `||` (supports chaining multiple strings) or `CONCAT(a, b)` (takes exactly two arguments):

```plsql
DECLARE
    first_name VARCHAR2(50) := 'John';
    last_name  VARCHAR2(50) := 'Doe';
    full_name  VARCHAR2(100);
BEGIN
    -- Using ||
    full_name := first_name || ' ' || last_name;
    DBMS_OUTPUT.PUT_LINE('Full Name: ' || full_name);

    -- Using CONCAT
    full_name := CONCAT(CONCAT(first_name, ' '), last_name);
    DBMS_OUTPUT.PUT_LINE('Full Name: ' || full_name);
END;
/
```

## PARTITION BY vs. GROUP BY

| Aspect | `PARTITION BY` | `GROUP BY` |
| --- | --- | --- |
| **Functionality** | Splits rows into partitions for window/analytic functions | Groups rows by common values for aggregate functions |
| **Scope** | Applies within an `OVER (...)` window clause | Applies to the entire query result |
| **Result Set** | Retains all individual rows | Collapses rows into one summary row per group |
| **Example** | `SUM(sales) OVER (PARTITION BY region)` | `SELECT region, SUM(sales) FROM sales_table GROUP BY region` |

## Source

- [Oracle PL/SQL Language Reference](https://docs.oracle.com/en/database/oracle/oracle-database/19/lnpls/)
