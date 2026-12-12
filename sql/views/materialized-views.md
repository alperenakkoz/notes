# Materialized Views

[https://www.geeksforgeeks.org/dbms/differences-between-views-and-materialized-views-in-sql/](https://www.geeksforgeeks.org/dbms/differences-between-views-and-materialized-views-in-sql/)

A materialized view stores the results of a query **physically** in the database for faster retrieval. Needs manual or automatic refresh to update.

Why we use it?

* Performance Improvement
* Reduce Load on Base Tables
* Support for Offline or Snapshot Reporting (like monthly/weekly/daily)
* Optimizing Distributed Databases

[https://www.sqlservertutorial.net/sql-server-views/sql-server-indexed-view/](https://www.sqlservertutorial.net/sql-server-views/sql-server-indexed-view/)

It can only be updated with **Automatic Refresh (on data change)** in **SQL SERVER.**
