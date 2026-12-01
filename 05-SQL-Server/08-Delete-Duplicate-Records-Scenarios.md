# Part 8: Delete Duplicate Records Scenarios

[<- Module 5 - SQL Server](README.md)

Sample table used in this part:

```sql
CREATE TABLE Customer (
    Id    INT IDENTITY(1,1) PRIMARY KEY,
    Name  VARCHAR(50),
    Email VARCHAR(100)
);

INSERT INTO Customer (Name, Email) VALUES
('Raju',  'raju@x.com'),   -- Id 1
('Shiv',  'shiv@x.com'),   -- Id 2
('Raju',  'raju@x.com'),   -- Id 3 (duplicate of 1)
('Priya', 'priya@x.com'),  -- Id 4
('Raju',  'raju@x.com'),   -- Id 5 (duplicate of 1)
('Shiv',  'shiv@x.com');   -- Id 6 (duplicate of 2)
```

"Duplicate" means the same business columns (Name + Email); the goal is to keep one row (lowest Id) per group.

### Q68. Find records which are unique.

**In simple words:** Group the rows by the columns that define a duplicate (here Name + Email). Groups with `COUNT(*) = 1` are records that appear only once. Use `HAVING COUNT(*) > 1` to find the duplicates. Use `DISTINCT` to get one copy of every record.

**Real-life example:** A teacher puts all attendance slips into piles by student name. A pile with one slip = unique. A pile with many slips = that student signed more than once.

**How it works / key points:**
- `GROUP BY` - puts rows with the same values into one group.
- `HAVING` - filters **groups** (like `WHERE`, but after grouping).
- `DISTINCT` - removes repeated rows from the output.
- `COUNT(*) OVER (PARTITION BY ...)` - shows the count on every row, without collapsing rows.

**Query example:**
```sql
-- Records that appear exactly once
SELECT Name, Email
FROM Customer
GROUP BY Name, Email          -- one group per Name + Email
HAVING COUNT(*) = 1;          -- keep groups with only one row
-- Priya | priya@x.com

-- Records that are duplicated, with their counts
SELECT Name, Email, COUNT(*) AS Cnt
FROM Customer
GROUP BY Name, Email
HAVING COUNT(*) > 1;          -- keep groups with more than one row
-- Raju | raju@x.com | 3
-- Shiv | shiv@x.com | 2

-- One copy of every distinct record
SELECT DISTINCT Name, Email FROM Customer;
-- Priya, Raju, Shiv

-- Show full rows with duplicate info, using a window function
SELECT Id, Name, Email,
       COUNT(*) OVER (PARTITION BY Name, Email) AS Occurrences  -- count shown on each row
FROM Customer;
```

**Say this in the interview:** "I group by the business columns, like Name and Email. HAVING COUNT(*) = 1 gives records that appear only once, and HAVING COUNT(*) > 1 gives the duplicates. If I need the full rows with their counts, I use COUNT(*) OVER with PARTITION BY."

### Q69. Delete Duplicate Records (with Id).

**In simple words:** When the table has a unique **Id**, keep the smallest (or largest) Id in each duplicate group and delete all the other rows.

**Real-life example:** Three people submitted the same form. You keep the one with the earliest token number and throw away the later copies.

**How it works / key points:**
- **Method 1** - find `MIN(Id)` per group; delete every row whose Id is not in that list.
- **Method 2** - **self join** (join the table to itself): delete a row if a "twin" with a lower Id exists.
- **Method 3** - correlated `EXISTS`: same idea as the self join, written as a subquery.

**Query example:**
```sql
-- Method 1: NOT IN with MIN(Id)
DELETE FROM Customer
WHERE Id NOT IN (SELECT MIN(Id)            -- the Id we want to keep per group
                 FROM Customer
                 GROUP BY Name, Email);

-- Method 2: self join (delete rows that have a lower Id twin)
DELETE c1
FROM Customer c1
JOIN Customer c2
  ON  c1.Name  = c2.Name
  AND c1.Email = c2.Email
  AND c1.Id    > c2.Id;                    -- c1 is a later copy, so delete it

-- Method 3: correlated EXISTS
DELETE FROM Customer
WHERE EXISTS (SELECT 1 FROM Customer c2
              WHERE c2.Name = Customer.Name
                AND c2.Email = Customer.Email
                AND c2.Id < Customer.Id);  -- an older copy exists, so delete this one
```

Result after delete:
```
Id | Name  | Email
1  | Raju  | raju@x.com
2  | Shiv  | shiv@x.com
4  | Priya | priya@x.com
```

**Say this in the interview:** "If the table has a unique Id, I keep the minimum Id in each group of duplicates and delete the rest. I can do that with NOT IN and MIN(Id), with a self join on the duplicate columns where c1.Id > c2.Id, or with a correlated EXISTS."

**Common mistake:** If the duplicate columns can be NULL, plain `=` comparisons in the self-join/EXISTS will not match NULLs (NULL = NULL is not true). The GROUP BY / ROW_NUMBER approaches treat NULLs as equal.

### Q70. Delete Duplicate Records (without Id).

