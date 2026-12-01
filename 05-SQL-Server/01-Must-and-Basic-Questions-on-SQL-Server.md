# Part 1: Must and Basic Questions on SQL Server

[<- Module 5 - SQL Server](README.md)

### Q1. Explain normalization ?

**Answer:** Normalization is the process of organizing tables and columns to reduce data redundancy and avoid insert/update/delete anomalies, by splitting data into related tables linked through keys.

Key points:
- Goal: store each fact once, so a change is made in one place.
- Achieved through normal forms (1NF, 2NF, 3NF, BCNF, ...).
- Removes anomalies:
  - **Update anomaly** - changing a department name in 500 employee rows.
  - **Insert anomaly** - cannot add a department until an employee exists.
  - **Delete anomaly** - deleting the last employee loses the department info.
- Trade-off: more tables means more joins when reading.

### Q2. How to implement normalization ?

**Answer:** Identify repeating or redundant data, move it into its own table with a primary key, and reference it from the original table with a foreign key; repeat until the design satisfies the required normal form (usually 3NF).

Steps:
1. Make every column atomic and remove repeating groups (1NF).
2. Identify the primary key; move columns that depend on only part of a composite key into a separate table (2NF).
3. Move columns that depend on another non-key column into a separate table (3NF).
4. Link tables with foreign keys.

```sql
-- Before: redundant
-- Employee(EmpId, Name, DeptName, DeptLocation)

-- After: normalized
CREATE TABLE Dept (DeptId INT PRIMARY KEY, DeptName VARCHAR(50), DeptLocation VARCHAR(50));
CREATE TABLE Emp  (EmpId INT PRIMARY KEY, Name VARCHAR(50),
                   DeptId INT FOREIGN KEY REFERENCES Dept(DeptId));
```

### Q3. What is denormalization ?

**Answer:** Denormalization is intentionally adding redundancy (duplicated columns, pre-joined or pre-aggregated tables) to a normalized design to make reads faster by avoiding expensive joins.

Key points:
- Used in reporting, data warehouses (OLAP), read-heavy screens, dashboards.
- Examples: storing `CustomerName` on the `Order` table, keeping a `TotalAmount` column on an invoice header, summary tables, indexed views.
- Cost: more storage, slower writes, risk of inconsistent data; needs triggers/jobs/application logic to keep copies in sync.

### Q4. Explain OLTP vs OLAP ?

**Answer:** OLTP (Online Transaction Processing) systems handle many small, fast read/write transactions for day-to-day operations; OLAP (Online Analytical Processing) systems handle complex, read-heavy analytical queries over large historical data.

| Aspect | OLTP | OLAP |
|---|---|---|
| Purpose | Run the business (orders, payments) | Analyze the business (reports, BI) |
| Operations | INSERT/UPDATE/DELETE, short queries | Mostly SELECT, large aggregations |
| Design | Normalized (3NF) | Denormalized (star/snowflake schema) |
| Data | Current, detailed | Historical, summarized |
| Query volume | Very many, small | Few, heavy |
| Response time | Milliseconds | Seconds to minutes |
| Example | Banking app, e-commerce DB | Data warehouse, SSAS cube |

### Q5. Explain 1st,2nd and 3rd Normal form ?

**Answer:** 1NF requires atomic values and no repeating groups; 2NF requires 1NF plus no partial dependency on part of a composite key; 3NF requires 2NF plus no transitive dependency (non-key columns depend only on the key).

**1NF - atomic values, no repeating groups**
```
Bad:  StudentId | Name | Phones
      1         | Raj  | 111, 222
Good: StudentId | Name | Phone
      1         | Raj  | 111
      1         | Raj  | 222      (or move phones to a separate table)
```

**2NF - no partial dependency** (relevant when the key is composite)
```
Bad:  OrderItem(OrderId, ProductId, Qty, ProductName)
      ProductName depends only on ProductId, not the whole key (OrderId, ProductId).
Good: OrderItem(OrderId, ProductId, Qty)
      Product(ProductId, ProductName)
```

**3NF - no transitive dependency**
```
Bad:  Employee(EmpId, Name, DeptId, DeptName)
      EmpId -> DeptId -> DeptName (DeptName depends on a non-key column)
Good: Employee(EmpId, Name, DeptId)
      Department(DeptId, DeptName)
```

Memory hook: "The key (1NF), the whole key (2NF), and nothing but the key (3NF)."

### Q6. Primary Key vs Unique key ?

