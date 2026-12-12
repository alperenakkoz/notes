---
description: mssql
---

# Functions

[https://www.w3schools.com/sql/sql_ref_sqlserver.asp](https://www.w3schools.com/sql/sql_ref_sqlserver.asp)

For strings;

```sql
SELECT CONCAT('W3Schools', '.com');
//CONCAT(string1, string2, ...., string_n)
SELECT 'W3Schools' + '.com';
SELECT CONCAT_WS('.', 'www', 'W3Schools', 'com'); --wtih seperator

SELECT LEN('W3Schools.com'); //string size without trailing whitespace
SELECT DATALENGTH('W3Schools.com');
```

<pre class="language-sql"><code class="lang-sql">DECLARE @d DATETIME = '12/01/2018';
SELECT FORMAT (@d, 'd', 'en-US') AS 'US English Result',
               FORMAT (@d, 'd', 'no') AS 'Norwegian Result',
               FORMAT (@d, 'd', 'zu') AS 'Zulu Result';
--format good for formatting date or numeric types
--FORMAT(value, format, culture)

SELECT CAST(25.65 AS int);
<strong>--CAST(expression AS datatype(length))
</strong>SELECT CONVERT(int, 25.65);
--CONVERT(data_type(length), expression, style)
--Both cast and convert more advanced than FORMAT
</code></pre>

```sql
SELECT LOWER('SQL Tutorial is FUN!');
SELECT UPPER('SQL Tutorial is FUN!');

SELECT REPLACE('SQL Tutorial', 'T', 'M'); --The search is case-insensitive.
SELECT STUFF('SQL Tutorial', 1, 3, 'HTML'); --HTML Tutorial
--STUFF(string, start, length, new_string)

SELECT SUBSTRING('SQL Tutorial', 1, 3) AS ExtractString;
--SUBSTRING(string, start, length)

SELECT TRANSLATE('3*[2+1]/{8-4}', '[]{}', '()()'); // Results in 3*(2+1)/(8-4)
--TRANSLATE(string, characters, translations)

SELECT TRIM('     SQL Tutorial!     ') AS TrimmedString;
SELECT TRIM('#! ' FROM '    #SQL Tutorial!    ') AS TrimmedString;
--The TRIM() function removes the space character OR other 
--specified characters from the start or end of a string.
--TRIM([characters FROM ]string)
```

For numeric;

```sql
SELECT Abs(-243.5) AS AbsNum;
SELECT AVG(Price) AS AveragePrice FROM Products; --null ignored
SELECT COUNT(ProductID) AS NumberOfProducts FROM Products;--null ignored
SELECT SUM(Quantity) AS TotalItemsOrdered FROM OrderDetails;--null ignored
SELECT MAX(Price) AS LargestPrice FROM Products;
SELECT MIN(Price) AS Price FROM Products;
SELECT RAND();--random between 0 and 1

SELECT CEILING(25.75) AS CeilValue; --26
SELECT FLOOR(25.75) AS FloorValue; --25
SELECT ROUND(25.75, 1) AS RoundValue; -- 25.80
--ROUND(number, decimals, operation)
SELECT ROUND(235.415, -1) AS RoundValue; --240.000
```

For date;

```sql
SELECT CURRENT_TIMESTAMP; --standart for sqls
SELECT GETDATE();
--YYYY-MM-DD hh:mm:ss.mmm they are same
SELECT SYSDATETIME --nanosecs 

SELECT DATEADD(year, 1, '2017/08/25') AS DateAdd;
--DATEADD(interval, number, date)

SELECT DATEDIFF(year, '2017/08/25', '2011/08/25') AS DateDiff;
--DATEDIFF(interval, date1, date2)

SELECT DATEPART(year, '2017/08/25') AS DatePartInt; 
SELECT DATENAME(year, '2017/08/25') AS DatePartString;
```

Advanced;

```sql
SELECT COALESCE(NULL, NULL, NULL, 'W3Schools.com', NULL, 'Example.com');
SELECT ISNULL(NULL, 'W3Schools.com');
--ISNULL(expression, value)

SELECT IIF(500<1000, 'YES', 'NO');
--IIF(condition, value_if_true, value_if_false)



```
