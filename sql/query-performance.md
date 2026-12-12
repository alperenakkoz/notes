# Query Performance

[https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan?view=sql-server-ver17](https://learn.microsoft.com/en-us/sql/relational-databases/performance/display-the-estimated-execution-plan?view=sql-server-ver17)

* Subqueries can be written as JOINs, and vice versa.
* Depending on the case, `EXISTS` and `NOT EXISTS` can perform better.
* Use indexes appropriately: while indexing is good for `JOIN`, `WHERE`, and `ORDER BY` clauses, every index can slow down `INSERT`, `UPDATE`, and `DELETE` operations.
* Instead of `SELECT *`, specify only the required columns.
* Use `WHERE` conditions as early as possible, and it's better if the filtered column is indexed.
* Joins should ideally be performed on indexed columns. Use `INNER JOIN` when possible.
* Denormalization (merging tables into one instead of using joins) can be used depending on the situation.
* `LIMIT` and `OFFSET` can be useful depending on the context.
* In MSSQL, use `SET STATISTICS PROFILE ON` (or the estimated execution plan); in MySQL and PostgreSQL, use `EXPLAIN` to analyze query plans.
* Avoid using functions on indexed columns, as this can degrade performance. For example, avoid queries like `WHERE YEAR(date_col) = 2024`.
* Partitioning can be applied to split large tables into smaller ones.
* Choose data types carefully. For example, if `TINYINT` is sufficient, there's no need to use `INT`.
* Use Materialized Views to avoid repeating complex queries; these are refreshed at regular intervals. Temporary tables (`TEMP TABLE`) can also be used.
* Query caching should be applied at the application level or database level if supported.
* Avoid using `DISTINCT` and `GROUP BY` unless necessary.

<br>