**Answer:** Both enforce uniqueness, but a primary key identifies the row, cannot be NULL and only one is allowed per table; a unique key allows one NULL (in SQL Server) and a table can have many.

| Aspect | Primary Key | Unique Key |
|---|---|---|
| Count per table | Only one | Many |
| NULLs | Not allowed | One NULL allowed (SQL Server treats NULLs as equal for unique constraints) |
| Default index | Clustered (if none exists) | Non-clustered |
| Purpose | Row identity, FK target | Business uniqueness (Email, PAN) |
| Referenced by FK | Yes | Yes (also allowed) |

```sql
CREATE TABLE Users (
    UserId INT PRIMARY KEY,
    Email  VARCHAR(100) UNIQUE
);
```

Tip: to allow multiple NULLs but unique non-NULL values, use a filtered unique index: `CREATE UNIQUE INDEX UX_Email ON Users(Email) WHERE Email IS NOT NULL;`

### Q7. Differentiate between Char vs Varchar ?

**Answer:** `CHAR(n)` is fixed-length and always uses n bytes (padded with spaces); `VARCHAR(n)` is variable-length and uses only the actual data length plus 2 bytes of overhead.

| Aspect | CHAR(n) | VARCHAR(n) |
|---|---|---|
| Length | Fixed | Variable |
| Storage | n bytes always | actual length + 2 bytes |
| Padding | Pads with trailing spaces | No padding |
| Max | 8000 | 8000, or `VARCHAR(MAX)` up to 2 GB |
| Best for | Fixed-size codes (country code, gender, Y/N) | Names, addresses, descriptions |
| Performance | Slightly faster for fixed data, no row-length changes on update | Saves space for varying data |

```sql
DECLARE @c CHAR(10) = 'SQL', @v VARCHAR(10) = 'SQL';
SELECT DATALENGTH(@c) AS CharBytes, DATALENGTH(@v) AS VarcharBytes;
-- CharBytes = 10, VarcharBytes = 3
```

### Q8. Differentiate between Char vs NChar ?

**Answer:** `CHAR` stores non-Unicode data (1 byte per character, code-page dependent) while `NCHAR` stores Unicode data (UTF-16, 2 bytes per character), so NCHAR can store any language such as Hindi, Chinese or Arabic.

| Aspect | CHAR(n) | NCHAR(n) |
|---|---|---|
| Character set | Non-Unicode (collation code page) | Unicode (UCS-2/UTF-16) |
| Bytes per character | 1 | 2 |
| Max length | 8000 characters | 4000 characters |
| Literal prefix | `'abc'` | `N'abc'` |
| Multilingual | No | Yes |

```sql
DECLARE @a CHAR(10) = N'नमस्ते', @b NCHAR(10) = N'नमस्ते';
SELECT @a, @b;   -- @a shows ?????? , @b shows नमस्ते
```

Note: the same applies to `VARCHAR` vs `NVARCHAR`. Since SQL Server 2019, `CHAR/VARCHAR` with a `_UTF8` collation can also store Unicode.

### Q9. Whats the size of Char vs NChar ?

**Answer:** `CHAR(n)` takes n bytes (1 byte per character, n up to 8000); `NCHAR(n)` takes 2 x n bytes (2 bytes per character, n up to 4000). Both are fixed and padded regardless of the actual value.

```sql
DECLARE @c CHAR(10) = 'Hi', @n NCHAR(10) = N'Hi';
SELECT DATALENGTH(@c) AS CharSize,   -- 10
       DATALENGTH(@n) AS NCharSize;  -- 20
```

Similarly `VARCHAR` = actual chars + 2 bytes, `NVARCHAR` = 2 x actual chars + 2 bytes. (Supplementary characters such as some emoji take 4 bytes in NCHAR/NVARCHAR.)

### Q10. What is the use of Index ?

**Answer:** An index is a separate on-disk structure (B-tree) that lets SQL Server find rows quickly without scanning the whole table, similar to the index at the back of a book.

Key points:
- Speeds up `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY` on the indexed columns.
- Enforces uniqueness (primary key / unique constraints create indexes).
- Cost: extra storage and slower `INSERT/UPDATE/DELETE` because indexes must be maintained.
- Do not over-index; index columns used in filters and joins with good selectivity.

```sql
CREATE NONCLUSTERED INDEX IX_Employee_Name ON Employee(Name);
SELECT * FROM Employee WHERE Name = 'Raju';  -- index seek instead of table scan
```

