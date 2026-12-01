# Part 2: Essential Concepts of SQL Server

[<- Module 5 - SQL Server](README.md)

### Q25. Why do we need UNION ?

**Answer:** UNION combines the result sets of two or more SELECT statements into a single result set (vertically, row-wise) and removes duplicate rows.

Use cases: merging data from similar tables (current + archive orders), combining customers and suppliers into one contact list, building a report from multiple sources.

```sql
SELECT Name, 'Customer' AS Type FROM Customers
UNION
SELECT Name, 'Supplier'        FROM Suppliers;
```

Rules: same number of columns, compatible data types, column names come from the first SELECT, ORDER BY only once at the end.

### Q26. Differentiate between Union vs Union All ?

**Answer:** UNION removes duplicate rows (which needs a sort/hash operation), while UNION ALL keeps all rows including duplicates and is therefore faster.

| Aspect | UNION | UNION ALL |
|---|---|---|
| Duplicates | Removed | Kept |
| Performance | Slower (distinct sort/hash) | Faster |
| Use when | You need distinct rows | Data is already distinct or duplicates are needed |

```sql
SELECT City FROM (VALUES ('Mumbai'),('Pune')) a(City)
UNION
SELECT City FROM (VALUES ('Pune'),('Delhi')) b(City);
-- Mumbai, Pune, Delhi   (3 rows)

SELECT City FROM (VALUES ('Mumbai'),('Pune')) a(City)
UNION ALL
SELECT City FROM (VALUES ('Pune'),('Delhi')) b(City);
-- Mumbai, Pune, Pune, Delhi   (4 rows)
```

Prefer UNION ALL whenever duplicates are impossible or acceptable.

### Q27. can we have unequal columns in Union?

**Answer:** No. Every SELECT in a UNION must return the same number of columns; otherwise SQL Server raises error 205 ("All queries combined using a UNION ... must have an equal number of expressions in their target lists"). Work around it by adding placeholder columns (NULL or constants).

```sql
-- Error: 3 columns vs 2 columns
SELECT EmpId, Name, Salary FROM Employee
UNION
SELECT DeptId, DeptName FROM Department;

-- Fix: pad with NULL
SELECT EmpId, Name, Salary FROM Employee
UNION
SELECT DeptId, DeptName, NULL FROM Department;
```

### Q28. Can column have different data types in Union ?

**Answer:** Yes, as long as the data types are compatible (implicitly convertible); SQL Server converts the result column to the type with the higher data-type precedence. Incompatible types cause a conversion error.

```sql
SELECT 1 AS Val          -- INT
UNION ALL
SELECT 2.5;              -- result column becomes DECIMAL: 1.0, 2.5

SELECT 1 AS Val
UNION ALL
SELECT 'abc';            -- Error: conversion failed converting 'abc' to int
                         -- (INT has higher precedence than VARCHAR)

-- Fix with explicit CAST
SELECT CAST(1 AS VARCHAR(10)) UNION ALL SELECT 'abc';
```

### Q29. Which Aggregate function have you used ?

**Answer:** Commonly used aggregate functions are `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, plus `STRING_AGG`, `COUNT_BIG`, `STDEV`, `VAR`. All of them except `COUNT(*)` ignore NULL values.

```sql
SELECT COUNT(*)               AS TotalRows,   -- 5 (counts every row)
       COUNT(DeptId)          AS WithDept,    -- 4 (ignores NULL)
       COUNT(DISTINCT DeptId) AS Depts,       -- 2
       SUM(Salary)            AS TotalSalary, -- 32000
       AVG(Salary)            AS AvgSalary,   -- 6400
       MIN(Salary)            AS MinSalary,   -- 4000
       MAX(Salary)            AS MaxSalary,   -- 9000
       STRING_AGG(Name, ', ') AS Names        -- SQL Server 2017+
