# Data Types

SQL data types define what kind of value a column can store. Exact names, sizes, and ranges vary slightly between database engines (SQL Server, PostgreSQL, MySQL, Oracle).

## Common Categories

| Category | Common Types | Notes |
| --- | --- | --- |
| **Exact Numeric** | `TINYINT`, `SMALLINT`, `INT`, `BIGINT`, `DECIMAL(p,s)` / `NUMERIC(p,s)` | Use `DECIMAL`/`NUMERIC` for currency and exact precision. |
| **Approximate Numeric** | `FLOAT`, `REAL`, `DOUBLE PRECISION` | Floating-point values; subject to rounding error. |
| **Character / String** | `CHAR(n)`, `VARCHAR(n)`, `NVARCHAR(n)`, `TEXT` | `CHAR` is fixed-length; `VARCHAR` is variable-length; `NVARCHAR` stores Unicode in SQL Server. |
| **Date & Time** | `DATE`, `TIME`, `DATETIME`, `DATETIME2`, `TIMESTAMP` | Prefer `DATETIME2` over `DATETIME` in SQL Server for higher precision and range. |
| **Boolean** | `BOOLEAN` / `BOOL`, `BIT` | PostgreSQL/MySQL support `BOOLEAN`; SQL Server uses `BIT` (`0`, `1`, or `NULL`). |
| **Binary** | `BINARY(n)`, `VARBINARY(n)`, `BLOB`, `BYTEA` | Raw byte streams (files, hashes, images). |

> **Info:** Choose the smallest data type that safely fits your data (e.g., `SMALLINT` instead of `BIGINT`) to save storage and improve index/query performance.

## Sources

- [SQL Data Types (W3Schools)](https://www.w3schools.com/sql/sql_datatypes.asp)
- [Data Types in Transact-SQL (Microsoft Learn)](https://learn.microsoft.com/en-us/sql/t-sql/data-types/data-types-transact-sql)
