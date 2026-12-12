---
description: https://www.w3schools.com/sql/sql_view.asp
---

# Views

Why use it?

* Simplify Complex Queries
* Enhance Security. You may want to hide real table and it's columns.
* Reuse Queries

```sql
CREATE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;
```

Call the view like you call a table with SELECT.

```sql
CREATE OR REPLACE VIEW view_name AS
SELECT column1, column2, ...
FROM table_name
WHERE condition;

DROP VIEW view_name;
```

