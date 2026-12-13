# Clustered and Non-Clustered Index

## Clustered Index

A **clustered index** determines the physical storage order of the rows in a table. Because rows can only be physically sorted in one order, a table can have **only one** clustered index.

By default, creating a `PRIMARY KEY` creates a clustered index on that column (in SQL Server). A clustered index can span multiple columns (a composite key), which still counts as a single clustered index.

Good candidate columns for a clustered index should:

1. Contain **sequential or ordered data** (to avoid page splits).
2. Have **unique values** (otherwise the engine adds a hidden uniquifier).

## Non-Clustered Index

A **non-clustered index** does **not** change the physical order of table rows. It is stored as a separate B-tree structure containing the **indexed column values** along with a **row locator** (pointer to the clustered index key or heap row ID).

A table can have **multiple** non-clustered indexes.

```sql
CREATE NONCLUSTERED INDEX IX_ProductVendor_VendorID
ON Purchasing.ProductVendor (BusinessEntityID);
```

## Comparison

| Criteria | Clustered Index | Non-Clustered Index |
| --- | --- | --- |
| **Per Table** | At most 1 | Multiple |
| **Best For** | Sorting and range queries | Exact lookups and selective queries |
| **Storage Overhead** | Lower (leaf nodes are the table data pages) | Higher (separate index structure) |
| **Leaf Node Contents** | The actual table data rows | Indexed key values + pointer (clustered key or RID) to the data row |

## Source

- [Difference between Clustered and Non-Clustered Index (GeeksforGeeks)](https://www.geeksforgeeks.org/sql/difference-between-clustered-and-non-clustered-index/)
