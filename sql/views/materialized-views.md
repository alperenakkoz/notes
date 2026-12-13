# Materialized Views

A **Materialized View** stores the result set of a query **physically** on disk for faster retrieval. Unlike a standard view, its stored data must be refreshed—either manually or automatically—to stay in sync with the base tables.

## Why Use Materialized Views?

- **Performance improvement** for expensive aggregations and joins.
- **Reduced load** on underlying base tables.
- **Snapshot or periodic reporting** (e.g., daily, weekly, or monthly reports).
- **Optimizing distributed databases** by caching remote data locally.

> **Info:** In **SQL Server**, materialized views are implemented as **Indexed Views**, which are automatically updated whenever the underlying base table data changes (manual refresh is not supported).

## Sources

- [Differences between Views and Materialized Views in SQL (GeeksforGeeks)](https://www.geeksforgeeks.org/dbms/differences-between-views-and-materialized-views-in-sql/)
- [SQL Server Indexed Views (SQL Server Tutorial)](https://www.sqlservertutorial.net/sql-server-views/sql-server-indexed-view/)