FROM Employee;
```

Note: `AVG` on an INT column returns an INT (integer result); use `AVG(CAST(col AS DECIMAL(10,2)))` when decimals matter.

### Q30. When to use Group by ?

**Answer:** Use GROUP BY when you want to aggregate rows into groups and compute a summary (count, sum, average) per group, for example total salary per department.

```sql
SELECT d.DeptName, COUNT(*) AS EmpCount, SUM(e.Salary) AS TotalSalary
FROM Employee e
JOIN Department d ON e.DeptId = d.DeptId
GROUP BY d.DeptName;
```

Result:
```
DeptName | EmpCount | TotalSalary
HR       | 2        | 12000
IT       | 2        | 16000
```

Variants: `GROUP BY ROLLUP(...)`, `CUBE(...)`, `GROUPING SETS(...)` for subtotals and grand totals.

### Q31. Can we select column which is not part of group by ?

**Answer:** No. In a GROUP BY query, every column in the SELECT list must either be in the GROUP BY clause or be wrapped in an aggregate function; otherwise SQL Server raises error 8120 ("Column ... is invalid in the select list because it is not contained in either an aggregate function or the GROUP BY clause").

```sql
-- Error
SELECT DeptId, Name, SUM(Salary) FROM Employee GROUP BY DeptId;

-- Fix 1: aggregate it
SELECT DeptId, MAX(Name) AS AnyName, SUM(Salary) FROM Employee GROUP BY DeptId;

-- Fix 2: window function keeps detail rows plus the group total
SELECT DeptId, Name, Salary,
       SUM(Salary) OVER (PARTITION BY DeptId) AS DeptTotal
FROM Employee;
```

### Q32. What is having clause ?

**Answer:** HAVING filters groups after GROUP BY has aggregated them, so its condition can use aggregate functions (which WHERE cannot).

```sql
-- Departments with more than 1 employee and total salary above 13000
SELECT DeptId, COUNT(*) AS EmpCount, SUM(Salary) AS Total
FROM Employee
GROUP BY DeptId
HAVING COUNT(*) > 1 AND SUM(Salary) > 13000;
```

Result:
```
DeptId | EmpCount | Total
1      | 2        | 16000
```

### Q33. Having clause vs Where clause

**Answer:** WHERE filters individual rows before grouping and cannot use aggregates; HAVING filters groups after grouping and can use aggregates.

| Aspect | WHERE | HAVING |
|---|---|---|
| Filters | Rows | Groups |
| Applied | Before GROUP BY | After GROUP BY |
| Aggregate functions | Not allowed | Allowed |
| Without GROUP BY | Normal use | Allowed (whole result is one group), rarely used |
| Usable in UPDATE/DELETE | Yes | No |
| Performance | Reduces rows early | Put non-aggregate filters in WHERE instead |

Logical query processing order: `FROM -> ON -> JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> TOP/OFFSET`.

```sql
SELECT DeptId, AVG(Salary) AS AvgSal
FROM Employee
WHERE Salary > 4000          -- row filter
GROUP BY DeptId
HAVING AVG(Salary) > 6000;   -- group filter
```

### Q34. How can we sort records ?

**Answer:** Use the ORDER BY clause with ASC (default) or DESC; you can sort by multiple columns, expressions, aliases or column positions.

```sql
SELECT Name, DeptId, Salary
FROM Employee
ORDER BY DeptId ASC, Salary DESC, Name;

-- Sort by alias
SELECT Name, Salary * 12 AS Annual FROM Employee ORDER BY Annual DESC;

-- Custom sort: NULL departments last
SELECT Name, DeptId FROM Employee
ORDER BY CASE WHEN DeptId IS NULL THEN 1 ELSE 0 END, DeptId;
```

Note: SQL Server treats NULL as the lowest value, so NULLs come first in ascending order.

### Q35. Whats the default sort ?

**Answer:** ORDER BY sorts ascending (ASC) by default. But if a query has no ORDER BY at all, SQL Server guarantees **no** order - rows come back in whatever order the execution plan produces.

Key points:
- Results often appear in clustered index or insertion order, but this is not guaranteed and can change with parallelism, a different plan, new indexes or data growth.
- ORDER BY inside a view, subquery or CTE (e.g. with `TOP 100 PERCENT`) does not guarantee the order of the final output.
- Always specify ORDER BY in the outermost query when order matters.

### Q36. How can we remove duplicates ?

**Answer:** To remove duplicates from query output, use `DISTINCT` (or GROUP BY); to remove duplicate rows physically from a table, use `ROW_NUMBER()` in a CTE and DELETE (see Part 8).

```sql
-- Distinct values in the result
SELECT DISTINCT DeptId FROM Employee;

