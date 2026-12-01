# Part 3: Repository Pattern and Unit of Work (Q46-55)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 46. What is the use of repository pattern?

**Answer:** The Repository pattern mediates between the business logic and the data access layer, exposing a **collection-like interface** for domain objects (`GetById`, `Add`, `Remove`, `Find`). Business code works with the repository and does not need to know how data is stored or queried.

**Why / when:**
- **Abstraction** - business logic depends on `IEmployeeRepository`, not on EF Core, ADO.NET or SQL.
- **Centralised query logic** - queries live in one place instead of being duplicated across services.
- **Testability** - repositories are easy to mock (Q54).
- **Swappable persistence** - SQL Server, Cosmos DB, an external API or an in-memory store.

**How:**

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

    public void Add(Employee employee)    => db.Employees.Add(employee);
    public void Remove(Employee employee) => db.Employees.Remove(employee);
}
```

**In practice:** "Our application services depend only on repository interfaces defined in the Application layer; the EF Core implementations live in Infrastructure."

**Follow-up to expect:** Is DAL the same as a repository? Do we need it with EF Core?

### 47. Is Dal (Data access Layer) and Repository same?

**Answer:** No. A **DAL is an architectural layer** that contains all data-access code (DbContext, ADO.NET helpers, stored procedure calls, mappers). A **repository is a design pattern** that usually lives inside the DAL and exposes a domain-centric, collection-like API.

| Aspect | DAL | Repository |
|---|---|---|
| What it is | Architectural layer | Design pattern |
| Scope | All persistence code | One aggregate or entity per repository |
| Vocabulary | Often database-centric (`ExecuteSp`, `GetDataTable`) | Domain-centric (`GetActiveCustomers`) |
| Returns | DataSets, DataReaders, DTOs | Domain entities |

**Key point:** A repository lives inside the DAL, but not every DAL uses repositories.

### 48. What is Generic repository pattern ?

**Answer:** A generic repository is a single `IRepository<T>` that implements common CRUD operations once for all entity types, removing repetitive code.

**How:**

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

    public void Add(T entity)    => Set.Add(entity);
    public void Update(T entity) => Set.Update(entity);
    public void Remove(T entity) => Set.Remove(entity);
}

// Registered once for every entity type
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

**Trade-offs:**
- **Pros:** less boilerplate and a consistent API across entities.
- **Cons:** a purely generic API hides intent, can leak `IQueryable`, and tends to become a thin wrapper over `DbSet<T>`.

**In practice:** Combine a generic base with **specific repositories** for entity-specific queries (`IOrderRepository : IRepository<Order>` adding `GetPendingOrdersAsync()`), or use the **Specification pattern** for reusable query criteria.

### 49. Is abstraction the only benefit of Repository?

**Answer:** No. Abstracting the data source is the main benefit, but repositories also provide:

- **Testability** - business logic can be tested with mocked or fake repositories.
- **Centralised, reusable queries (DRY)** - a query fix applies everywhere it is used.
- **Consistency** - shared rules such as soft-delete filters, multi-tenant filters and `AsNoTracking` are applied in one place.
- **Separation of concerns** - business logic is free of query and ORM details.
- **Caching** - a caching decorator can wrap a repository transparently.
- **Aggregate boundaries (DDD)** - one repository per aggregate root enforces consistency rules.
- **Parallel development** - teams can work against the interface before the implementation exists.

### 50. How to implement transaction in repository?

**Answer:** Repositories should **not** call `SaveChanges` individually. Instead, repositories share the **same scoped `DbContext`**, and changes are committed once through a **Unit of Work** (Q51). In EF Core a single `SaveChanges()` call is already atomic. For multiple save operations, or when mixing EF Core with raw SQL, use an explicit transaction.

**How:**

```csharp
// Option 1: a single SaveChanges is one transaction
orderRepo.Add(order);
stockRepo.Decrease(order.ProductId, order.Qty);
await unitOfWork.SaveChangesAsync();          // both succeed or both fail

// Option 2: explicit transaction across several operations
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

**Other considerations:**
- **`TransactionScope`** - the classic ambient transaction (`new TransactionScope(TransactionScopeAsyncFlowOption.Enabled)` and `scope.Complete()`). Be aware that using multiple connections can escalate it to a distributed transaction.
- **Retry strategies** - when `EnableRetryOnFailure` is configured, wrap the transaction in `db.Database.CreateExecutionStrategy().ExecuteAsync(...)`.

