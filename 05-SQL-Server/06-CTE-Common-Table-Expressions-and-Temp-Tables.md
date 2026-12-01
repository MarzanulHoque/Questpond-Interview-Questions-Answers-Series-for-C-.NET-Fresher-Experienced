# Part 6: CTE (Common Table Expressions) and Temp Tables

[<- Module 5 - SQL Server](README.md)

### Q54. What is CTE ?

**In simple words:** A **CTE (Common Table Expression)** is a temporary result with a name. You create it with the `WITH` keyword. It lives only for the **one statement** written right after it. It makes long queries easier to read, and it supports **recursion** (a query that calls itself).

**Real-life example:** While cooking, you first chop vegetables into a bowl and call it "chopped veg". You use that bowl in the next step, then wash it. The bowl is the CTE - a named helper that exists only for that one dish.

**How it works / key points:**
- Syntax: `WITH cte_name (optional columns) AS ( query ) statement;`
- The statement **before** `WITH` must end with a semicolon. That is why people often write `;WITH`.
- You can chain many CTEs with commas, and a later CTE can use an earlier one.
- It is **not stored** or **materialized** (not saved as real data). SQL Server expands it inline, like a view.

**Query example:**
```sql
WITH HighEarners AS (            -- name the temporary result
    SELECT Name, Salary, DeptId
    FROM Employee
    WHERE Salary > 6000
)
SELECT h.Name, d.DeptName        -- use it like a normal table
FROM HighEarners h
JOIN Department d ON h.DeptId = d.DeptId;
```

**Say this in the interview:** "A CTE is a named temporary result set defined with the WITH clause. It exists only for the next single statement and is not stored anywhere - SQL Server expands it like a view. I use it to make complex queries readable and for recursive queries."

### Q55. Can we execute CTE multiple times ?

**In simple words:** No. A CTE belongs only to the one statement right after it. Once that statement runs, the CTE is gone. But **inside** that one statement, you can use it many times (for example, join it to itself).

**Real-life example:** A one-time visitor pass works only for today's visit. You can walk into many rooms during that visit, but tomorrow the pass is useless.

**How it works / key points:**
- Each reference to the CTE **re-runs** its query. The result is **not cached** (not saved for reuse).
- If you need the result in many statements, use a **temp table** or **table variable**.

**Query example:**
```sql
WITH DeptTotals AS (
    SELECT DeptId, SUM(Salary) AS Total FROM Employee GROUP BY DeptId
)
SELECT * FROM DeptTotals;      -- works

SELECT * FROM DeptTotals;      -- Error: Invalid object name 'DeptTotals'  (CTE already gone)
```

```sql
-- Referenced twice within the same statement: allowed
WITH DeptTotals AS (
    SELECT DeptId, SUM(Salary) AS Total FROM Employee GROUP BY DeptId
)
SELECT a.DeptId, a.Total
FROM DeptTotals a                                      -- 1st use
WHERE a.Total = (SELECT MAX(Total) FROM DeptTotals);   -- 2nd use, same statement
```

**Say this in the interview:** "No. A CTE is scoped to the single statement that follows it, so a second statement cannot see it. Inside that one statement I can reference it many times, but each reference re-runs the query. If I need the data across statements, I use a temp table."

### Q56. What is use of CTE ?

**In simple words:** CTEs break a complex query into small, named, readable steps. They also allow recursive queries for **hierarchies** (tree-like data), let you use a result many times in one statement, and make delete/update with window functions easy.

**Real-life example:** Instead of one long paragraph of directions, you write: "Step 1: go to the bus stop. Step 2: take bus 10. Step 3: get off at the market." Each step has a name and is easy to follow.

**Common uses:**
1. **Readability** - replace nested subqueries / derived tables with named steps.
2. **Recursion** - org charts, category trees, bill of materials, date series (Q57).
3. **Window function filtering** - you cannot use `ROW_NUMBER()` in WHERE directly, so compute it in a CTE then filter.
4. **Delete duplicates** - `DELETE FROM cte WHERE rn > 1` (Q71).
5. **Paging** - ROW_NUMBER based pagination (showing page 1, page 2, ...).
6. **Replacing views** used only in one query.

