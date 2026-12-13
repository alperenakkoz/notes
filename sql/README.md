---
description: Structured Query Language
---

# SQL

**SQL** (Structured Query Language) is the standard language for defining, querying, and managing data in relational database management systems (RDBMS).

- **Standard with dialects:** While ANSI/ISO SQL defines a core standard, each database engine (SQL Server / T-SQL, PostgreSQL, MySQL, Oracle) has its own extensions and syntax differences.
- **Case sensitivity:** SQL keywords (`SELECT`, `FROM`, `WHERE`) are case-insensitive. Table/column names and string comparisons may be case-sensitive depending on the database engine and collation.

## Topics in These Notes

- [Basics](basics.md) — `SELECT`, `WHERE`, `JOIN`, `GROUP BY`, `HAVING`, `INSERT`, `UPDATE`, `DELETE`, `CASE`
- [Data Types](data-types.md) — Common numeric, string, date/time, and boolean types
- [Database & Table Commands](db-and-table-commands.md) — `CREATE`, `ALTER`, `DROP`
- [SQL Constraints](sql-constraints.md) — `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT`
- [Functions](functions.md) — SQL Server string, numeric, date, and null-handling functions
- [Views](views/README.md) & [Materialized Views](views/materialized-views.md)
- [Stored Procedures](stored-procedures.md)
- [Cross Apply & Outer Apply](cross-apply-and-outer-apply.md)
- [Clustered and Non-Clustered Index](clustered-and-non-clustered-index.md)
- [Query Performance](query-performance.md) & [SARGable Expressions](sargable-expressions.md)
- [SQL Injection](sql-injection.md)

## Sources

- [SQL Tutorial (W3Schools)](https://www.w3schools.com/sql/)
- [SQL Server Documentation (Microsoft Learn)](https://learn.microsoft.com/en-us/sql/sql-server/)
- [PostgreSQL Documentation](https://www.postgresql.org/docs/current/sql.html)
