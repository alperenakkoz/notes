# Sargable expressions

It is used for expressions that can benefit from indexing. Functions should be avoided. For example:

```sql
--non sargable
SELECT ModifiedDate FROM Dummy_PersonTable where YEAR(ModifiedDate)=2009

--sargable
SELECT ModifiedDate FROM Dummy_PersonTable where ModifiedDate BETWEEN '20090101' AND '20091231'

```

[https://www.sqlshack.com/how-to-use-sargable-expressions-in-t-sql-queries-performance-advantages-and-examples/](https://www.sqlshack.com/how-to-use-sargable-expressions-in-t-sql-queries-performance-advantages-and-examples/)