**Query example:**
```sql
-- Window function filtering: top earner per department
WITH r AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY DeptId ORDER BY Salary DESC) AS rn  -- 1 = top earner in dept
    FROM Employee
)
SELECT Name, DeptId, Salary FROM r WHERE rn = 1;   -- now we can filter on rn
```

**Say this in the interview:** "I use CTEs mainly for readability, for recursive queries like org charts, for filtering on window functions like ROW_NUMBER, for deleting duplicates, and for paging. It replaces messy nested subqueries with clear named steps."

### Q57. How to write a recursive CTE ?

**In simple words:** A **recursive CTE** has two parts joined with `UNION ALL`:
- an **anchor member** - the starting rows,
- a **recursive member** - a query that refers to the CTE itself.

SQL Server keeps running the recursive part until it returns no new rows.

**Real-life example:** Finding everyone in a family tree. Start with the grandfather (anchor). Then find his children, then their children, and so on (recursive step), until nobody is left.

**Structure:**
```sql
WITH cte AS (
    -- Anchor member
    SELECT ...
    UNION ALL
    -- Recursive member (references cte)
    SELECT ... FROM table JOIN cte ON ...
)
SELECT * FROM cte;
```

**Query example - Employee-manager hierarchy:**
```sql
WITH OrgChart AS (
    -- Anchor: the top-level manager (CEO)
    SELECT EmpId, Name, ManagerId, 0 AS Level,
           CAST(Name AS VARCHAR(500)) AS Path
    FROM Employee
    WHERE ManagerId IS NULL                       -- start from the person with no manager

    UNION ALL

    -- Recursive: employees reporting to the previous level
    SELECT e.EmpId, e.Name, e.ManagerId, o.Level + 1,
           CAST(o.Path + ' > ' + e.Name AS VARCHAR(500))
    FROM Employee e
    INNER JOIN OrgChart o ON e.ManagerId = o.EmpId  -- CTE refers to itself
)
SELECT EmpId, Name, ManagerId, Level, Path
FROM OrgChart
ORDER BY Path
OPTION (MAXRECURSION 100);                        -- safety limit on levels
```

Result:
```
EmpId | Name   | ManagerId | Level | Path
1     | Shiv   | NULL      | 0     | Shiv
2     | Raju   | 1         | 1     | Shiv > Raju
5     | Amit   | 2         | 2     | Shiv > Raju > Amit
3     | Sukesh | 1         | 1     | Shiv > Sukesh
4     | Priya  | 3         | 2     | Shiv > Sukesh > Priya
```

**Key points:**
- Default recursion limit is **100** levels; change with `OPTION (MAXRECURSION n)` (0 = unlimited, max 32767).
- Anchor and recursive columns must have matching data types (hence the `CAST` on Path).
- Circular references (A manages B, B manages A) cause infinite recursion until the limit error; guard with the limit or a path check.

**Say this in the interview:** "A recursive CTE has an anchor query that gives the starting rows, then UNION ALL, then a recursive query that joins the table back to the CTE. SQL Server repeats it until no new rows come back. The default limit is 100 levels, and I can change it with OPTION MAXRECURSION."

**Common mistake:** Different data types in anchor and recursive parts (for example a growing string). Use `CAST` to the same type and size in both.

### Q58. Can we see some real world examples of CTE ?

**In simple words:** Yes. Real projects use CTEs for hierarchies (org chart, category tree), finding all people under a manager, generating date or number lists, top-N per group, running totals, and deleting duplicates.

**Real-life example:** An HR system asks "show everyone under this manager, at any level". A shop website shows "Electronics > Mobiles > Android" at the top of the page. Both are built with recursive CTEs.

