# Part 7: Window Functions, RANK, DENSE_RANK and ROW_NUMBER

[<- Module 5 - SQL Server](README.md)

### Q64. What are window functions in SQL ?

**In simple words:** A **window function** does a calculation over a group of rows that are related to the current row. This group is called the **window**, and you define it with `OVER()`. Unlike `GROUP BY`, it does **not** squeeze rows together - every row stays, and each row gets the calculated value.

**Real-life example:** In a class register, you write each student's marks, and next to each name you also write the class total and the student's rank. You still see every student - you just added extra information on each line.

**How it works / key points:**
- Syntax: `function() OVER ( [PARTITION BY ...] [ORDER BY ...] [ROWS/RANGE frame] )`
  - `PARTITION BY` - split rows into groups (optional).
  - `ORDER BY` - the order inside the window.
  - `ROWS/RANGE` **frame** - which rows around the current row to include (for example "from the first row up to this row").
- Categories:
  - **Ranking:** `ROW_NUMBER()`, `RANK()`, `DENSE_RANK()`, `NTILE(n)`
  - **Aggregate:** `SUM()`, `AVG()`, `COUNT()`, `MIN()`, `MAX()` with `OVER()`
  - **Offset / analytic:** `LAG()` (previous row's value), `LEAD()` (next row's value), `FIRST_VALUE()`, `LAST_VALUE()`
- Window functions are calculated in the **SELECT** phase, so you cannot use them directly in `WHERE`. Wrap them in a CTE or derived table and filter outside.

**Query example:**
```sql
SELECT Name, DeptId, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum,       -- 1,2,3... always unique
       RANK()       OVER (ORDER BY Salary DESC) AS Rnk,          -- ties share rank, gaps after
       DENSE_RANK() OVER (ORDER BY Salary DESC) AS DenseRnk,     -- ties share rank, no gaps
       SUM(Salary)  OVER ()                     AS CompanyTotal, -- empty OVER() = all rows
       LAG(Salary)  OVER (ORDER BY Salary DESC) AS PrevSalary    -- value from the previous row
FROM Employee;
```

Result:
```
Name   | DeptId | Salary | RowNum | Rnk | DenseRnk | CompanyTotal | PrevSalary
Shiv   | 1      | 9000   | 1      | 1   | 1        | 32000        | NULL
Raju   | 1      | 7000   | 2      | 2   | 2        | 32000        | 9000
Sukesh | 2      | 7000   | 3      | 2   | 2        | 32000        | 7000
Priya  | 2      | 5000   | 4      | 4   | 3        | 32000        | 7000
Amit   | NULL   | 4000   | 5      | 5   | 4        | 32000        | 5000
```
(Raju/Sukesh order for ROW_NUMBER is arbitrary on ties unless you add a tie-breaker such as `EmpId`.)

Running total example:
```sql
SELECT OrderDate, Amount,
       SUM(Amount) OVER (ORDER BY OrderDate
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)  -- from first row up to this row
         AS RunningTotal
FROM Orders;
```

**Say this in the interview:** "Window functions calculate a value over a set of related rows defined by OVER, but they keep every detail row, unlike GROUP BY. There are ranking functions like ROW_NUMBER, RANK and DENSE_RANK, aggregates like SUM with OVER, and offset functions like LAG and LEAD. They are great for rankings, running totals and comparing a row with the previous one."

**Common mistake:** Writing `WHERE ROW_NUMBER() OVER (...) = 1`. This fails. Put the window function in a CTE first, then filter.

### Q65. What does partition clause in window function ?

**In simple words:** `PARTITION BY` splits the rows into groups called **partitions**. The window function is calculated separately inside each group and **restarts** for each new group. For example, you can number or rank employees inside each department.

**Real-life example:** A school ranks students **section-wise**. Section A has its own 1st, 2nd, 3rd. Section B starts again from 1st. Each section is one partition.

**How it works / key points:**
- Without `PARTITION BY`, the whole result set is **one** partition.
- Rows with NULL in the partition column form **their own** partition (Amit below).
- You can use different `PARTITION BY` columns for different window functions in the same query.

**Query example:**
```sql
SELECT Name, DeptId, Salary,
       ROW_NUMBER() OVER (PARTITION BY DeptId ORDER BY Salary DESC) AS RankInDept, -- restarts at 1 per dept
       SUM(Salary)  OVER (PARTITION BY DeptId)                      AS DeptTotal,  -- total of this dept
       AVG(Salary)  OVER (PARTITION BY DeptId)                      AS DeptAvg     -- average of this dept
FROM Employee;
```