**In simple words:** Without a unique column, you cannot say "keep the lowest Id". So either use `ROW_NUMBER()` to number the identical rows and delete those with number > 1, or copy the distinct rows to a **temp table**, empty the original table and insert them back.

**Real-life example:** You have five identical photocopies with no serial number. You stamp them 1, 2, 3, 4, 5 and throw away everything except copy 1.

**How it works / key points:**
- **Method 1 (best)** - `ROW_NUMBER()` with `PARTITION BY` the duplicate columns, then delete rows where the number is greater than 1.
- **Method 2** - `SELECT DISTINCT ... INTO #temp`, `TRUNCATE` the table, insert back. Wrap it in a **transaction** (all-or-nothing) so you do not lose data if something fails.
- **Method 3** - add a temporary **IDENTITY** column (auto-number), dedupe with `MIN`, then drop the column.

Setup:
```sql
CREATE TABLE CustomerNoId (Name VARCHAR(50), Email VARCHAR(100));
INSERT INTO CustomerNoId VALUES
('Raju','raju@x.com'), ('Shiv','shiv@x.com'), ('Raju','raju@x.com'),
('Priya','priya@x.com'), ('Raju','raju@x.com');
```

**Method 1: ROW_NUMBER in a derived table / CTE (best)**
```sql
DELETE t
FROM (
    SELECT ROW_NUMBER() OVER (PARTITION BY Name, Email      -- restart numbering per duplicate group
                              ORDER BY (SELECT NULL)) AS rn -- order does not matter, rows are identical
    FROM CustomerNoId
) t
WHERE t.rn > 1;                                              -- delete every copy except the first
```
`ORDER BY (SELECT NULL)` is used because the rows are identical, so it does not matter which copy is kept.

**Method 2: DISTINCT into a temp table and reload**
```sql
BEGIN TRANSACTION;

SELECT DISTINCT Name, Email INTO #Distinct FROM CustomerNoId;  -- save one copy of each
TRUNCATE TABLE CustomerNoId;                                   -- empty the original
INSERT INTO CustomerNoId (Name, Email) SELECT Name, Email FROM #Distinct;  -- put them back
DROP TABLE #Distinct;

COMMIT;
```

**Method 3: Add a temporary identity column, dedupe, then drop it**
```sql
ALTER TABLE CustomerNoId ADD TmpId INT IDENTITY(1,1);   -- give every row a number
GO
DELETE FROM CustomerNoId
WHERE TmpId NOT IN (SELECT MIN(TmpId) FROM CustomerNoId GROUP BY Name, Email);
ALTER TABLE CustomerNoId DROP COLUMN TmpId;              -- remove the helper column
```

Result:
```
Name  | Email
Raju  | raju@x.com
Shiv  | shiv@x.com
Priya | priya@x.com
```

**Say this in the interview:** "Without an Id, my first choice is ROW_NUMBER partitioned by the duplicate columns, and I delete rows where the number is greater than 1. Other options are copying DISTINCT rows into a temp table and reloading, or adding a temporary identity column. Afterwards I add a unique constraint so duplicates cannot come back."

**Tip:** Prevent recurrence: add a unique constraint/index on the business key, e.g. `ALTER TABLE CustomerNoId ADD CONSTRAINT UQ_Cust UNIQUE (Name, Email);`.

### Q71. Delete Duplicate Records (using CTE).

**In simple words:** Inside a **CTE** (a named temporary result, written with `WITH`), number each row inside its duplicate group using `ROW_NUMBER() OVER (PARTITION BY duplicate columns ORDER BY keep-priority)`. Then run `DELETE FROM cte WHERE rn > 1`. Because the CTE is built on **one base table**, the delete removes the real rows from that table.

**Real-life example:** You line up each group of look-alike forms and write 1, 2, 3 on them. Then you say, "Throw away every form not marked 1."

**How it works / key points:**
- `PARTITION BY Name, Email` - one group per duplicate set.
- `ORDER BY Id` - decides which row gets number 1 (the one we keep).
- Change `ORDER BY Id` to `ORDER BY Id DESC` (or `ORDER BY UpdatedOn DESC`) to keep the latest record instead of the oldest.
- Works with or without an Id column (use `ORDER BY (SELECT NULL)` when there is none).
- This is the most common interview answer: readable, single pass, handles NULLs as equal within PARTITION BY.

**Query example:**
```sql
WITH Dups AS (
    SELECT Id, Name, Email,
           ROW_NUMBER() OVER (PARTITION BY Name, Email   -- one group per duplicate set
                              ORDER BY Id) AS rn         -- lowest Id gets 1 and is kept
    FROM Customer
)
-- Preview first:  SELECT * FROM Dups WHERE rn > 1;
DELETE FROM Dups
WHERE rn > 1;                                            -- deletes the real rows in Customer
```

What the CTE contains before the delete:
```
Id | Name  | Email       | rn
4  | Priya | priya@x.com | 1
1  | Raju  | raju@x.com  | 1
3  | Raju  | raju@x.com  | 2   <- deleted
5  | Raju  | raju@x.com  | 3   <- deleted
2  | Shiv  | shiv@x.com  | 1
6  | Shiv  | shiv@x.com  | 2   <- deleted
```