-- Same with GROUP BY
SELECT DeptId FROM Employee GROUP BY DeptId;

-- Physically delete duplicates, keep one row per Name
WITH cte AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY Name ORDER BY EmpId) AS rn
    FROM Employee
)
DELETE FROM cte WHERE rn > 1;
```

`DISTINCT` applies to the entire selected row, not to a single column.

### Q37. Select the first top X records ?

**Answer:** Use `TOP (n)` together with ORDER BY; for paging use `OFFSET ... FETCH`.

```sql
-- Top 3 highest paid
SELECT TOP (3) Name, Salary FROM Employee ORDER BY Salary DESC;

-- Include ties at the cut-off
SELECT TOP (2) WITH TIES Name, Salary FROM Employee ORDER BY Salary DESC;
-- Shiv 9000, Raju 7000, Sukesh 7000

-- Top 10 percent
SELECT TOP (10) PERCENT * FROM Employee ORDER BY Salary DESC;

-- Paging: skip 2, take 2 (SQL Server 2012+)
SELECT Name, Salary FROM Employee
ORDER BY Salary DESC
OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY;
```

Without ORDER BY, TOP returns an arbitrary set of rows.

### Q38. How to handle NULLS ?

**Answer:** NULL means "unknown", so test it with `IS NULL` / `IS NOT NULL` (never `= NULL`) and replace it with `ISNULL` or `COALESCE`; remember NULL in arithmetic or `+` concatenation yields NULL, and aggregates ignore NULLs.

```sql
SELECT * FROM Employee WHERE DeptId IS NULL;   -- correct: Amit
SELECT * FROM Employee WHERE DeptId = NULL;    -- returns nothing (UNKNOWN)

SELECT Name, ISNULL(DeptId, 0) AS DeptId FROM Employee;
SELECT Name, COALESCE(Phone, Mobile, 'N/A') AS Contact FROM Contacts;

SELECT NULLIF(10, 10);                          -- NULL
SELECT Total / NULLIF(Qty, 0) FROM Sales;       -- avoids divide-by-zero
```

| Aspect | ISNULL | COALESCE |
|---|---|---|
| Standard | T-SQL specific | ANSI standard |
| Arguments | Exactly 2 | 2 or more, returns first non-NULL |
| Result data type | Type of the first argument (can truncate) | Highest-precedence type among arguments |
| Result nullability | NOT NULL if replacement is non-null | Treated as nullable |
| Evaluation | Once | Expands to CASE; arguments may be evaluated more than once |

More points: `COUNT(col)` skips NULLs while `COUNT(*)` does not; `NOT IN (subquery)` returns no rows if the subquery contains a NULL (use `NOT EXISTS`); `CONCAT()` treats NULL as an empty string while `+` returns NULL.

### Q39. What is use of wild cards ?

**Answer:** Wildcards are used with the LIKE operator for pattern matching on string columns.

| Wildcard | Meaning | Example | Matches |
|---|---|---|---|
| `%` | Zero or more characters | `'Ra%'` | Raju, Rahul, Ra |
| `_` | Exactly one character | `'R_ju'` | Raju |
| `[ ]` | Any single char in a set/range | `'[RS]%'` | Raju, Shiv |
| `[^ ]` | Any single char not in the set | `'[^RS]%'` | Amit, Priya |

```sql
SELECT * FROM Employee WHERE Name LIKE '%a%';        -- contains 'a'
SELECT * FROM Employee WHERE Name LIKE '[A-M]%';     -- starts with A to M
SELECT * FROM Products WHERE Code LIKE '50[%]%';     -- literal % using brackets
SELECT * FROM Products WHERE Code LIKE '50!%%' ESCAPE '!';
```

Performance: a leading wildcard (`'%abc'`) prevents an index seek and forces a scan; use full-text search for heavy text searching.

### Q40. What is the use of Alias ?

**Answer:** An alias gives a temporary name to a column or table within a query, making output readable and queries shorter; it is required for self joins and derived tables.

```sql
SELECT e.Name          AS EmployeeName,
       e.Salary * 12   AS [Annual Salary],
       d.DeptName      AS Department
