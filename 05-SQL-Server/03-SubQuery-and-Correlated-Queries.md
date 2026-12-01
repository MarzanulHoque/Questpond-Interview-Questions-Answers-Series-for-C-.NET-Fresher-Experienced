# Part 3: SubQuery and Correlated Queries

[<- Module 5 - SQL Server](README.md)

### Q45. Explain SubQuery?

**In simple words:** A **subquery** is a query written inside another query. The inner query runs first and gives its answer to the outer query. People also call it an **inner query**.

**Real-life example:** Your teacher says, "Stand up if your marks are above the class average." First you need the class average (inner question). Then you compare your marks with it (outer question).

**How it works / key points:**
- The subquery sits inside brackets `( )`.
- You can put it in `WHERE`, `FROM`, `SELECT` or `HAVING`.
- Types of subquery:
  - **Scalar subquery** - returns one single value (one row, one column).
  - **Multi-row subquery** - returns many values; used with `IN`, `ANY`, `ALL`, `EXISTS`.
  - **Table / derived table** - a subquery in `FROM` that acts like a temporary table.
  - **Correlated subquery** - uses a column from the outer query (see Q47).

**Query example:**
```sql
-- Employees earning more than the average (avg = 6400)
SELECT Name, Salary
FROM Employee
WHERE Salary > (SELECT AVG(Salary) FROM Employee);  -- inner query returns one value: 6400
-- Shiv 9000, Raju 7000, Sukesh 7000

-- Subquery in FROM (derived table)
SELECT t.DeptId, t.Total
FROM (SELECT DeptId, SUM(Salary) AS Total FROM Employee GROUP BY DeptId) t  -- "t" is a temporary result we can query
WHERE t.Total > 10000;

-- Scalar subquery in SELECT
SELECT Name, (SELECT MAX(Salary) FROM Employee) AS MaxSalary  -- same max value shown on every row
FROM Employee;
```

**Say this in the interview:** "A subquery is a query inside another query. The inner query produces a value or a set of rows, and the outer query uses it in WHERE, FROM, SELECT or HAVING. There are scalar, multi-row, derived-table and correlated subqueries."

**Tip:** A derived table in `FROM` must always have an alias, like `t` above, or SQL Server gives an error.

### Q46. Can inner Subquery return multiple results?

**In simple words:** Yes. But then the outer query must use an operator that can handle many values, like `IN`, `NOT IN`, `EXISTS`, `ANY` or `ALL`.

**Real-life example:** If you ask "Is your name equal to the names of the class?" it makes no sense - one name cannot equal many names. But "Is your name **in** the class list?" works fine.

**How it works / key points:**
- `=`, `>`, `<` compare with **one** value only. If the subquery returns more than one row, SQL Server raises **error 512** ("Subquery returned more than 1 value").
- `IN` - true if the value matches any value in the list.
- `> ALL` - bigger than **every** value in the list (bigger than the maximum).
- `> ANY` - bigger than **at least one** value in the list (bigger than the minimum).
- `EXISTS` - true if the subquery returns at least one row.

**Query example:**
```sql
-- Error when the subquery returns more than one row
SELECT * FROM Employee WHERE DeptId = (SELECT DeptId FROM Department);  -- 3 rows -> error 512

-- Correct
SELECT * FROM Employee
WHERE DeptId IN (SELECT DeptId FROM Department WHERE DeptName IN ('IT','HR'));  -- IN accepts many values

SELECT * FROM Employee
WHERE Salary > ALL (SELECT Salary FROM Employee WHERE DeptId = 2);  -- > 7000 -> Shiv

SELECT * FROM Employee
WHERE Salary > ANY (SELECT Salary FROM Employee WHERE DeptId = 2);  -- > 5000
```

**Say this in the interview:** "Yes, a subquery can return many rows, but then I must use a multi-row operator like IN, EXISTS, ANY or ALL. If I use = or > with a multi-row subquery, SQL Server throws error 512."

**Common mistake:** `NOT IN` returns **no rows at all** if the subquery result contains a NULL. Use `NOT EXISTS` instead.

### Q47. What is Co-related Query?

**In simple words:** A **correlated subquery** is a subquery that uses a column from the outer query. Because of this, it runs (logically) **once for every row** of the outer query, not just once.

**Real-life example:** A teacher checks each student one by one: "Is this student's mark above the average of **his own** section?" For every student, she must calculate the average of that student's section again.

**How it works / key points:**
- The inner query refers to the outer table's alias (for example `e1.DeptId`).
- It cannot run on its own, because it needs the value from the outer row.
- `EXISTS` is the most common correlated pattern.
- The **optimizer** (the part of SQL Server that decides how to run a query) often rewrites correlated subqueries into joins, so the real cost depends on the **execution plan**.

