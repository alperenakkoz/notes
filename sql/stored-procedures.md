---
description: Kinda like functions but more
---

# Stored Procedures

A **Stored Procedure** is a reusable, saved batch of SQL statements stored in the database. It helps automate multi-step tasks, reduces network round-trips, and benefits from cached execution plans.

## Creating and Executing (SQL Server)

```sql
CREATE PROCEDURE dbo.GetItemsByColumn
    @Parameter INT,
    @Parameter2 INT = 0
AS
BEGIN
    SELECT *
    FROM Table1
    WHERE column1 = @Parameter;
END
GO
-- Use ALTER PROCEDURE to modify an existing procedure
```

```sql
EXEC dbo.GetItemsByColumn @Parameter = 5;
```

## Sources

- [Functions vs Stored Procedures in SQL Server (TutorialsTeacher)](https://www.tutorialsteacher.com/articles/functions-vs-stored-procedures-in-sqlserver)
- [What is a Stored Procedure in SQL? (GeeksforGeeks)](https://www.geeksforgeeks.org/sql/what-is-stored-procedures-in-sql/)