### Q11. How does it make search faster?

**Answer:** An index stores keys in a sorted balanced tree (B-tree), so SQL Server navigates from the root page through intermediate pages to the leaf page in a few reads (logarithmic, O(log n)) instead of reading every page (a full scan, O(n)).

How it works:
- **Root node** -> **intermediate nodes** -> **leaf nodes**.
- Each level narrows the range, like a binary search. A table with millions of rows usually needs only 3-4 page reads to find a key.
- **Clustered index:** leaf level contains the actual data rows.
- **Non-clustered index:** leaf level contains the key plus a row locator (clustered key or RID); SQL Server may then do a **Key Lookup** to fetch other columns.
- Covering indexes (`INCLUDE` columns) avoid lookups entirely.

```
                [Root: 1..1000]
               /                \
     [1..500]                     [501..1000]
     /     \                       /       \
 [1..250] [251..500]          [501..750] [751..1000]   <- leaf pages
```

### Q12. What are the two types of Indexes ?

**Answer:** The two main types are **Clustered** and **Non-Clustered** indexes.

- **Clustered:** determines the physical (logical) order of the data rows; the table data *is* the index leaf level. Only one per table.
- **Non-Clustered:** separate structure with keys and pointers to the data rows. Up to 999 per table.

Other specialised types: unique, filtered, covering (with INCLUDE), columnstore, full-text, XML, spatial.

### Q13. Clustered vs Non-Clustered index

**Answer:** A clustered index sorts and stores the actual table rows by the index key (one per table); a non-clustered index is a separate structure holding keys and pointers back to the rows (up to 999 per table).

| Aspect | Clustered | Non-Clustered |
|---|---|---|
| Count per table | 1 | Up to 999 |
| Leaf level | Actual data rows | Index key + row locator (clustered key or RID) |
| Data order | Rows stored in key order | Does not affect row order |
| Extra storage | No (it is the table) | Yes |
| Lookup | Direct | May need key lookup for extra columns |
| Default created by | PRIMARY KEY | UNIQUE constraint |
| Analogy | Telephone directory sorted by name | Index at the back of a book |
| Good for | Range queries, ORDER BY on key | Selective lookups on other columns |

```sql
CREATE CLUSTERED INDEX CIX_Orders_OrderDate ON Orders(OrderDate);
CREATE NONCLUSTERED INDEX IX_Orders_CustomerId ON Orders(CustomerId) INCLUDE (Amount);
```

A table without a clustered index is called a **heap**.

### Q14. Function vs Stored Procedures

**Answer:** A function must return a value (scalar or table) and can be used inside a SELECT, but cannot change database state; a stored procedure can return zero or many result sets and output parameters, can perform DML/DDL and transactions, but cannot be used inside a SELECT.

| Aspect | Function (UDF) | Stored Procedure |
|---|---|---|
| Return | Must return a scalar or table | Optional; return int, OUT params, result sets |
| Use in SELECT/WHERE/JOIN | Yes | No (only `EXEC`) |
| INSERT/UPDATE/DELETE on tables | No (only on table variables inside) | Yes |
| Transactions | Not allowed | Allowed |
| TRY...CATCH | Not allowed | Allowed |
| Call the other | Cannot call a procedure | Can call functions |
| Parameters | Input only | Input and output |
| Dynamic SQL / temp tables | No | Yes |

```sql
CREATE FUNCTION dbo.fn_AnnualSalary (@Monthly DECIMAL(10,2))
RETURNS DECIMAL(12,2)
AS BEGIN RETURN @Monthly * 12; END;
GO
SELECT Name, dbo.fn_AnnualSalary(Salary) AS Annual FROM Employee;
GO
CREATE PROCEDURE dbo.usp_GiveRaise @DeptId INT, @Pct DECIMAL(5,2)
AS
BEGIN
    UPDATE Employee SET Salary = Salary * (1 + @Pct/100) WHERE DeptId = @DeptId;
END;
GO
EXEC dbo.usp_GiveRaise @DeptId = 1, @Pct = 10;
```

### Q15. What are triggers and why do you need it ?

**Answer:** A trigger is a special stored procedure that runs automatically when an event happens on a table/view (INSERT, UPDATE, DELETE) or in the database/server (CREATE, ALTER, LOGON). It is used for auditing, enforcing complex business rules, and keeping derived data in sync.

