# PL SQL

Strings are case sensitive unlike regular SQL.

```plsql
SELECT * FROM CITY WHERE  COUNTRYCODE= 'JPN';
SELECT * FROM CITY WHERE  COUNTRYCODE= 'jpn';
--different results
```

***

Using mod. PL SQL doesn't support %

```plsql
SELECT * FROM tableName where MOD(ID,2) = 0;
```

***

First rows

```plsql
-- Newer Oracle version (12c and later) - using FETCH FIRST
SELECT column_name
FROM table_name
ORDER BY column_name
FETCH FIRST 1 ROWS ONLY;

-- Older Oracle version (pre-12c) - without ORDER BY
SELECT column_name
FROM table_name
WHERE ROWNUM <= 1;

-- Older Oracle version (pre-12c) - with ORDER BY
SELECT *
FROM (
    SELECT column_name
    FROM table_name
    ORDER BY column_name
)
WHERE ROWNUM <= 1;
```

***

Concat

```plsql
DECLARE
    first_name VARCHAR2(50) := 'John';
    last_name  VARCHAR2(50) := 'Doe';
    full_name  VARCHAR2(100);
BEGIN
    -- Concatenating strings using ||
    full_name := first_name || ' ' || last_name;
    
    DBMS_OUTPUT.PUT_LINE('Full Name: ' || full_name);
    
    -- Concatenating strings using CONCAT function
    full_name := CONCAT(first_name, ' ');
    full_name := CONCAT(full_name, last_name);
    
    DBMS_OUTPUT.PUT_LINE('Full Name: ' || full_name);
END;
/
```

***

### Key Differences Between PARTITION BY and GROUP BY in PL/SQL

| Aspect            | PARTITION BY                                                                  | GROUP BY                                                   |
| ----------------- | ----------------------------------------------------------------------------- | ---------------------------------------------------------- |
| **Functionality** | Splits the result set into partitions for window functions                    | Groups rows based on common values for aggregate functions |
| **Scope**         | Operates within the context of window functions                               | Applies to the entire result set                           |
| **Usage**         | Typically used with analytical/window functions                               | Used with aggregate functions                              |
| **Result Set**    | Partitions the result set, retaining all rows                                 | Reduces the result set to summary rows                     |
| **Aggregation**   | Computes separate calculations for each partition                             | Computes aggregate functions for each group                |
| **Retained Rows** | Retains all rows in the result set                                            | Reduces rows to summary rows                               |
| **Example**       | <p><code>SUM(sales) OVER</code> </p><p><code>(PARTITION BY region)</code></p> | `SELECT region, SUM(sales) FROM table GROUP BY region`     |
