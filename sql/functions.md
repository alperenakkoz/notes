---
description: mssql
---

# Functions

Common built-in SQL Server (T-SQL) functions.

## String Functions

```sql
-- CONCAT(string1, string2, ..., string_n)
SELECT CONCAT('W3Schools', '.com');
SELECT 'W3Schools' + '.com';
SELECT CONCAT_WS('.', 'www', 'W3Schools', 'com'); -- With separator

SELECT LEN('W3Schools.com');        -- Character count (excludes trailing spaces)
SELECT DATALENGTH('W3Schools.com'); -- Byte size (includes trailing spaces)

SELECT LOWER('SQL Tutorial is FUN!');
SELECT UPPER('SQL Tutorial is FUN!');

SELECT REPLACE('SQL Tutorial', 'T', 'M'); -- Case-insensitive under default collation

-- STUFF(string, start, length, new_string)
SELECT STUFF('SQL Tutorial', 1, 3, 'HTML'); -- 'HTML Tutorial'

-- SUBSTRING(string, start, length)
SELECT SUBSTRING('SQL Tutorial', 1, 3) AS ExtractString;

-- TRANSLATE(string, characters, translations)
SELECT TRANSLATE('3*[2+1]/{8-4}', '[]{}', '()()'); -- '3*(2+1)/(8-4)'

-- TRIM([characters FROM] string)
SELECT TRIM('     SQL Tutorial!     ') AS TrimmedString;
SELECT TRIM('#! ' FROM '    #SQL Tutorial!    ') AS TrimmedString;
```

## Formatting & Type Conversion

```sql
-- FORMAT(value, format, culture) — useful for locale-aware date/number formatting
DECLARE @d DATETIME = '2018-12-01';
SELECT FORMAT(@d, 'd', 'en-US') AS 'US English Result',
       FORMAT(@d, 'd', 'no')    AS 'Norwegian Result',
       FORMAT(@d, 'd', 'zu')    AS 'Zulu Result';

-- CAST(expression AS datatype(length))
SELECT CAST(25.65 AS INT);

-- CONVERT(data_type(length), expression, style)
SELECT CONVERT(INT, 25.65);

-- CAST and CONVERT perform type conversion and are faster than FORMAT
```

## Numeric & Aggregate Functions

```sql
SELECT ABS(-243.5) AS AbsNum;
SELECT AVG(Price) AS AveragePrice FROM Products;           -- Ignores NULL
SELECT COUNT(ProductID) AS NumberOfProducts FROM Products; -- Ignores NULL
SELECT SUM(Quantity) AS TotalItemsOrdered FROM OrderDetails; -- Ignores NULL
SELECT MAX(Price) AS LargestPrice FROM Products;
SELECT MIN(Price) AS SmallestPrice FROM Products;
SELECT RAND(); -- Pseudo-random float between 0 and 1

SELECT CEILING(25.75) AS CeilValue;   -- 26
SELECT FLOOR(25.75) AS FloorValue;    -- 25
-- ROUND(number, decimals, operation)
SELECT ROUND(25.75, 1) AS RoundValue;   -- 25.80
SELECT ROUND(235.415, -1) AS RoundValue; -- 240.000
```

## Date & Time Functions

```sql
SELECT CURRENT_TIMESTAMP; -- ANSI SQL standard (same as GETDATE() in SQL Server)
SELECT GETDATE();         -- YYYY-MM-DD hh:mm:ss.mmm (DATETIME)
SELECT SYSDATETIME();     -- Higher precision (DATETIME2, up to 100 nanoseconds)

-- DATEADD(interval, number, date)
SELECT DATEADD(year, 1, '2017-08-25') AS DateAdd;

-- DATEDIFF(interval, startdate, enddate)
SELECT DATEDIFF(year, '2017-08-25', '2011-08-25') AS DateDiff;

SELECT DATEPART(year, '2017-08-25') AS DatePartInt;
SELECT DATENAME(year, '2017-08-25') AS DatePartString;
```

## Null-Handling & Conditional Functions

```sql
SELECT COALESCE(NULL, NULL, NULL, 'W3Schools.com', NULL, 'Example.com');

-- ISNULL(expression, replacement_value)
SELECT ISNULL(NULL, 'W3Schools.com');

-- IIF(condition, value_if_true, value_if_false)
SELECT IIF(500 < 1000, 'YES', 'NO');
```

## Source

- [SQL Server Functions Reference (W3Schools)](https://www.w3schools.com/sql/sql_ref_sqlserver.asp)