FROM Employee AS e
JOIN Department AS d ON e.DeptId = d.DeptId;
```

Note: a column alias defined in SELECT cannot be used in WHERE, GROUP BY or HAVING of the same query (they are logically processed before SELECT), but it can be used in ORDER BY.

### Q41. How to write a case statement ?

**Answer:** CASE is an expression that returns a value based on conditions; it has two forms - simple CASE (compares one expression with values) and searched CASE (evaluates boolean conditions in order).

```sql
-- Searched CASE
SELECT Name, Salary,
       CASE
           WHEN Salary >= 8000 THEN 'High'
           WHEN Salary >= 5000 THEN 'Medium'
           ELSE 'Low'
       END AS SalaryBand
FROM Employee;

-- Simple CASE
SELECT Name,
       CASE DeptId WHEN 1 THEN 'IT' WHEN 2 THEN 'HR' ELSE 'Unknown' END AS Dept
FROM Employee;

-- CASE inside aggregates (conditional count / pivot)
SELECT SUM(CASE WHEN DeptId = 1 THEN 1 ELSE 0 END) AS ITCount,
       SUM(CASE WHEN DeptId = 2 THEN 1 ELSE 0 END) AS HRCount
FROM Employee;

-- CASE in UPDATE
UPDATE Employee
SET Salary = CASE WHEN DeptId = 1 THEN Salary * 1.10 ELSE Salary * 1.05 END;
```

Result of the first query:
```
Name   | Salary | SalaryBand
Shiv   | 9000   | High
Raju   | 7000   | Medium
Sukesh | 7000   | Medium
Priya  | 5000   | Medium
Amit   | 4000   | Low
```

Without ELSE, unmatched rows return NULL. `IIF(cond, a, b)` is shorthand for a two-branch CASE.

### Q42. What is self reference tables ?

**Answer:** A self-referencing table has a foreign key column that points to the primary key of the same table; it models hierarchies such as employee-manager, category-subcategory or comment-reply.

```sql
CREATE TABLE Employee (
    EmpId     INT PRIMARY KEY,
    Name      VARCHAR(50),
    ManagerId INT NULL FOREIGN KEY REFERENCES Employee(EmpId)
);
```

The top of the hierarchy (CEO) has `ManagerId = NULL`. Query such tables with a self join (one level) or a recursive CTE (any depth, see Q57).

### Q43. What is self join ?

**Answer:** A self join joins a table to itself using two different aliases, typically to relate rows within the same table, such as listing each employee with their manager.

```sql
SELECT e.Name AS Employee, m.Name AS Manager
FROM Employee e
LEFT JOIN Employee m ON e.ManagerId = m.EmpId;
```

Result:
```
Employee | Manager
Shiv     | NULL
Raju     | Shiv
Sukesh   | Shiv
Priya    | Sukesh
Amit     | Raju
```

Other uses: employees earning more than their manager (`WHERE e.Salary > m.Salary`), finding pairs of rows with the same value (`a.Email = b.Email AND a.Id < b.Id`).

### Q44. Explain the between clause ?

**Answer:** BETWEEN filters values within a range and is **inclusive** of both boundaries; it works with numbers, dates and strings.

```sql
SELECT * FROM Employee WHERE Salary BETWEEN 5000 AND 7000;
-- same as Salary >= 5000 AND Salary <= 7000  -> Raju, Sukesh, Priya

SELECT * FROM Employee WHERE Salary NOT BETWEEN 5000 AND 7000;  -- Shiv, Amit
```

Pitfalls:
- The lower value must come first; `BETWEEN 7000 AND 5000` returns nothing.
- With DATETIME columns, `BETWEEN '2024-01-01' AND '2024-01-31'` misses rows on Jan 31 after midnight. Prefer a half-open range:

```sql
WHERE OrderDate >= '2024-01-01' AND OrderDate < '2024-02-01'
```

---

[<- Back to Module 5 - SQL Server](README.md)