### 51. What is Unit of work design pattern?

**Answer:** Unit of Work **tracks all changes made during a business transaction** - inserts, updates and deletes across multiple repositories - and **commits them as a single atomic operation**, or rolls them all back.

**How:**

```csharp
public interface IUnitOfWork : IDisposable
{
    IOrderRepository Orders { get; }
    IProductRepository Products { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public class UnitOfWork(AppDbContext db) : IUnitOfWork
{
    public IOrderRepository Orders { get; }     = new OrderRepository(db);
    public IProductRepository Products { get; } = new ProductRepository(db);

    public Task<int> SaveChangesAsync(CancellationToken ct = default) => db.SaveChangesAsync(ct);
    public void Dispose() => db.Dispose();
}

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

**Key points:**
- All repositories share **one `DbContext`**, which is what makes the single commit possible.
- EF Core's **`DbContext` is itself a Unit of Work** (change tracker plus `SaveChanges`), and each **`DbSet<T>` is a repository** (Q52).
- When `DbContext` is registered as scoped, let the DI container manage its lifetime rather than disposing it inside the Unit of Work.

### 52. Do we need repository pattern as EF does almost the same work?

**Answer:** It depends on the application. `DbContext` already implements Unit of Work and `DbSet<T>` already implements Repository, so for simple CRUD applications an additional generic repository is often **unnecessary**. Microsoft's guidance treats both approaches as valid; add a repository when it provides concrete value.

**Use a repository when:**
- Following Clean Architecture or DDD, and the domain/application layer must not reference EF Core.
- Queries are complex and reused, and you want them named (`GetOverdueInvoices`).
- Multiple data sources are combined (EF Core, Dapper, external APIs).
- You want straightforward mocking in unit tests.

**Use `DbContext` directly when:**
- The application is small or CRUD-heavy, or uses vertical slices or the CQRS read side.
- A generic repository would only wrap `DbSet` one-to-one and hide useful EF Core features (`Include`, projections, `AsNoTracking`, `IQueryable` composition).
- Data access is tested against a real database (Testcontainers, SQLite) rather than with mocks.

**In practice:** "EF Core already implements Repository and Unit of Work, so I avoid thin generic wrappers. In Clean Architecture projects I use specific repositories to keep the domain persistence-ignorant and to give important queries meaningful names."

### 53. Did you do unit testing with Repository ?

**Answer (sample):** "Yes. Our services depend on repository interfaces, so in unit tests we mock them with **Moq** (or NSubstitute) and test business logic in isolation. The repositories themselves are covered by **integration tests** against a real database - SQL Server in Testcontainers or SQLite in-memory - because mocking EF Core cannot verify real query behavior."

**Testing strategy:**
- **Unit tests** - fast, no database, verify business rules.
- **Integration tests** - verify that LINQ translates to correct SQL, and that mappings and constraints work.

**Pitfall:** Avoid the EF Core **InMemory** provider for repository tests. It is not relational: it does not enforce constraints, does not support real transactions, and evaluates queries differently from SQL Server.

### 54. How does repository pattern make unit testing easy?

**Answer:** Business classes depend on a repository **interface** (`IOrderRepository`) rather than on `DbContext` or SQL. In tests, a **mock or fake** implementation is injected that returns predefined data and records calls, so tests run quickly, need no database, are deterministic, and exercise **only the business logic**.

**Benefits:**
- No database setup, teardown or test-data management.
- Edge cases are easy to simulate: return `null`, an empty list, or throw an exception.
- Interactions can be verified, for example that `Add` was called exactly once.

### 55. How can we do mock testing with Repository?

**Answer:** Use a mocking library such as **Moq** to create a fake implementation of the repository interface, configure its return values, inject it into the class under test, then assert on the result and verify the expected calls.

**How:**

```csharp
// Scenario: OrderService.PlaceAsync throws InvalidOperationException
// when product stock is lower than the ordered quantity.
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

**Key points:**
- `Setup(...).ReturnsAsync(...)` stubs the data the test needs.
- `Verify(..., Times.Never/Once)` checks the interactions with dependencies.
- Alternatives: NSubstitute, FakeItEasy, or a hand-written in-memory fake repository.

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
