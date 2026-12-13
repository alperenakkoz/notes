---
description: Used w3Schools
---

# Basics

## SELECT & SELECT INTO

- **`SELECT`** retrieves data from one or more tables.
- **`SELECT INTO`** copies data from an existing table into a **new table** ([SQL SELECT INTO](https://www.w3schools.com/sql/sql_select_into.asp)).
- To limit returned rows, use `TOP` (SQL Server), `LIMIT` (MySQL/PostgreSQL), or `FETCH FIRST` (ANSI SQL) ([SQL TOP / LIMIT](https://www.w3schools.com/sql/sql_top.asp)).

```sql
SELECT column1, column2 FROM table_name;

SELECT * FROM table_name;

SELECT DISTINCT column1, column2 FROM table_name;

SELECT COUNT(DISTINCT column1) FROM table_name;

-- Copy table structure only (no rows)
SELECT * INTO newtable
FROM oldtable
WHERE 1 = 0;
```

## WHERE

Filters rows based on conditions. Combine conditions with `AND`, `OR`, and `NOT`.

```sql
SELECT column1, column2 FROM table_name WHERE condition;

-- Common operators: =, >, <, >=, <=, <>, !=, BETWEEN, LIKE, IN

SELECT * FROM table_name WHERE Note <> 18;

SELECT * FROM table_name WHERE Note BETWEEN 40 AND 60;

SELECT * FROM table_name WHERE column1 IN ('Paris', 'London');
```

- [SQL LIKE Operator (W3Schools)](https://www.w3schools.com/sql/sql_like.asp)
- [SQL Wildcards (W3Schools)](https://www.w3schools.com/sql/sql_wildcards.asp)

## ORDER BY

Sorts the result set. Ascending (`ASC`) is the default.

```sql
SELECT column1, column2
FROM table_name
ORDER BY column1 ASC, column2 DESC;
```

## INSERT INTO

Adds new rows to a table.

```sql
INSERT INTO table_name (column1, column2) VALUES (value1, value2);

INSERT INTO table_name VALUES (value1, value2);

INSERT INTO table_name VALUES
    (value1, value2),
    (value3, value4),
    (value5, value6);
```

## NULL Handling

`NULL` represents a missing or unknown value and must be tested with `IS NULL` / `IS NOT NULL` rather than `=`.

```sql
SELECT column_names FROM table_name WHERE column_name IS NULL;

SELECT column_names FROM table_name WHERE column_name IS NOT NULL;

SELECT ISNULL(column1, 0) FROM table_name;    -- SQL Server
SELECT COALESCE(column1, 0) FROM table_name;  -- ANSI SQL standard
```

- [SQL NULL Values (W3Schools)](https://www.w3schools.com/sql/sql_null_values.asp)
- [SQL NULL Functions (W3Schools)](https://www.w3schools.com/sql/sql_isnull.asp)

## UPDATE & DELETE

- **`UPDATE`** modifies existing rows.
- **`DELETE`** removes existing rows.

> **Info:** Omitting the `WHERE` clause in `UPDATE` or `DELETE` affects **every row** in the table.

```sql
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;

DELETE FROM table_name WHERE condition;
```

## Aliases

Give a table or column a temporary name (`AS` is optional).

```sql
SELECT column1 ID, column2 AS Customer
FROM Customers;
```

## JOIN

Combines **columns** from two or more tables based on a related column:

- **`INNER JOIN`** *(default)*: A ∩ B — only matching rows from both tables.
- **`LEFT JOIN`**: all rows from the left table plus matching rows from the right table.
- **`RIGHT JOIN`**: all rows from the right table plus matching rows from the left table.
- **`FULL OUTER JOIN`**: A ∪ B — all rows from both tables.

```sql
SELECT column_names
FROM table1
INNER JOIN table2
    ON table1.column_name = table2.column_name;

-- Self join
SELECT column_names
FROM table1 T1
INNER JOIN table1 T2
    ON T1.column_name = T2.column_name;
```

## UNION & UNION ALL

Combines **rows** from multiple `SELECT` statements with matching column counts and compatible data types.

```sql
-- Removes duplicate rows
SELECT column_names FROM table1
UNION
SELECT column_names FROM table2;

-- Keeps duplicate rows
SELECT column_names FROM table1
UNION ALL
SELECT column_names FROM table2;
```

## GROUP BY & HAVING

- **`GROUP BY`** groups rows sharing values in specified columns, usually alongside [aggregate functions](https://www.w3schools.com/sql/sql_aggregate_functions.asp) (`COUNT()`, `MAX()`, `MIN()`, `SUM()`, `AVG()`).
- **`HAVING`** filters grouped results, since aggregate functions cannot be used in `WHERE`.

```sql
SELECT column_names
FROM table_name
WHERE condition
GROUP BY column_names
HAVING aggregate_condition
ORDER BY column_names;
```

## CASE

Evaluates conditions sequentially and returns the first matching result.

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    WHEN conditionN THEN resultN
    ELSE default_result
END
```

## Additional Topics

- **`EXISTS`** — Checks whether a subquery returns any rows ([SQL EXISTS](https://www.w3schools.com/sql/sql_exists.asp)).
- **`ANY` and `ALL`** — Compare a value against a set of subquery values ([SQL ANY and ALL](https://www.w3schools.com/sql/sql_any_all.asp)).
- **Dates** — [Working with Dates in SQL (W3Schools)](https://www.w3schools.com/sql/sql_dates.asp)