Result:
```
Name   | DeptId | Salary | RankInDept | DeptTotal | DeptAvg
Amit   | NULL   | 4000   | 1          | 4000      | 4000
Shiv   | 1      | 9000   | 1          | 16000     | 8000
Raju   | 1      | 7000   | 2          | 16000     | 8000
Sukesh | 2      | 7000   | 1          | 12000     | 6000
Priya  | 2      | 5000   | 2          | 12000     | 6000
```

**Say this in the interview:** "PARTITION BY divides the rows into groups, and the window function is calculated independently for each group, restarting every time. For example, ROW_NUMBER with PARTITION BY DeptId ranks employees within each department. Without PARTITION BY, the whole result is one group."

### Q66. So is window function partition similar to group by ?

**In simple words:** They are similar because both split rows into groups for calculations. But `GROUP BY` **collapses** each group into one output row. `PARTITION BY` **keeps every detail row** and adds the group result to each of them.

**Real-life example:** `GROUP BY` is a summary report: "IT department total = 16000" - one line per department. `PARTITION BY` is the full staff list, where each employee's line also shows "my department total = 16000".

| Aspect | GROUP BY | PARTITION BY (window) |
|---|---|---|
| Output rows | One per group | Same number as input rows |
| Detail columns in SELECT | Only grouped / aggregated columns | Any column |
| Functions | Aggregates | Aggregates, ranking, LAG/LEAD, etc. |
| Ordering inside group | Not applicable | `ORDER BY` inside the window |
| Filtering on result | HAVING | Wrap in CTE / subquery, then WHERE |
| Multiple groupings in one query | One GROUP BY per query | Different PARTITION BY per column |

**Query example:**
```sql
-- GROUP BY: 3 rows (one per department, including NULL)
SELECT DeptId, SUM(Salary) AS DeptTotal FROM Employee GROUP BY DeptId;

-- PARTITION BY: 5 rows, each with its department total
SELECT Name, DeptId, Salary,
       SUM(Salary) OVER (PARTITION BY DeptId) AS DeptTotal  -- every employee row is kept
FROM Employee;
```

**Say this in the interview:** "Both split data into groups, but GROUP BY returns one row per group, while PARTITION BY keeps all the detail rows and attaches the group value to each one. So with PARTITION BY I can show the employee name and the department total in the same row without a join."

### Q67. What is difference between Rank vs Dense_Rank ?

**In simple words:** Both give **tied** rows (same value) the same rank. `RANK()` leaves **gaps** after a tie (1, 2, 2, 4). `DENSE_RANK()` does **not** leave gaps (1, 2, 2, 3). `ROW_NUMBER()` always gives a unique number (1, 2, 3, 4), even for ties.

**Real-life example:** In an Olympic race, two runners share silver. With `RANK`, the next runner gets 4th place (no bronze) - like sports. With `DENSE_RANK`, the next runner gets 3rd. With `ROW_NUMBER`, it is like seat numbers - everyone gets a different one.

**Query example:**
```sql
SELECT Name, Salary,
       ROW_NUMBER() OVER (ORDER BY Salary DESC, EmpId) AS RowNum,   -- EmpId breaks the tie
       RANK()       OVER (ORDER BY Salary DESC)        AS Rnk,
       DENSE_RANK() OVER (ORDER BY Salary DESC)        AS DenseRnk
FROM Employee;
```

Result:
```
Name   | Salary | RowNum | Rnk | DenseRnk
Shiv   | 9000   | 1      | 1   | 1
Raju   | 7000   | 2      | 2   | 2
Sukesh | 7000   | 3      | 2   | 2
Priya  | 5000   | 4      | 4   | 3     <- RANK skips 3, DENSE_RANK does not
Amit   | 4000   | 5      | 5   | 4
```

| Function | Ties | Gaps after ties | Typical use |
|---|---|---|---|
| ROW_NUMBER | Different numbers (arbitrary unless tie-breaker) | N/A | Paging, deleting duplicates, pick exactly one row per group |
| RANK | Same rank | Yes | Competition ranking (1st, 2nd, 2nd, 4th) |
| DENSE_RANK | Same rank | No | Nth highest salary, top N distinct values |

**Say this in the interview:** "RANK and DENSE_RANK both give the same rank to ties. RANK skips numbers after a tie, like 1, 2, 2, 4, while DENSE_RANK does not, like 1, 2, 2, 3. ROW_NUMBER always gives a unique number. I use DENSE_RANK for Nth highest salary and ROW_NUMBER for removing duplicates."

**Tip:** Add a tie-breaker column (like `EmpId`) to `ROW_NUMBER`'s `ORDER BY` so the result is the same every time.

---

[<- Back to Module 5 - SQL Server](README.md)
