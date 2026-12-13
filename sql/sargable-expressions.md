# SARGable Expressions

**SARGable** (**S**earch **ARG**ument-**able**) expressions allow the database engine to take advantage of an index seek instead of scanning the entire table or index.

Avoid wrapping indexed columns in functions or calculations inside `WHERE` clauses:

```sql
-- Non-SARGable (prevents index seek on ModifiedDate)
SELECT ModifiedDate
FROM Dummy_PersonTable
WHERE YEAR(ModifiedDate) = 2009;

-- SARGable (allows index seek and handles DATETIME timestamps accurately)
SELECT ModifiedDate
FROM Dummy_PersonTable
WHERE ModifiedDate >= '2009-01-01'
  AND ModifiedDate <  '2010-01-01';
```

## Source

- [How to use SARGable expressions in T-SQL queries (SQLShack)](https://www.sqlshack.com/how-to-use-sargable-expressions-in-t-sql-queries-performance-advantages-and-examples/)
