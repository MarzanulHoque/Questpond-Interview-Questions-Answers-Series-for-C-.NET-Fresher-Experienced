# Module 5 - SQL Server

[<- All modules](../README.md)

All examples use T-SQL (Microsoft SQL Server 2012 or later unless stated otherwise).

### Sample tables used throughout

```sql
CREATE TABLE Department (
    DeptId   INT PRIMARY KEY,
    DeptName VARCHAR(50) NOT NULL
);

CREATE TABLE Employee (
    EmpId     INT IDENTITY(1,1) PRIMARY KEY,
    Name      VARCHAR(50) NOT NULL,
    Salary    DECIMAL(10,2) NULL,
    DeptId    INT NULL REFERENCES Department(DeptId),
    ManagerId INT NULL REFERENCES Employee(EmpId)
);

INSERT INTO Department VALUES (1,'IT'), (2,'HR'), (3,'Finance');

INSERT INTO Employee (Name, Salary, DeptId, ManagerId) VALUES
('Shiv',   9000, 1,    NULL),  -- EmpId 1 (CEO)
('Raju',   7000, 1,    1),     -- EmpId 2
('Sukesh', 7000, 2,    1),     -- EmpId 3
('Priya',  5000, 2,    3),     -- EmpId 4
('Amit',   4000, NULL, 2);     -- EmpId 5 (no department)
```

| # | Part | Questions | Count |
|---|---|---|---|
| 1 | [Part 1: Must and Basic Questions on SQL Server](01-Must-and-Basic-Questions-on-SQL-Server.md) | Q1-Q24 | 24 |
| 2 | [Part 2: Essential Concepts of SQL Server](02-Essential-Concepts-of-SQL-Server.md) | Q25-Q44 | 20 |
| 3 | [Part 3: SubQuery and Correlated Queries](03-SubQuery-and-Correlated-Queries.md) | Q45-Q49 | 5 |
| 4 | [Part 4: How to Find Nth Highest Salary](04-How-to-Find-Nth-Highest-Salary.md) | Q50 | 1 |
| 5 | [Part 5: Nth Highest Using Correlated Queries and T-SQL](05-Nth-Highest-Using-Correlated-Queries-and-T-SQL.md) | Q51-Q53 | 3 |
| 6 | [Part 6: CTE (Common Table Expressions) and Temp Tables](06-CTE-Common-Table-Expressions-and-Temp-Tables.md) | Q54-Q63 | 10 |
| 7 | [Part 7: Window Functions, RANK, DENSE_RANK and ROW_NUMBER](07-Window-Functions-RANK-DENSE-RANK-and-ROW-NUMBER.md) | Q64-Q67 | 4 |
| 8 | [Part 8: Delete Duplicate Records Scenarios](08-Delete-Duplicate-Records-Scenarios.md) | Q68-Q72 | 5 |

**Total: 72 questions**
