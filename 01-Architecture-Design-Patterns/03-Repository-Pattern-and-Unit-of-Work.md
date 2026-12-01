# Part 3: Repository Pattern and Unit of Work (Q46-55)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 46. What is the use of repository pattern?

**Direct answer:** A repository sits between business logic and data access and gives a **collection-like interface** to domain objects (`GetById`, `Add`, `Remove`, `Find`). Business code never needs to know *how* data is stored or queried.

- **Abstraction**: business logic depends on `IEmployeeRepository`, not on EF Core, ADO.NET or SQL.
- **Centralised query logic**: no duplicate queries scattered across services.
- **Testability**: the repository is easy to mock (Q54).
- **Swappable persistence**: SQL Server, Cosmos DB, an external API or in-memory.

```csharp
public interface IEmployeeRepository
{
    Task<Employee?> GetByIdAsync(int id);
    Task<IReadOnlyList<Employee>> GetByDepartmentAsync(int deptId);
    void Add(Employee employee);
    void Remove(Employee employee);
}

public class EmployeeRepository(AppDbContext db) : IEmployeeRepository
{
    public Task<Employee?> GetByIdAsync(int id) => db.Employees.FindAsync(id).AsTask();
    public async Task<IReadOnlyList<Employee>> GetByDepartmentAsync(int deptId) =>
        await db.Employees.Where(e => e.DepartmentId == deptId).AsNoTracking().ToListAsync();
    public void Add(Employee employee) => db.Employees.Add(employee);
    public void Remove(Employee employee) => db.Employees.Remove(employee);
}
```

### 47. Is Dal (Data access Layer) and Repository same?

**Direct answer:** No. A **DAL is a layer**, an architectural concept that holds *all* data-access code (DbContext, ADO.NET helpers, stored procedure calls, mappers). A **repository is a pattern** that is usually *part of* the DAL and exposes a domain-centric, collection-like API.

| Aspect | DAL | Repository |
|---|---|---|
| What | Architectural layer | Design pattern |
| Scope | All persistence code | One aggregate/entity per repository |
| Vocabulary | Often database-centric (`ExecuteSp`, `GetDataTable`) | Domain-centric (`GetActiveCustomers`) |
| Returns | Could be DataSets, DataReaders, DTOs | Domain entities |

- One-liner: "The repository lives inside the DAL, but not every DAL uses repositories."

### 48. What is Generic repository pattern ?

**Direct answer:** A generic repository is a single `IRepository<T>` with the common CRUD operations, so you do not write the same code for every entity.

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IReadOnlyList<T>> ListAsync(Expression<Func<T, bool>>? predicate = null);
    void Add(T entity);
    void Update(T entity);
    void Remove(T entity);
}

public class Repository<T>(AppDbContext db) : IRepository<T> where T : class
{
    protected readonly DbSet<T> Set = db.Set<T>();

    public async Task<T?> GetByIdAsync(int id) => await Set.FindAsync(id);
    public async Task<IReadOnlyList<T>> ListAsync(Expression<Func<T, bool>>? predicate = null) =>
        predicate is null ? await Set.ToListAsync() : await Set.Where(predicate).ToListAsync();
    public void Add(T entity) => Set.Add(entity);
    public void Update(T entity) => Set.Update(entity);
    public void Remove(T entity) => Set.Remove(entity);
}

// Register once for all entities
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

- **Pros:** less boilerplate, consistent API.
- **Cons:** can leak `IQueryable` or a too-generic API, and it hides intent. Common practice is a generic base plus **specific repositories** for entity-specific queries (`IOrderRepository : IRepository<Order>` adding `GetPendingOrdersAsync()`), or the **Specification pattern**.

### 49. Is abstraction the only benefit of Repository?

**Direct answer:** No. Besides abstracting the data source, repositories give:

- **Testability**: mock or fake repositories in unit tests.
- **DRY / centralised queries**: each query lives in one place, so a fix applies everywhere.
- **Consistency**: shared rules such as soft-delete filters, tenant filters and `AsNoTracking` applied in one place.
- **Separation of concerns**: business logic stays free of LINQ-to-SQL details.
- **Caching hook**: a caching decorator can wrap the repository.
- **Aggregate boundaries (DDD)**: one repository per aggregate root enforces consistency rules.
- **Swappable persistence or parallel development**.

### 50. How to implement transaction in repository?

**Direct answer:** Do **not** call `SaveChanges` inside each repository. Let several repositories share the **same `DbContext`** (scoped per request), and commit once through a **Unit of Work** (Q51). With EF Core, a single `SaveChanges()` is already atomic. For multiple saves, or raw SQL mixed in, use an explicit transaction.

