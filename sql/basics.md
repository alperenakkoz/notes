---
description: Used w3Schools
---

# Basics

* **SELECT**: Used to retrieve data from a table.
* **SELECT INTO**: [https://www.w3schools.com/sql/sql\_select\_into.asp](https://www.w3schools.com/sql/sql_select_into.asp)\
  Used to insert data from existing tables into a **new table**.

[https://www.w3schools.com/sql/sql\_top.asp](https://www.w3schools.com/sql/sql_top.asp)

```sql
SELECT column1, column2 FROM table_name;

SELECT * FROM table_name;

SELECT DISTINCT column1, column2 FROM table_name;

SELECT COUNT(DISTINCT column1) FROM table_name;

--cool tip from w3schools
SELECT * INTO newtable
FROM oldtable
WHERE 1 = 0;
```

* **WHERE**: Used to **filter** the query. Use **AND** and **OR** to combine conditions, and **NOT** for negation.

```sql
SELECT column1, column2 FROM table_name WHERE condition;

-- = > < >= <= <> != BETWEEN LIKE IN

SELECT * FROM table_name WHERE Note <> 18;

SELECT * FROM table_name WHERE Note BETWEEN 40 AND 60;

--https://www.w3schools.com/sql/sql_like.asp
--https://www.w3schools.com/sql/sql_wildcards.asp

SELECT * FROM table_name WHERE column1 IN ('Paris','London');

```

* **ORDER BY**: Used to **sort** the results. The default behavior is **ascending order (ASC)**.

```sql
SELECT column1, column2 FROM table_name ORDER BY column1, column2 ASC|DESC;
```

* INSERT INTO: For adding data to the table.

```sql
INSERT INTO table_name (column1, column2) VALUES (value1, value2);

INSERT INTO table_name VALUES (value1, value2);

INSERT INTO table_name VALUES (value1, value2), (value3, value4), (value5, value6);
```

* [NULL](https://www.w3schools.com/sql/sql_null_values.asp)
* [https://www.w3schools.com/sql/sql\_isnull.asp](https://www.w3schools.com/sql/sql_isnull.asp)&#x20;

```sql
SELECT column_names FROM table_name WHERE column_name IS NULL;

SELECT column_names FROM table_name WHERE column_name IS NOT NULL;

SELECT ISNULL(column1, 0) FROM TABLE1;
SELECT COALESCE(column1, 0) FROM TABLE1;
```

* **UPDATE**: Used to **modify** existing records. If the **WHERE** clause is missing, it will update **all rows** in the table.

```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```

* **DELETE**: Used to **remove** records. If the **WHERE** clause is missing, it will delete **all data** in the table.

```sql
DELETE FROM table_name WHERE condition;
```

* [https://www.w3schools.com/sql/sql\_aggregate\_functions.asp](https://www.w3schools.com/sql/sql_aggregate_functions.asp)
* ALIAS&#x20;

```sql
--AS not necessary
SELECT column1 ID, column2 AS CustomerFROM Customers;
```

* JOIN
  * **INNER JOIN** (the default): A ∩ B (intersection of A and B)
  * **LEFT JOIN**: A ∪ (A ∩ B) — all records from A plus matching records from B
  * **RIGHT JOIN**: B ∪ (A ∩ B) — all records from B plus matching records from A
  * **FULL OUTER JOIN**: A ∪ B — all records from both A and B

```sql
SELECT column_name(s)
FROM table1
JOIN table2
ON table1.column_name = table2.column_name;

--self join
SELECT column_name(s)
FROM table1 T1, table1 T2
WHERE condition;
```

* **UNION** and **UNION ALL**: Used to **combine rows** from multiple queries. **JOIN** combines **columns** from different tables!

```sql
SELECT column_name(s) FROM table1
UNION
SELECT column_name(s) FROM table2;

--allow duplicates
SELECT column_name(s) FROM table1
UNION ALL
SELECT column_name(s) FROM table2;

```

* **GROUP BY**: Usually used with aggregate functions like `COUNT()`, `MAX()`, `MIN()`, `SUM()`, and `AVG()`.

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
ORDER BY column_name(s);
```

* **HAVING**: Aggregate functions **cannot** be used in the `WHERE` clause, so we use `HAVING` instead.

```sql
SELECT column_name(s)
FROM table_name
WHERE condition
GROUP BY column_name(s)
HAVING condition
ORDER BY column_name(s);
```

* EXISTS: Checks for the **existence** or **non-existence** of rows. [https://www.w3schools.com/sql/sql\_exists.asp](https://www.w3schools.com/sql/sql_exists.asp)
* ANY and ALL: [https://www.w3schools.com/sql/sql\_any\_all.asp](https://www.w3schools.com/sql/sql_any_all.asp)
* [https://www.w3schools.com/sql/sql\_dates.](https://www.w3schools.com/sql/sql_dates.asp)
* CASE

```sql
CASE
    WHEN condition1 THEN result1
    WHEN condition2 THEN result2
    WHEN conditionN THEN resultN
    ELSE result
END;
```
