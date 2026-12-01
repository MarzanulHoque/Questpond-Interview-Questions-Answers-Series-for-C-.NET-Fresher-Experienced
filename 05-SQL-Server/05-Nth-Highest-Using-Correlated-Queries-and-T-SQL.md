# Part 5: Nth Highest Using Correlated Queries and T-SQL

[<- Module 5 - SQL Server](README.md)

### Q51. Select the top nth highest salary using correlated Queries?

**In simple words:** For each salary, count how many **different** salaries are bigger than it. The Nth highest salary is the one that has exactly **N-1** different salaries above it.

**Real-life example:** In a class, the 3rd topper is the student who has exactly 2 different higher marks above him. Count the people above you, and you know your position.

**How it works / key points:**
- The outer query (`e1`) picks one salary at a time.
- The inner **correlated** query (`e2`) counts distinct salaries greater than that one.
- If the count equals N-1, that salary is the answer.
- It works on **any SQL database** - no window functions needed.
- `DISTINCT` inside `COUNT` is essential. Without it, tied salaries are counted twice and the answer is wrong.
- It is **O(n^2)** (slow: for every row, the inner query scans the table again), so it is slow on large tables.

**Query example:**
```sql
DECLARE @N INT = 3;

SELECT DISTINCT e1.Salary
FROM Employee e1
WHERE (@N - 1) = (SELECT COUNT(DISTINCT e2.Salary)   -- how many different salaries are higher?
                  FROM Employee e2
                  WHERE e2.Salary > e1.Salary);      -- e1 comes from the outer row
-- 5000
```

How it evaluates for each outer row:
```
e1.Salary | distinct salaries greater | equals N-1 (2)?
9000      | 0                         | no
7000      | 1 (9000)                  | no
5000      | 2 (9000, 7000)            | yes -> 5000
4000      | 3                         | no
```

**Say this in the interview:** "With a correlated query, for every salary I count how many distinct salaries are greater than it. The Nth highest is the salary with exactly N-1 distinct salaries above it. It works on any database, but it is O(n squared), so I would not use it on big tables."

**Common mistake:** Writing `COUNT(e2.Salary)` without `DISTINCT`. With the tie at 7000, the count becomes wrong.

### Q52. Select top nth using using TSQL

**In simple words:** **T-SQL** is Microsoft's own version of SQL. In T-SQL you can find the Nth highest with `TOP` (nested TOP / `TOP ... WITH TIES`), `OFFSET-FETCH`, or ranking functions like `DENSE_RANK`. These are SQL Server specific and usually faster than the correlated approach.

**Real-life example:** It is like using a phone's built-in "sort by" button instead of comparing every contact by hand.

**How it works / key points:**
- **Nested TOP** - inner query takes the top N distinct salaries, outer query takes the smallest of them.
- **OFFSET-FETCH** - skip N-1 rows, then fetch 1 row (like paging).
- **DENSE_RANK** - give each salary a rank and pick rank N; returns **all** employees with that salary.
- **Inline table-valued function** - a function that returns a table; you wrap the logic once and reuse it with any N.

**Query example:**
```sql
DECLARE @N INT = 2;

-- 1. Nested TOP
SELECT TOP (1) Salary
FROM (SELECT DISTINCT TOP (@N) Salary FROM Employee ORDER BY Salary DESC) AS t  -- top N distinct
ORDER BY Salary;                                   -- 7000  (smallest of top N)

-- 2. OFFSET-FETCH
SELECT Salary FROM (SELECT DISTINCT Salary FROM Employee) s   -- remove duplicate salaries first
ORDER BY Salary DESC
OFFSET @N - 1 ROWS FETCH NEXT 1 ROWS ONLY;         -- 7000  (skip N-1, take 1)

-- 3. DENSE_RANK returning all employees with that salary
SELECT Name, Salary
FROM (SELECT Name, Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
      FROM Employee) x
WHERE rnk = @N;                                    -- Raju 7000, Sukesh 7000

-- 4. Wrapped in a reusable inline table-valued function
CREATE FUNCTION dbo.fn_NthHighestSalary (@N INT)
RETURNS TABLE                                      -- returns rows, not a single value
AS RETURN
(
    SELECT Name, Salary
    FROM (SELECT Name, Salary, DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk
          FROM Employee) x
    WHERE rnk = @N
);
GO
SELECT * FROM dbo.fn_NthHighestSalary(3);          -- Priya 5000
```

**Say this in the interview:** "In T-SQL I can use nested TOP with DISTINCT, OFFSET-FETCH, or DENSE_RANK. DENSE_RANK is my favourite because it returns all tied employees and is easy to read. If the query is needed often, I wrap it in an inline table-valued function that takes N as a parameter."

### Q53. Performance comparison of all the methods.

**In simple words:** Window functions (`DENSE_RANK`) and `TOP` / `OFFSET-FETCH` are fastest because they need just **one sort or one index scan**. The correlated subquery is the slowest (roughly O(n^2)). With an **index** on Salary, TOP / OFFSET can read only the first N entries.

**Real-life example:** If a list of marks is already sorted (an index), finding the 3rd highest means just reading 3 lines. If it is not sorted, you must check everyone against everyone - that is the correlated way.

**How it works / key points:**
- **Index** - a sorted structure, like a book index, that lets SQL Server jump to data quickly.
- **O(n^2)** - work grows with the square of rows; 10x more rows means about 100x more work.
- **Portability** - whether the same query works on other databases (Oracle, MySQL, PostgreSQL).

| Method | Complexity | Handles ties | Portability | Notes |
|---|---|---|---|---|
| Correlated subquery (COUNT DISTINCT) | O(n^2) - inner query per row | Yes | Any SQL DB | Slowest; avoid on large tables |
| MAX with subquery | Two aggregates, very fast | Yes | Any SQL DB | Only practical for 2nd/3rd highest |
| Nested TOP + DISTINCT | One sort / index scan | Yes | SQL Server only | Fast, especially with an index on Salary |
| OFFSET-FETCH + DISTINCT | One sort / index scan | Yes | SQL Server 2012+, ANSI-like | Clean, good for parameters |
| DENSE_RANK | One sort, single pass | Yes, returns all tied rows | Most modern DBs | Most readable and flexible (per-department with PARTITION BY) |
| ROW_NUMBER | One sort | No (ties broken arbitrarily - no fixed order) | Most modern DBs | Use when exactly one row is required |

**Recommendations:**
- Create an index on `Salary` (descending or ascending, both can be read in either direction) to avoid sorting the whole table.
- Verify with `SET STATISTICS IO, TIME ON` and the actual execution plan.
- In interviews, show DENSE_RANK as the primary answer and mention the correlated query as the portable but slow option.

**Query example:**
```sql
CREATE INDEX IX_Employee_Salary ON Employee(Salary);  -- lets TOP / OFFSET read only the first N entries
SET STATISTICS IO, TIME ON;                           -- compare reads and time for each method
```

**Say this in the interview:** "DENSE_RANK, TOP and OFFSET-FETCH are the fastest because they need one sort or one index scan, and an index on Salary makes them even faster. The correlated subquery is portable but roughly O(n squared), so it is the slowest. I always confirm with the execution plan and STATISTICS IO."

---

[<- Back to Module 5 - SQL Server](README.md)