**1. All subordinates (direct and indirect) of a given manager**
```sql
DECLARE @MgrId INT = 1;
WITH Subordinates AS (
    SELECT EmpId, Name, ManagerId FROM Employee WHERE ManagerId = @MgrId   -- direct reports
    UNION ALL
    SELECT e.EmpId, e.Name, e.ManagerId
    FROM Employee e JOIN Subordinates s ON e.ManagerId = s.EmpId           -- their reports, and so on
)
SELECT * FROM Subordinates;     -- Raju, Sukesh, Priya, Amit
```

**2. Generate a date series (e.g. to fill missing days in a report)**
```sql
WITH Dates AS (
    SELECT CAST('2024-01-01' AS DATE) AS Dt                       -- first day
    UNION ALL
    SELECT DATEADD(DAY, 1, Dt) FROM Dates WHERE Dt < '2024-01-31' -- add one day until month end
)
SELECT d.Dt, ISNULL(SUM(o.Amount), 0) AS DailySales               -- days with no orders show 0
FROM Dates d
LEFT JOIN Orders o ON CAST(o.OrderDate AS DATE) = d.Dt
GROUP BY d.Dt;
```

**3. Category breadcrumb (Electronics > Mobiles > Android)**
```sql
WITH Crumbs AS (
    SELECT CategoryId, ParentId, CAST(Name AS NVARCHAR(400)) AS Breadcrumb
    FROM Category WHERE ParentId IS NULL                           -- top categories
    UNION ALL
    SELECT c.CategoryId, c.ParentId, CAST(cr.Breadcrumb + N' > ' + c.Name AS NVARCHAR(400))
    FROM Category c JOIN Crumbs cr ON c.ParentId = cr.CategoryId   -- add child names to the path
)
SELECT * FROM Crumbs;
```

**4. Multiple chained CTEs for a report**
```sql
WITH DeptSalary AS (
    SELECT DeptId, SUM(Salary) AS Total FROM Employee GROUP BY DeptId
),
CompanyTotal AS (
    SELECT SUM(Total) AS GrandTotal FROM DeptSalary               -- uses the CTE above
)
SELECT d.DeptId, d.Total,
       CAST(d.Total * 100.0 / c.GrandTotal AS DECIMAL(5,2)) AS PctOfCompany
FROM DeptSalary d CROSS JOIN CompanyTotal c;
```

**Say this in the interview:** "In real projects I have used CTEs to get all subordinates of a manager, to build category breadcrumbs, to generate a date series so reports show days with zero sales, and to chain steps in a report, like department totals and then their percentage of the company total."

### Q59. Can we perform insert updates on CTE?

**In simple words:** Yes. You can run INSERT, UPDATE and DELETE through a CTE. The rules are the same as for an **updatable view**: the change must touch only **one base table**, and the CTE must not contain aggregates, GROUP BY, DISTINCT, TOP with certain constructs, or UNION for the columns being changed. A **recursive** CTE cannot be the target.

**Real-life example:** A CTE is like a window into a room. If you reach through the window and move a chair, the chair really moves in the room.

**How it works / key points:**
- **Base table** - the real table underneath the CTE.
- A CTE that joins two tables can be updated only if the UPDATE changes columns of a single base table.

**Query example:**
```sql
-- UPDATE through a CTE
WITH ITStaff AS (
    SELECT EmpId, Salary FROM Employee WHERE DeptId = 1
)
UPDATE ITStaff SET Salary = Salary * 1.10;   -- 10% raise for IT, in Employee table

-- DELETE through a CTE (very common for duplicates)
WITH LowPaid AS (
    SELECT * FROM Employee WHERE Salary < 4500
)
DELETE FROM LowPaid;                          -- removes rows from Employee

-- INSERT through a CTE
WITH EmpCte AS (SELECT Name, Salary, DeptId FROM Employee)
INSERT INTO EmpCte (Name, Salary, DeptId) VALUES ('Kiran', 6500, 3);  -- new row goes into Employee
```

