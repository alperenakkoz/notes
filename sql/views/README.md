---
description: https://www.w3schools.com/sql/sql_view.asp
---

# Views

A **View** is a virtual table defined by a saved `SELECT` query. You query a view with `SELECT` just like a regular table.

## Why Use Views?

- **Simplify complex queries** by encapsulating joins and filters.
- **Enhance security** by exposing only selected columns and rows while hiding underlying tables.
- **Reuse queries** consistently across applications.

## Syntax

```sql
CREATE VIEW view_name AS
SELECT column1, column2
FROM table_name
WHERE condition;

-- Replace an existing view (PostgreSQL, MySQL, Oracle)
-- In SQL Server, use: CREATE OR ALTER VIEW view_name AS ...
CREATE OR REPLACE VIEW view_name AS
SELECT column1, column2
FROM table_name
WHERE condition;

DROP VIEW view_name;
```

See also: [Materialized Views](materialized-views.md)

## Source

- [SQL CREATE VIEW, REPLACE VIEW, and DROP VIEW (W3Schools)](https://www.w3schools.com/sql/sql_view.asp)
