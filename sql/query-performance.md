# Query Performance

- **Subqueries vs. JOINs:** Subqueries can often be rewritten as `JOIN`s (and vice versa) to produce better execution plans.
- **`EXISTS` / `NOT EXISTS`:** Often perform better than `IN` / `NOT IN` when checking for existence, especially with large subqueries or nullable columns.
- **Index wisely:** Indexes speed up `JOIN`, `WHERE`, and `ORDER BY`, but each additional index adds overhead to `INSERT`, `UPDATE`, and `DELETE`.
- **Avoid `SELECT *`:** Select only the columns you actually need.
- **Filter early:** Apply selective `WHERE` predicates on indexed columns as early as possible.
- **Join on indexed columns:** Prefer `INNER JOIN` when outer rows are not needed, and index join keys.
- **Keep predicates SARGable:** Avoid wrapping indexed columns in functions (e.g., avoid `WHERE YEAR(date_col) = 2024`). See [SARGable Expressions](sargable-expressions.md).
- **Paginate large results:** Use `LIMIT` / `OFFSET` (MySQL/PostgreSQL) or `TOP` / `OFFSET ... FETCH` (SQL Server) when appropriate.
- **Inspect execution plans:** In SQL Server, use `SET STATISTICS PROFILE ON` or the Estimated/Actual Execution Plan; in MySQL and PostgreSQL, use `EXPLAIN`.
- **Choose compact data types:** Use the smallest type that fits the data (e.g., `TINYINT` instead of `INT`).
- **Denormalization & partitioning:** Strategic denormalization can eliminate expensive joins, and table partitioning helps manage very large tables.
- **Materialized views & temp tables:** Use [Materialized Views](views/materialized-views.md) or temporary tables to avoid recomputing expensive queries repeatedly.
- **Caching:** Cache frequent read-heavy query results at the application or database layer where supported.
- **Avoid unnecessary `DISTINCT` and `GROUP BY`:** Both trigger sorting or hashing overhead.

## Source

- [Display an Estimated Execution Plan (Microsoft Learn)](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan?view=sql-server-ver17)
