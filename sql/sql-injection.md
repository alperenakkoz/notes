# SQL Injection

**SQL Injection** is a **security vulnerability** that allows an attacker to interfere with the queries an application makes to its database. It happens when **user input is improperly sanitized**, and malicious SQL code is injected into a query.

Basic example for it;<br>

```sql
SELECT * FROM Users WHERE username = 'user_input' AND password = 'user_input';
//for username = ' OR 1=1 --
SELECT * FROM Users WHERE username = '' OR 1=1 --' AND password = '';
//you bypassed the password and got the all data
```

How to prevent?<br>

* Use Prepared Statements / Parameterized Queries
* Use ORM Frameworks
* Validate and Sanitize Input
* Use Least Privilege
