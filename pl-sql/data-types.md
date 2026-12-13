# Data Types

Common Oracle SQL / PL/SQL data types:

## Character Types

| Data Type | Description |
| --- | --- |
| `VARCHAR2(size [BYTE \| CHAR])` | Variable-length string (1 to 4000 bytes with `MAX_STRING_SIZE = STANDARD`, or up to 32767 bytes with `EXTENDED`). Size is required. |
| `NVARCHAR2(size)` | Variable-length Unicode string (`size` in characters; up to 4000 bytes standard / 32767 bytes extended). |
| `CHAR [(size [BYTE \| CHAR])]` | Fixed-length string, right-padded with spaces (default 1, max 2000 bytes/chars). |
| `NCHAR [(size)]` | Fixed-length Unicode string (default 1 character, max 2000 bytes). |
| `CLOB` / `NCLOB` | Character Large Object for database character set (`CLOB`) or Unicode (`NCLOB`), up to `(4 GB - 1) * DB_BLOCK_SIZE`. |
| `LONG` | Legacy variable-length character data up to 2 GB (deprecated; use `CLOB` instead). |

## Numeric Types

| Data Type | Description |
| --- | --- |
| `NUMBER [(p [, s])]` | Exact decimal number with precision `p` (1–38) and scale `s` (-84 to 127); uses 1–22 bytes. |
| `FLOAT [(p)]` | Subtype of `NUMBER` with binary precision `p` (1–126); uses 1–22 bytes. |
| `BINARY_FLOAT` | 32-bit IEEE 754 floating-point number (4 bytes). |
| `BINARY_DOUBLE` | 64-bit IEEE 754 floating-point number (8 bytes). |

## Date, Time & Interval Types

| Data Type | Description |
| --- | --- |
| `DATE` | Date and time (`YEAR` through `SECOND`, 4712 BC to 9999 AD, fixed 7 bytes). No fractional seconds or time zone. |
| `TIMESTAMP [(p)]` | `DATE` plus fractional seconds (`p` = 0–9, default 6; 7 or 11 bytes). |
| `TIMESTAMP [(p)] WITH TIME ZONE` | `TIMESTAMP` with explicit time zone offset (fixed 13 bytes). |
| `TIMESTAMP [(p)] WITH LOCAL TIME ZONE` | Normalized to database time zone on write; displayed in session time zone on read (7 or 11 bytes). |
| `INTERVAL YEAR [(p)] TO MONTH` | Duration in years and months (`p` = 0–9, default 2; fixed 5 bytes). |
| `INTERVAL DAY [(p1)] TO SECOND [(p2)]` | Duration in days, hours, minutes, and seconds (`p1` default 2, `p2` default 6; fixed 11 bytes). |

## Binary & Row Identifier Types

| Data Type | Description |
| --- | --- |
| `RAW(size)` | Variable-length raw binary data (up to 2000 bytes standard / 32767 bytes extended). |
| `LONG RAW` | Legacy raw binary data up to 2 GB (deprecated; use `BLOB` instead). |
| `BLOB` | Binary Large Object up to `(4 GB - 1) * DB_BLOCK_SIZE`. |
| `BFILE` | Locator pointing to an external binary file on the database server (up to 4 GB). |
| `ROWID` / `UROWID [(size)]` | Base-64 physical (`ROWID`) or logical (`UROWID`, default/max 4000 bytes) row address. |

> **Info:** PL/SQL also provides procedural-only scalar types such as `BOOLEAN` (`TRUE`, `FALSE`, `NULL`) and `PLS_INTEGER` (fast 32-bit signed integer).

## Source

- [Oracle Database SQL Language Reference — Data Types](https://docs.oracle.com/pls/topic/lookup?ctx=en/database/oracle/oracle-database/19/sqlqr&id=SQLRF55623)
