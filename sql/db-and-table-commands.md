# Database & Table Commands

## Database Commands

```sql
CREATE DATABASE databasename;

SHOW DATABASES; -- MySQL / MariaDB

DROP DATABASE databasename;
```

## Table Commands

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype
);

-- Create a new table from a query (PostgreSQL, MySQL, Oracle)
-- In SQL Server, use: SELECT c1, c2 INTO new_table FROM old_table;
CREATE TABLE new_table AS
SELECT c1, c2
FROM old_table;

DROP TABLE Shippers;
```

## Altering Tables

```sql
ALTER TABLE table_name
ADD column_name datatype;

ALTER TABLE table_name
DROP COLUMN column_name;

-- Rename a column in SQL Server
EXEC sp_rename 'table_name.old_name', 'new_name', 'COLUMN';

-- Change column data type (SQL Server)
ALTER TABLE table_name
ALTER COLUMN column_name datatype;
```