**Say this in the interview:** "Yes, I can insert, update and delete through a CTE, following the same rules as an updatable view - the change must affect only one base table, and no aggregates, GROUP BY or DISTINCT on the changed columns. Recursive CTEs cannot be updated. The most common use is deleting duplicates with ROW_NUMBER."

### Q60. Does is update the tables physically ?

**In simple words:** Yes. A CTE is **not a copy** of the data. It is just a named query. So any INSERT, UPDATE or DELETE on a CTE directly changes the rows in the real table underneath.

**Real-life example:** A CTE is like a nickname. If you say "give Raju a gift" or "give the IT guy a gift", the same real person gets the gift.

**Query example:**
```sql
WITH ITStaff AS (SELECT EmpId, Salary FROM Employee WHERE DeptId = 1)
UPDATE ITStaff SET Salary = Salary + 500;     -- update through the CTE

SELECT Name, Salary FROM Employee WHERE DeptId = 1;
-- Shiv 9500, Raju 7500  -> the base table has changed
```

**Say this in the interview:** "Yes. A CTE is only a named query expanded inline, not a copy of the data, so modifying it changes the base table physically. This is different from a temp table or table variable, where changes affect only the temporary copy."

### Q61. What are temporary tables?

**In simple words:** **Temporary tables** are real tables created in the **tempdb** database (a system database for temporary work). They hold in-between results.
- **Local temp table** (`#name`) - only your session/scope can see it. It is dropped automatically when the session or the creating procedure ends.
- **Global temp table** (`##name`) - all sessions can see it.

**Real-life example:** A local temp table is like a rough notebook on your own desk - only you use it and you throw it away when you leave. A global temp table is a whiteboard in the corridor - everyone can see it.

**How it works / key points:**
- A **session** is one connection to SQL Server (for example, one query window).
- You can add indexes to temp tables and use them in many statements.
- A **table variable** (`@t`) is another temporary option, best for small row counts.

**Query example:**
```sql
-- Local temp table
CREATE TABLE #HighEarners (EmpId INT PRIMARY KEY, Name VARCHAR(50), Salary DECIMAL(10,2));

INSERT INTO #HighEarners
SELECT EmpId, Name, Salary FROM Employee WHERE Salary > 6000;

CREATE INDEX IX_HE_Salary ON #HighEarners(Salary);   -- indexes allowed

SELECT * FROM #HighEarners;
SELECT COUNT(*) FROM #HighEarners;                   -- usable in many statements

DROP TABLE IF EXISTS #HighEarners;                   -- SQL Server 2016+

-- Quick creation with SELECT INTO
SELECT * INTO #ITStaff FROM Employee WHERE DeptId = 1;   -- creates and fills in one step

-- Table variable (another temporary option)
DECLARE @Emp TABLE (EmpId INT PRIMARY KEY, Name VARCHAR(50));
INSERT INTO @Emp SELECT EmpId, Name FROM Employee;
```

| Feature | Local temp `#t` | Global temp `##t` | Table variable `@t` |
|---|---|---|---|
| Stored in | tempdb | tempdb | tempdb (not purely in memory) |
| Who can see it | Current session (and nested procs) | All sessions | Current batch/procedure only |
| Dropped | End of session / creating proc | When creating session ends and no one uses it | End of batch |
| Statistics | Yes | Yes | No column statistics (row estimate traditionally 1; improved by deferred compilation in SQL Server 2019) |
| Indexes | Any, created anytime | Any | Inline PRIMARY KEY/UNIQUE/INDEX only (2014+) |
| Transaction rollback | Data rolled back | Data rolled back | Not affected by ROLLBACK |
| Recompiles | Can cause recompiles | Can cause recompiles | Fewer recompiles |
| Best for | Large in-between data, many steps | Sharing data across sessions (rare) | Small row counts |

**Say this in the interview:** "Temp tables are real tables in tempdb for holding intermediate results. A local temp table with one hash is visible only to my session and is dropped automatically; a global temp table with two hashes is visible to all sessions. They support indexes and statistics, so they are good for large intermediate data. For small data I can use a table variable."

