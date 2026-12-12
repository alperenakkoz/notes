# DB & Table commands

```sql
CREATE DATABASE databasename;
SHOW DATABASES;
DROP DATABASE databasename;
```

```sql
CREATE TABLE table_name (
    column1 datatype,
    column2 datatype,
    column3 datatype
);

CREATE TABLE NEWTABLE AS
SELECT c1, c2
FROM OLDTABLE;

DROP TABLE Shippers;
```

```sql
ALTER TABLE table_name
ADD column_name datatype;

ALTER TABLE table_name
DROP COLUMN column_name;

--in sql server
EXEC sp_rename 'table_name.old_name',  'new_name', 'COLUMN';

ALTER TABLE table_name
ALTER COLUMN column_name datatype;

```