**Say this in the interview:** "I write a CTE with ROW_NUMBER partitioned by the duplicate columns and ordered by Id, then delete from the CTE where the row number is greater than 1. Since the CTE is based on one table, the delete removes the actual rows. I always run a SELECT on the CTE first to preview what will be deleted."

### Q72. Delete Millions of Duplicate Records without performance impact.

**In simple words:** Do not delete millions of rows in one statement. Delete them in **small batches** (for example 5,000-50,000 rows) in a loop, with a helpful index. If most rows are duplicates, copy the rows you want to keep into a new table and swap the tables.

**Real-life example:** If you must move 10,000 books, you do not try to carry them all at once - you would fall and block the corridor. You carry one box at a time, and other people can still walk past.

**How it works / key points:**
- One huge delete = one huge **transaction**. That:
  - bloats the **transaction log** (the file where SQL Server records every change),
  - holds **locks** (stops others from touching rows) for a long time,
  - may cause **lock escalation** (SQL Server swaps many row locks for one full table lock),
  - blocks other users.
- Batches **auto-commit** one by one, so each one is small and quick.
- `@@ROWCOUNT` - the number of rows the last statement touched; the loop stops when it becomes 0.

**Approach 1: Batched delete with a CTE and TOP**
```sql
SET NOCOUNT ON;   -- do not send "rows affected" messages for every batch

-- Supporting index makes the ROW_NUMBER partition/sort cheap
CREATE NONCLUSTERED INDEX IX_Customer_Name_Email ON Customer(Name, Email, Id);

DECLARE @BatchSize INT = 10000,
        @Rows      INT = 1;

WHILE @Rows > 0                       -- keep going until nothing is left to delete
BEGIN
    ;WITH Dups AS (
        SELECT TOP (@BatchSize) Id    -- only one batch at a time
        FROM (
            SELECT Id,
                   ROW_NUMBER() OVER (PARTITION BY Name, Email ORDER BY Id) AS rn
            FROM Customer
        ) x
        WHERE x.rn > 1
    )
    DELETE FROM Dups;

    SET @Rows = @@ROWCOUNT;           -- how many rows this batch deleted

    -- Optional: give other sessions and log backups a breather
    WAITFOR DELAY '00:00:01';
END;
```

**Approach 2: Identify duplicates once into a temp table, then delete by key in batches**
(avoids recomputing ROW_NUMBER over the whole table for every batch)
```sql
SELECT Id
INTO #ToDelete                        -- list of Ids to remove, calculated once
FROM (
    SELECT Id, ROW_NUMBER() OVER (PARTITION BY Name, Email ORDER BY Id) AS rn
    FROM Customer
) x
WHERE rn > 1;

CREATE CLUSTERED INDEX CX_ToDelete ON #ToDelete(Id);   -- fast join on Id

DECLARE @Rows INT = 1;
WHILE @Rows > 0
BEGIN
    DELETE TOP (10000) c              -- delete 10,000 rows per loop
    FROM Customer c
    INNER JOIN #ToDelete d ON d.Id = c.Id;

    SET @Rows = @@ROWCOUNT;
END;

DROP TABLE #ToDelete;
```

**Approach 3: Keep-and-swap (when the majority of rows are duplicates)**
```sql
-- Copy only the rows to keep (minimally logged under SIMPLE/BULK_LOGGED recovery with TABLOCK)
SELECT Id, Name, Email
INTO Customer_New
FROM (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY Name, Email ORDER BY Id) AS rn
    FROM Customer
) x
WHERE rn = 1;                         -- only the first copy of each group

-- Recreate indexes/constraints on Customer_New, then swap in a short window
BEGIN TRANSACTION;
EXEC sp_rename 'Customer', 'Customer_Old';
EXEC sp_rename 'Customer_New', 'Customer';
COMMIT;
-- DROP TABLE Customer_Old after verification
```

**Why batching avoids performance impact:**
- **Small transactions** - the log can be truncated/backed up between batches, so it does not grow uncontrollably.
- **Short locks** - batches under ~5,000 locks per statement avoid lock escalation to a full table lock, so other queries keep running.
- **Restartable** - if the job stops, already-deleted batches stay committed; just rerun.
- **Less blocking and tempdb pressure** than one giant sort/delete.

**Extra best practices:**
- Run during off-peak hours and take a backup first.
- Preview counts with `SELECT COUNT(*) ... WHERE rn > 1` before deleting.
- In FULL recovery, schedule frequent log backups during the operation.
- Consider disabling non-essential non-clustered indexes during the delete and rebuilding afterwards; update statistics at the end.
- Add a UNIQUE constraint/index on the business key afterwards so duplicates cannot come back.

**Say this in the interview:** "I never delete millions of rows in one statement, because it creates one huge transaction, fills the log, holds locks and may escalate to a table lock. Instead I delete in batches of a few thousand rows in a WHILE loop using TOP and @@ROWCOUNT, with a supporting index. If most rows are duplicates, I copy the good rows into a new table and swap the names."

---

[<- Back to Module 5 - SQL Server](README.md)