**Common mistake:** Thinking table variables live only in memory. They are also stored in tempdb.

### Q62. Temp tables vs CTE

**In simple words:** A **CTE** is a named query that lives for one statement and stores nothing. A **temp table** is a real table in tempdb that holds the data, can have indexes and statistics, and can be reused in many statements in the session.

**Real-life example:** A CTE is like a recipe step you say out loud - it is gone once you finish that dish. A temp table is like food you cooked and put in the fridge - you can use it again in many meals.

| Aspect | CTE | Temp table (#t) |
|---|---|---|
| Storage | Not stored; expanded inline into the query | Physically stored in tempdb |
| Scope / lifetime | Only the single statement after WITH | Session or procedure, until dropped |
| Reuse | Only within one statement; re-runs for each reference | Many statements, calculated once |
| Indexes | No | Yes |
| Statistics | Uses base table statistics | Has its own statistics |
| Recursion | Supported | Not directly (use loops) |
| Modifying data | Changes the base table | Changes only the temp copy |
| Readability | Excellent for step-wise logic | More code (create/insert/drop) |
| Typical use | Readable queries, recursion, dedupe | Large in-between results, multi-step processing, ETL |

**Say this in the interview:** "A CTE is just a named query for one statement - nothing is stored and it re-runs each time I reference it. A temp table physically stores the data in tempdb, can be indexed, has its own statistics and lasts for the session. I use CTEs for readability and recursion, and temp tables for large results reused across steps."

### Q63. Performance CTE vs Temp

**In simple words:** Neither is always faster. A CTE has no cost of saving data, so it is ideal for a one-time, readable query. A temp table is usually faster when the in-between result is **large**, **reused many times**, or needs **indexes and statistics**.

**Real-life example:** If you need a phone number once, you just look it up (CTE). If you need to call it 20 times today, you write it on a sticky note (temp table) instead of searching 20 times.

**How it works / key points:**
- **Materialization** - actually saving the result as data. Temp tables do it; CTEs do not.
- **Cardinality estimate** - the optimizer's guess of how many rows a step returns. Bad guesses lead to slow plans.
- **CTE is better when:**
  - The result is used once in one statement.
  - The data set is small or the optimizer can push filters into the base tables.
  - You want recursion or simple readability.
- **Temp table is better when:**
  - The same intermediate result is referenced many times (a CTE re-runs its query for every reference).
  - The intermediate result is large and needs an index for later joins.
  - Complex queries produce bad cardinality estimates; materializing into a temp table gives the optimizer real statistics.
  - You process data in multiple steps or need to debug intermediate results.
- **Costs of temp tables:** writing to tempdb (I/O), possible recompilation, tempdb contention under heavy concurrency (many users fighting for tempdb).
- Always measure with `SET STATISTICS IO, TIME ON` and actual execution plans.

**Query example:**
```sql
-- CTE referenced 3 times = the aggregate query runs 3 times
WITH Agg AS (SELECT CustomerId, SUM(Amount) AS Total FROM BigOrders GROUP BY CustomerId)
SELECT * FROM Agg a
WHERE a.Total > (SELECT AVG(Total) FROM Agg)
  AND a.Total < (SELECT MAX(Total) FROM Agg);

-- Temp table: aggregate computed once, indexed, reused
SELECT CustomerId, SUM(Amount) AS Total INTO #Agg FROM BigOrders GROUP BY CustomerId;  -- run once
CREATE CLUSTERED INDEX CX ON #Agg(Total);                                             -- add an index
SELECT * FROM #Agg a
WHERE a.Total > (SELECT AVG(Total) FROM #Agg)
  AND a.Total < (SELECT MAX(Total) FROM #Agg);
```

**Say this in the interview:** "It depends. A CTE is best for a single-use, readable query because there is no cost of storing data. A temp table wins when the intermediate result is large, used many times, or needs indexes and real statistics. I always measure with STATISTICS IO and the execution plan before deciding."

---

[<- Back to Module 5 - SQL Server](README.md)
