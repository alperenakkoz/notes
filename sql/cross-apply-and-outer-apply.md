# Cross Apply & Outer Apply

In SQL Server (T-SQL), `APPLY` invokes a table-valued function or correlated subquery for **each row** of the outer table.

## CROSS APPLY

Works like an `INNER JOIN`—only rows from the outer table that produce at least one row from the right-hand table expression are returned.

```sql
SELECT d.DepartmentName, e.EmployeeName
FROM Departments d
CROSS APPLY (
    SELECT TOP 2 EmployeeName
    FROM Employees
    WHERE DepartmentId = d.Id
    ORDER BY Salary DESC
) e;
```

- [SQL Server CROSS APPLY (SQL Server Tutorial)](https://www.sqlservertutorial.net/sql-server-basics/sql-server-cross-apply/)

## OUTER APPLY

Works like a `LEFT JOIN`—returns all rows from the outer table, filling columns from the right-hand table expression with `NULL` when no rows are produced.

- [SQL Server OUTER APPLY (SQL Server Tutorial)](https://www.sqlservertutorial.net/sql-server-basics/sql-server-outer-apply/)