**Query example:**
```sql
-- Employees earning more than the average of their own department
SELECT e1.Name, e1.DeptId, e1.Salary
FROM Employee e1
WHERE e1.Salary > (SELECT AVG(e2.Salary)
                   FROM Employee e2
                   WHERE e2.DeptId = e1.DeptId);   -- references the outer row
```

Result:
```
Name   | DeptId | Salary
Shiv   | 1      | 9000     (IT avg = 8000)
Sukesh | 2      | 7000     (HR avg = 6000)
```

```sql
-- EXISTS is the most common correlated pattern
SELECT d.DeptName FROM Department d
WHERE EXISTS (SELECT 1 FROM Employee e WHERE e.DeptId = d.DeptId);  -- departments that have at least one employee
```

| Aspect | Simple subquery | Correlated subquery |
|---|---|---|
| Depends on outer query | No | Yes, uses an outer column |
| Logical execution | Once | Once per outer row |
| Can run standalone | Yes | No |

**Say this in the interview:** "A correlated subquery is a subquery that references a column of the outer query, so logically it runs once for each outer row. A common example is finding employees who earn more than their own department's average, or using EXISTS. The optimizer often turns it into a join, so I always check the execution plan."

### Q48. Differentiate between Joins and SubQuery?

**In simple words:** A **join** puts columns from two or more tables side by side in one result. A **subquery** uses the answer of one query as input for another query, usually for filtering.

**Real-life example:** A join is like stapling the student list and the marks sheet together so you see both. A subquery is like first finding "who passed" on the marks sheet, and then just using that list to pick names.

**How it works / key points:**
- Use a **join** when you need columns from more than one table in the output.
- Use a **subquery** when you only need to filter or check if something exists.
- A join on a **one-to-many** relationship (one department, many employees) can repeat rows. `IN` / `EXISTS` never repeat rows.

| Aspect | Join | Subquery |
|---|---|---|
| Purpose | Combine columns from many tables | Use one query's result inside another |
| Output columns | From all joined tables | Only from the outer query's tables |
| Readability | Better when output needs many tables | Better for step-by-step logic and existence checks |
| Performance | Usually well optimized | Often turned into a join; correlated ones can be slower |
| Row multiplication | Can repeat rows (one-to-many) | `IN`/`EXISTS` never repeat rows |

**Query example:**
```sql
-- Join: department name needed in the output
SELECT e.Name, d.DeptName
FROM Employee e JOIN Department d ON e.DeptId = d.DeptId;  -- columns from both tables

-- Subquery: only filtering, no Department columns needed
SELECT Name FROM Employee
WHERE DeptId IN (SELECT DeptId FROM Department WHERE DeptName = 'IT');  -- Department only used to filter
```

**Say this in the interview:** "A join combines columns from several tables into one result set. A subquery uses the result of one query to filter or calculate something in another query. I use a join when I need columns from both tables, and a subquery or EXISTS when I only need to filter."

### Q49. Performance Joins vs SubQuery?

**In simple words:** In modern SQL Server, a join and a normal (non-correlated) subquery that do the same job usually run at the same speed. The **optimizer** often makes the same plan for both. Joins are generally preferred. Correlated subqueries can be slower if the optimizer cannot turn them into a join.

**Real-life example:** Two people give you different directions to the same shop. A good GPS (the optimizer) often picks the same road for both.

**How it works / key points:**
- Do not trust rules of thumb. Compare the **actual execution plans** and the output of `SET STATISTICS IO, TIME ON` (shows reads and time).
- `EXISTS` / `NOT EXISTS` are fast for "does it exist?" checks. They stop at the first match. Internally this is called a **semi-join** / **anti-semi-join**.
- A join on a one-to-many relationship can repeat rows and then need `DISTINCT`. An `EXISTS` subquery avoids that cost.
- A **scalar correlated subquery** in the `SELECT` list may run once per row. If it is slow, rewrite it with a join, `APPLY` or window functions.
- `NOT IN` on a column that allows NULL is both a wrong-result trap and a performance trap. Use `NOT EXISTS`.

**Query example:**
```sql
SET STATISTICS IO, TIME ON;  -- show logical reads and CPU time in the Messages tab

-- Version 1: join
SELECT e.Name FROM Employee e
JOIN Department d ON e.DeptId = d.DeptId WHERE d.DeptName = 'IT';

-- Version 2: EXISTS subquery (same result)
SELECT e.Name FROM Employee e
WHERE EXISTS (SELECT 1 FROM Department d
              WHERE d.DeptId = e.DeptId AND d.DeptName = 'IT');
```

**Say this in the interview:** "In SQL Server, the optimizer usually creates the same plan for an equivalent join and non-correlated subquery, so performance is often the same. I prefer joins in general, use EXISTS for existence checks, and avoid NOT IN on nullable columns. To be sure, I compare execution plans and STATISTICS IO."

---

[<- Back to Module 5 - SQL Server](README.md)