```csharp
// Option 1: one SaveChanges = one transaction
orderRepo.Add(order);
stockRepo.Decrease(order.ProductId, order.Qty);
await unitOfWork.SaveChangesAsync();          // both or neither

// Option 2: explicit transaction across several saves
await using var tx = await db.Database.BeginTransactionAsync();
try
{
    orderRepo.Add(order);
    await db.SaveChangesAsync();

    await db.Database.ExecuteSqlInterpolatedAsync($"EXEC dbo.UpdateLedger {order.Id}");
    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

- Classic alternative: `TransactionScope` (wrap the work in `using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled)` and call `scope.Complete()`). Watch out for escalation to distributed transactions when several connections are involved.
- With retrying execution strategies (`EnableRetryOnFailure`), wrap the transaction in `db.Database.CreateExecutionStrategy().ExecuteAsync(...)`.

### 51. What is Unit of work design pattern?

**Direct answer:** Unit of Work **tracks all changes made during a business transaction** (inserts, updates, deletes across several repositories) and **commits them together as one atomic operation**, or rolls them all back.

```csharp
public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    IProductRepository Products { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public class UnitOfWork(AppDbContext db) : IUnitOfWork
{
    public IOrderRepository Orders { get; } = new OrderRepository(db);
    public IProductRepository Products { get; } = new ProductRepository(db);
    public Task<int> SaveChangesAsync(CancellationToken ct = default) => db.SaveChangesAsync(ct);
    public void Dispose() => db.Dispose();
}

// Service
public class OrderService(IUnitOfWork uow)
{
    public async Task PlaceAsync(Order order)
    {
        uow.Orders.Add(order);
        uow.Products.ReduceStock(order.ProductId, order.Qty);
        await uow.SaveChangesAsync();   // single commit
    }
}
```

- All repositories share **one `DbContext`**, which is what makes the single commit possible.
- EF Core's **`DbContext` is itself a Unit of Work** (change tracker plus `SaveChanges`), and each **`DbSet<T>` is a repository**. See Q52.
- In practice, when `DbContext` is registered as scoped and injected into repositories, you often let the container manage the context's lifetime instead of disposing it in the UoW.

### 52. Do we need repository pattern as EF does almost the same work?

**Direct answer:** It depends. `DbContext` already *is* a Unit of Work and `DbSet<T>` already *is* a repository, so for simple CRUD apps an extra generic repository is often **unnecessary**. Microsoft's own guidance says either approach is valid. Add a repository when it buys you something concrete.

**Use a repository when:**
- You follow DDD/Clean Architecture and want the domain/application layer free of EF Core references.
- Queries are complex and reused, and you want them named (`GetOverdueInvoices`).
- You need to swap or mix data sources (EF + Dapper + external API).
- You want simple mocking in unit tests.

**Skip it (use `DbContext` directly) when:**
- The app is small or CRUD-heavy, or uses vertical slices / CQRS read side.
- A generic repository would only wrap `DbSet` one-to-one and hide useful EF features (`Include`, projections, `AsNoTracking`, `IQueryable` composition).
- You test against a real database (Testcontainers, SQLite in-memory) rather than mocks.

**Interview-safe answer:** "EF Core already implements Repository and UoW. I avoid a thin generic wrapper, but I do use specific repositories in Clean Architecture projects to keep the domain persistence-ignorant and to give important queries a name."

### 53. Did you do unit testing with Repository ?

**Direct answer (sample):** "Yes. Our services depend on repository interfaces, so in unit tests we mock them with **Moq** (or NSubstitute) and test business logic in isolation. Repositories themselves are covered by **integration tests** against a real database (SQL Server in Testcontainers, or SQLite in-memory), because mocking EF hides real query behavior."

- Unit tests: fast, no database, check business rules.
- Integration tests: check that LINQ translates correctly to SQL, plus mappings and constraints.
- Avoid the EF Core **InMemory** provider for repository tests. It is not relational: no transactions, no constraints, different query behavior.

### 54. How does repository pattern make unit testing easy?

**Direct answer:** Business classes depend on an **interface** (`IOrderRepository`), not on `DbContext` or SQL. In tests you inject a **mock or fake** that returns canned data and records calls. Tests then run in milliseconds, need no database, are deterministic, and test **only the business logic**.

- No database setup or teardown and no test data management.
- Edge cases are easy to simulate: return null, an empty list, or throw an exception.
- You can verify interactions, e.g. that `Add` was called once.

### 55. How can we do mock testing with Repository?

**Direct answer:** Use a mocking library such as **Moq** to create a fake implementation of the repository interface, set up return values, inject it into the class under test, then assert on results and verify calls.

```csharp
// Assumes OrderService.PlaceAsync loads the product and throws
// InvalidOperationException when Stock < Qty, before adding the order.
public class OrderServiceTests
{
    [Fact]
    public async Task PlaceAsync_Throws_WhenStockIsInsufficient()
    {
        // Arrange
        var products = new Mock<IProductRepository>();
        products.Setup(r => r.GetByIdAsync(1))
                .ReturnsAsync(new Product { Id = 1, Stock = 0 });

        var orders = new Mock<IOrderRepository>();
        var uow = new Mock<IUnitOfWork>();
        uow.SetupGet(u => u.Products).Returns(products.Object);
        uow.SetupGet(u => u.Orders).Returns(orders.Object);

        var sut = new OrderService(uow.Object);

        // Act
        var act = () => sut.PlaceAsync(new Order { ProductId = 1, Qty = 5 });

        // Assert
        await Assert.ThrowsAsync<InvalidOperationException>(act);
        orders.Verify(r => r.Add(It.IsAny<Order>()), Times.Never);
        uow.Verify(u => u.SaveChangesAsync(It.IsAny<CancellationToken>()), Times.Never);
    }
}
```

- `Setup(...).ReturnsAsync(...)` stubs the data, and `Verify(..., Times.X)` checks the interactions.
- Alternatives: NSubstitute, FakeItEasy, or a hand-written in-memory fake repository.

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