Key points:
- Inside DML triggers you get two virtual tables: `inserted` (new rows) and `deleted` (old rows). An UPDATE fills both.
- Triggers fire **once per statement**, not once per row; always write set-based code.
- Downsides: hidden logic, harder debugging, extra overhead; use sparingly.

```sql
CREATE TABLE EmployeeAudit (EmpId INT, OldSalary DECIMAL(10,2), NewSalary DECIMAL(10,2),
                            ChangedOn DATETIME2 DEFAULT SYSDATETIME());
GO
CREATE TRIGGER trg_Employee_SalaryAudit ON Employee
AFTER UPDATE
AS
BEGIN
    SET NOCOUNT ON;
    INSERT INTO EmployeeAudit (EmpId, OldSalary, NewSalary)
    SELECT d.EmpId, d.Salary, i.Salary
    FROM inserted i JOIN deleted d ON i.EmpId = d.EmpId
    WHERE ISNULL(i.Salary, -1) <> ISNULL(d.Salary, -1);
END;
```

### Q16. What are types of triggers ?

**Answer:** SQL Server has DML triggers (AFTER and INSTEAD OF), DDL triggers and LOGON triggers.

| Type | Fires on | Example use |
|---|---|---|
| DML - AFTER (FOR) | INSERT/UPDATE/DELETE after the statement succeeds | Audit, cascade logic |
| DML - INSTEAD OF | Replaces the INSERT/UPDATE/DELETE | Updatable views, soft delete |
| DDL | CREATE/ALTER/DROP at database or server level | Block dropping tables, schema audit |
| LOGON | User login | Restrict logins by time/host |

```sql
-- DDL trigger: prevent table drops
CREATE TRIGGER trg_NoDropTable ON DATABASE
FOR DROP_TABLE
AS
BEGIN
    PRINT 'Dropping tables is not allowed.';
    ROLLBACK;
END;
```

### Q17. Differentiate between After trigger vs Instead Of ?

**Answer:** An AFTER trigger runs after the DML statement has executed (and constraints passed), while an INSTEAD OF trigger runs in place of the DML statement, so the original action does not happen unless the trigger performs it.

| Aspect | AFTER trigger | INSTEAD OF trigger |
|---|---|---|
| When it runs | After the action succeeds | Instead of the action |
| Original action | Already happened (can ROLLBACK) | Not performed unless trigger does it |
| Constraint check | Before trigger fires | Trigger fires before constraints |
| Defined on | Tables only | Tables and views |
| Count per action | Multiple allowed | One per INSERT/UPDATE/DELETE per object |
| Typical use | Auditing, cascade updates | Soft delete, updatable multi-table views, validation |

```sql
-- Soft delete using INSTEAD OF
ALTER TABLE Employee ADD IsDeleted BIT NOT NULL DEFAULT 0;
GO
CREATE TRIGGER trg_Employee_SoftDelete ON Employee
INSTEAD OF DELETE
AS
BEGIN
    UPDATE e SET IsDeleted = 1
    FROM Employee e JOIN deleted d ON e.EmpId = d.EmpId;
END;
```

### Q18. What is need of Identity ?

**Answer:** `IDENTITY` auto-generates sequential numeric values for a column on insert, typically used as a surrogate primary key so you do not have to generate IDs manually.

Key points:
- Syntax: `IDENTITY(seed, increment)`, e.g. `IDENTITY(1,1)`.
- Only one identity column per table.
- Values are **not guaranteed gap-free** (rollbacks, failed inserts, server restarts with identity cache can create gaps).
- Get the last generated value with `SCOPE_IDENTITY()` (current scope; preferred), not `@@IDENTITY` (can return a value generated by a trigger).
- Insert explicit values with `SET IDENTITY_INSERT TableName ON`.
- Reset with `DBCC CHECKIDENT('TableName', RESEED, 0)`.
- Alternative: `SEQUENCE` object (shareable across tables).

```sql
INSERT INTO Employee (Name, Salary, DeptId) VALUES ('Neha', 6000, 3);
SELECT SCOPE_IDENTITY() AS NewEmpId;
```

### Q19. Explain transactions and how to implement it ?

**Answer:** A transaction is a group of statements that execute as a single unit of work: either all succeed (COMMIT) or all are undone (ROLLBACK). Transactions guarantee the ACID properties.

