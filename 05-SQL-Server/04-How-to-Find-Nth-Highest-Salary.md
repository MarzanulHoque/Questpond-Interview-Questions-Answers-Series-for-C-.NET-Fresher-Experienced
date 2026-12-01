# Part 4: How to Find Nth Highest Salary

[<- Module 5 - SQL Server](README.md)

### Q50. Find NTH Highest Salary in SQL.

**In simple words:** We want the salary that is in position N when all salaries are sorted from high to low. The cleanest way is `DENSE_RANK()` sorted by salary descending, then pick rank = N. Other ways are nested `TOP` with `DISTINCT`, `OFFSET-FETCH`, `MAX` with a subquery (for 2nd highest), and a correlated subquery.

**Real-life example:** Think of a race result board. Two runners finish together in 2nd place. The next runner is still called "3rd" by the people, not "4th". That is exactly how `DENSE_RANK` counts.

**How it works / key points:**
- Sample salaries: 9000, 7000, 7000, 5000, 4000 -> distinct order: 9000 (1st), 7000 (2nd), 5000 (3rd), 4000 (4th).
- **Ties** (same salary twice) are the tricky part. Always ask: "Should ties count once?" Usually yes, so use **distinct** salaries.
- `DENSE_RANK` - ties share a rank, and the next rank is **not** skipped (1, 2, 2, 3).
- `RANK` - ties share a rank, but the next rank **is** skipped (1, 2, 2, 4). That gives the wrong answer here.
- `ROW_NUMBER` - every row gets a unique number, even ties. Use it when you want exactly one row.

**Method 1 - DENSE_RANK (handles ties, recommended)**
```sql
DECLARE @N INT = 3;   -- which position we want

WITH Ranked AS (
    SELECT Name, Salary,
           DENSE_RANK() OVER (ORDER BY Salary DESC) AS rnk  -- highest salary gets rank 1
    FROM Employee
)
SELECT Name, Salary FROM Ranked WHERE rnk = @N;  -- keep only rank N
-- Priya 5000
```
For @N = 2 it returns both Raju and Sukesh (7000). Use `ROW_NUMBER` instead if you want exactly one row regardless of ties; `RANK` would skip rank 3 after a tie, giving the wrong answer.

**Method 2 - TOP with subquery**
```sql
-- 3rd highest
SELECT TOP (1) Salary                     -- outer: smallest of those 3
FROM (SELECT DISTINCT TOP (3) Salary      -- inner: top 3 distinct salaries
      FROM Employee ORDER BY Salary DESC) t
ORDER BY Salary ASC;
-- 5000
```
Inner query takes the top N distinct salaries; outer query takes the smallest of them.

**Method 3 - OFFSET-FETCH (SQL Server 2012+)**
```sql
DECLARE @N INT = 3;
SELECT DISTINCT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET (@N - 1) ROWS        -- skip the first N-1 salaries
FETCH NEXT 1 ROW ONLY;      -- then take just one
-- 5000
```

**Method 4 - MAX with subquery (classic 2nd highest)**
```sql
SELECT MAX(Salary) AS SecondHighest
FROM Employee
WHERE Salary < (SELECT MAX(Salary) FROM Employee);  -- ignore the top salary, then take the max of the rest
-- 7000
```
Returns NULL (not an empty result) if there is no 2nd highest value.

**Nth highest per department**
```sql
WITH Ranked AS (
    SELECT DeptId, Name, Salary,
           DENSE_RANK() OVER (PARTITION BY DeptId   -- restart ranking for each department
                              ORDER BY Salary DESC) AS rnk
    FROM Employee
)
SELECT DeptId, Name, Salary FROM Ranked WHERE rnk = 2;
```

**Say this in the interview:** "My first choice is DENSE_RANK ordered by salary descending, and then I filter where the rank equals N. It handles ties correctly and with PARTITION BY I can get the Nth highest per department. I can also do it with nested TOP, OFFSET-FETCH, or MAX with a subquery for the second highest."

**Common mistake:** Using `RANK` instead of `DENSE_RANK`, or forgetting `DISTINCT` in the TOP / OFFSET methods. Both give a wrong answer when salaries are tied.

---

[<- Back to Module 5 - SQL Server](README.md)
