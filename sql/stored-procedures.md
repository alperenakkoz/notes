---
description: Kinda like functions but more
---

# Stored Procedures

It's good for automate some tasks in SQL.&#x20;

They are precompiled and can have multiple operations because of that it boosts performance.

[https://www.tutorialsteacher.com/articles/functions-vs-stored-procedures-in-sqlserver](https://www.tutorialsteacher.com/articles/functions-vs-stored-procedures-in-sqlserver)

```sql
CREATE PROCEDURE NAME 
@Parameter INT,
@Parameter2 INT = 0
AS
SELECT * FROM TABLE1 WHERE column1 = @Parameter
GO;
--use ALTER PROCEDURE for change
```

```sql
EXEC SP_NAME @Parameter = 5;
```

[https://www.geeksforgeeks.org/sql/what-is-stored-procedures-in-sql/](https://www.geeksforgeeks.org/sql/what-is-stored-procedures-in-sql/)