ACID:
- **Atomicity** - all or nothing.
- **Consistency** - data moves from one valid state to another.
- **Isolation** - concurrent transactions do not interfere (controlled by isolation levels).
- **Durability** - committed data survives crashes (transaction log).

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Account SET Balance = Balance - 1000 WHERE AccountId = 1;
    UPDATE Account SET Balance = Balance + 1000 WHERE AccountId = 2;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0
        ROLLBACK TRANSACTION;
    THROW;   -- re-raise the error to the caller
END CATCH;
```

Tips: use `SET XACT_ABORT ON` so any runtime error rolls back the whole transaction; isolation levels are READ UNCOMMITTED, READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE, SNAPSHOT. `SAVE TRANSACTION name` creates a savepoint for partial rollback.

### Join sample data (used for Q20-Q24)

```
Employee                                   Department
EmpId | Name   | DeptId                    DeptId | DeptName
1     | Shiv   | 1                         1      | IT
2     | Raju   | 1                         2      | HR
3     | Sukesh | 2                         3      | Finance
4     | Priya  | 2
5     | Amit   | NULL
```

### Q20. What are inner joins ?

**Answer:** An INNER JOIN returns only the rows that have matching values in both tables; non-matching rows from either side are excluded.

```sql
SELECT e.Name, d.DeptName
FROM Employee e
INNER JOIN Department d ON e.DeptId = d.DeptId;
```

Result:
```
Name   | DeptName
Shiv   | IT
Raju   | IT
Sukesh | HR
Priya  | HR
```
Amit (no department) and Finance (no employees) are excluded.

### Q21. Explain Left join ?

**Answer:** A LEFT (OUTER) JOIN returns all rows from the left table plus matching rows from the right table; where there is no match, right-side columns are NULL.

```sql
SELECT e.Name, d.DeptName
FROM Employee e
LEFT JOIN Department d ON e.DeptId = d.DeptId;
```

Result:
```
Name   | DeptName
Shiv   | IT
Raju   | IT
Sukesh | HR
Priya  | HR
Amit   | NULL
```

Common pattern - find rows with no match (anti-join):
```sql
SELECT e.Name FROM Employee e
LEFT JOIN Department d ON e.DeptId = d.DeptId
WHERE d.DeptId IS NULL;      -- Amit
```

### Q22. Explain Right join ?

**Answer:** A RIGHT (OUTER) JOIN returns all rows from the right table plus matching rows from the left table; where there is no match, left-side columns are NULL.

```sql
SELECT e.Name, d.DeptName
FROM Employee e
RIGHT JOIN Department d ON e.DeptId = d.DeptId;
```

Result:
```
Name   | DeptName
Shiv   | IT
Raju   | IT
Sukesh | HR
Priya  | HR
NULL   | Finance
```

A RIGHT JOIN can always be rewritten as a LEFT JOIN by swapping the table order; most teams prefer LEFT JOIN for readability.

### Q23. Explain Full outer joins ?

**Answer:** A FULL OUTER JOIN returns all rows from both tables, matching them where possible and filling NULLs on whichever side has no match. It is the combination of LEFT and RIGHT join results.

```sql
SELECT e.Name, d.DeptName
FROM Employee e
FULL OUTER JOIN Department d ON e.DeptId = d.DeptId;
```

Result:
```
Name   | DeptName
Shiv   | IT
Raju   | IT
Sukesh | HR
Priya  | HR
Amit   | NULL
NULL   | Finance
```

Use case: reconciling two data sources to find records missing on either side.

### Q24. Explain Cross joins ?

**Answer:** A CROSS JOIN returns the Cartesian product: every row of the first table combined with every row of the second table, so the result has rows(A) x rows(B). It has no ON clause.

```sql
SELECT s.Size, c.Color
FROM (VALUES ('S'),('M')) s(Size)
CROSS JOIN (VALUES ('Red'),('Blue'),('Green')) c(Color);
```

Result (2 x 3 = 6 rows):
```
Size | Color
S    | Red
S    | Blue
S    | Green
M    | Red
M    | Blue
M    | Green
```

Use cases: generating combinations (sizes x colors), calendar/date x product grids, test data. Be careful on large tables - 10,000 x 10,000 = 100 million rows.

### Join summary

| Join | Returns |
|---|---|
| INNER | Only matching rows |
| LEFT | All left + matching right (NULL if none) |
| RIGHT | All right + matching left (NULL if none) |
| FULL OUTER | All rows from both sides |
| CROSS | Every combination (Cartesian product) |
| SELF | A table joined to itself (see Q43) |

---

[<- Back to Module 5 - SQL Server](README.md)
