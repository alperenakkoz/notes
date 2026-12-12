# Clustered and Non-Clustered Index

[https://www.geeksforgeeks.org/sql/difference-between-clustered-and-non-clustered-index/](https://www.geeksforgeeks.org/sql/difference-between-clustered-and-non-clustered-index/)

#### **Clustered Index**

A clustered index determines the physical order of the data in the table. When created on a column, it sorts the rows according to that index.\
There can be **only one** clustered index per table. By default, it is created on the **primary key**, which is why we often see IDs in order.\
In cases like composite keys, it can involve multiple columns, but it's still considered a **single** clustered index.

To be suitable for a clustered index, the column(s) should:

1. Contain **sequential or ordered data**.
2. Have **unique values** (or be made unique, e.g., with an internal identifier if needed).

***

#### **Non-Clustered Index**

A non-clustered index does **not** affect the physical order of data.\
It is a separate structure from the table itself. The index stores a **copy of the indexed columns** along with a **pointer** to the actual data rows.\
A table can have **multiple** non-clustered indexes.

```sql
CREATE NONCLUSTERED INDEX IX_ProductVendor_VendorID ON 
Purchasing.ProductVendor (BusinessEntityID);
```

| Criteria     | Clustered Index                       | Non-Clustered Index                                                      |
| ------------ | ------------------------------------- | ------------------------------------------------------------------------ |
| **Speed**    | **sorting and range queries**         | specific (exact match) searches                                          |
| Memory Usage | Less                                  | More                                                                     |
| **Pointer**  | **Pointers** point to the data blocks | It holds both the **indexed value** and a **pointer to the actual row**. |

<br>
