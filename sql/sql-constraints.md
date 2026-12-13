# SQL Constraints

Constraints enforce rules on table columns to preserve data integrity:

- [**`NOT NULL`**](https://www.w3schools.com/sql/sql_notnull.asp) — Prevents a column from storing `NULL` values.
- [**`UNIQUE`**](https://www.w3schools.com/sql/sql_unique.asp) — Ensures all values in a column (or group of columns) are distinct.
- [**`PRIMARY KEY`**](https://www.w3schools.com/sql/sql_primarykey.asp) — Combines `NOT NULL` and `UNIQUE` to uniquely identify each row in a table.
  - [SQL AUTO INCREMENT (W3Schools)](https://www.w3schools.com/sql/sql_autoincrement.asp)
- [**`FOREIGN KEY`**](https://www.w3schools.com/sql/sql_foreignkey.asp) — Enforces referential integrity by preventing actions that would break links between tables.
  - [DELETE CASCADE and UPDATE CASCADE in SQL Server (SQLShack)](https://www.sqlshack.com/delete-cascade-and-update-cascade-in-sql-server-foreign-key/)
- [**`CHECK`**](https://www.w3schools.com/sql/sql_check.asp) — Ensures column values satisfy a specific boolean condition.
- [**`DEFAULT`**](https://www.w3schools.com/sql/sql_default.asp) — Provides a default value for a column when none is specified on insert.

> **Info:** [`CREATE INDEX`](https://www.w3schools.com/sql/sql_create_index.asp) is not technically a constraint, though it is often grouped alongside them—it creates an index to speed up data retrieval.
