# Lesson 14 - Repository Pattern and Unit of Work

[<- Module 2 - .NET / C#](README.md)

### Q162. What is the use of repository pattern?

The Repository pattern is **a layer between business logic and data access that exposes domain objects through a collection-like interface** (`Add`, `GetById`, `Find`, `Remove`), hiding how and where the data is stored.

Benefits:
- Business code does not know about SQL, EF Core, Dapper or a web API.
- Centralizes query logic and avoids duplication.
- Makes business logic **unit-testable** by mocking the repository.
- Lets you swap the data source (SQL Server to Mongo, or to an in-memory store) with fewer changes.

```csharp
public interface ICustomerRepository
{
    Task<Customer?> GetByIdAsync(int id);
    Task<IReadOnlyList<Customer>> GetActiveAsync();
    void Add(Customer customer);
    void Remove(Customer customer);
}

public class CustomerRepository(AppDbContext db) : ICustomerRepository
{
    public Task<Customer?> GetByIdAsync(int id) => db.Customers.FindAsync(id).AsTask();
    public async Task<IReadOnlyList<Customer>> GetActiveAsync() =>
        await db.Customers.Where(c => c.IsActive).ToListAsync();
    public void Add(Customer c) => db.Customers.Add(c);
    public void Remove(Customer c) => db.Customers.Remove(c);
}
```

### Q163. Is DAL (Data access Layer) and Repository same?

No, though they overlap.

| | DAL | Repository |
|---|---|---|
| What | An architectural **layer** (a project/tier) containing all data access code | A **design pattern**, usually living inside the DAL |
| Orientation | Data/table oriented (DataSets, stored procedure calls, `ExecuteNonQuery`) | Domain oriented: works with domain objects as an in-memory collection |
| Granularity | Whole layer | One repository per aggregate root / entity |
| Abstraction | May or may not be behind interfaces | Defined by an interface, consumed by business layer |
| Focus | "How to talk to the DB" | "Give me customers that are active" |

A DAL can be implemented using repositories, but having a DAL does not mean you have the Repository pattern.

### Q164. What is Generic repository pattern?

A generic repository is **one repository interface/class parameterized by entity type** that provides common CRUD operations for every entity, avoiding duplicated code.

```csharp
public interface IRepository<T> where T : class
{
    Task<T?> GetByIdAsync(int id);
    Task<IReadOnlyList<T>> ListAsync(Expression<Func<T, bool>>? filter = null);
    void Add(T entity);
    void Update(T entity);
    void Remove(T entity);
}

public class Repository<T>(AppDbContext db) : IRepository<T> where T : class
{
    protected readonly DbSet<T> Set = db.Set<T>();
    public async Task<T?> GetByIdAsync(int id) => await Set.FindAsync(id);
    public async Task<IReadOnlyList<T>> ListAsync(Expression<Func<T, bool>>? filter = null) =>
        await (filter is null ? Set : Set.Where(filter)).ToListAsync();
    public void Add(T e) => Set.Add(e);
    public void Update(T e) => Set.Update(e);
    public void Remove(T e) => Set.Remove(e);
}

// Specific repository extends the generic one
public interface IOrderRepository : IRepository<Order> { Task<IReadOnlyList<Order>> GetPendingAsync(); }

// DI registration of open generic
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
```

Criticism: a purely generic repository can be a leaky, anemic abstraction (e.g. exposing `IQueryable<T>` leaks EF). Many teams combine a small generic base with specific repositories, or use the Specification pattern.

### Q165. Is abstraction the only benefit of Repository?

No. Other benefits:

- **Testability**: mock or fake repositories for unit tests (Q170).
- **Centralized, reusable queries**: one place for "active customers" logic; no duplicated LINQ/SQL scattered across services.
- **Separation of concerns / SRP**: business logic is free of persistence code.
- **Swappable data source** and easier migration (ADO.NET to EF, SQL to NoSQL).
- **Cross-cutting concerns in one place**: caching (a caching decorator repository), logging, auditing, soft-delete filters, multi-tenancy filters.
- **Domain-driven design**: one repository per aggregate root enforces aggregate boundaries.

### Q166. How to implement transaction in repository?

Repositories should not each commit on their own; otherwise saving an order and its stock update would be two separate transactions. Options:

1. **Unit of Work** (preferred): all repositories share the same `DbContext`, and a single `SaveChangesAsync()` call commits everything in one transaction (EF Core wraps `SaveChanges` in a transaction automatically). See Q167.
2. **Explicit DB transaction** for multiple `SaveChanges` calls or raw SQL: `await using var tx = await db.Database.BeginTransactionAsync(); ... await tx.CommitAsync();`.
3. **`TransactionScope`** (ambient transaction) across several repositories/connections: `using var scope = new TransactionScope(TransactionScopeAsyncFlowOption.Enabled); ... scope.Complete();`.

```csharp
await using var tx = await db.Database.BeginTransactionAsync();
try
{
    orders.Add(order);
    await db.SaveChangesAsync();
    await inventory.ReserveAsync(order.Lines);   // second step
    await db.SaveChangesAsync();
    await tx.CommitAsync();
}
catch
{
    await tx.RollbackAsync();
    throw;
}
```

### Q167. What is Unit of work design pattern?

Unit of Work **keeps track of all changes made during a business transaction and commits them together as one atomic operation** (or rolls them all back). It coordinates multiple repositories so they share one connection/context and one transaction.

```csharp
public interface IUnitOfWork : IAsyncDisposable
{
    ICustomerRepository Customers { get; }
    IOrderRepository Orders { get; }
    Task<int> SaveChangesAsync(CancellationToken ct = default);
}

public sealed class UnitOfWork(AppDbContext db) : IUnitOfWork
{
    public ICustomerRepository Customers { get; } = new CustomerRepository(db);
    public IOrderRepository Orders { get; } = new OrderRepository(db);
    public Task<int> SaveChangesAsync(CancellationToken ct = default) => db.SaveChangesAsync(ct);
    public ValueTask DisposeAsync() => db.DisposeAsync();
}

// Usage - one commit for both repositories
public class CheckoutService(IUnitOfWork uow)
{
    public async Task CheckoutAsync(Order order)
    {
        uow.Orders.Add(order);
        var customer = await uow.Customers.GetByIdAsync(order.CustomerId);
        customer!.LoyaltyPoints += 10;
        await uow.SaveChangesAsync();     // single transaction
    }
}
```

In EF Core, **`DbContext` itself is a Unit of Work** (change tracker + `SaveChanges`) and each **`DbSet<T>` is a repository**.

### Q168. Do we need repository pattern as EF does almost the same work?

It depends; both views are valid, and interviewers like a balanced answer.

- EF Core's `DbContext` already implements Unit of Work and `DbSet<T>` already implements Repository. Wrapping them in a thin generic repository often adds code without value, and hides useful EF features (`Include`, `AsNoTracking`, projections). Microsoft's guidance says that for simple CRUD, using `DbContext` directly is fine, and EF Core's in-memory/SQLite providers or Testcontainers can be used for testing.
- A repository is still worth it when: you want domain-oriented, intention-revealing methods (`GetOverdueInvoices()`), you follow DDD with aggregate roots, you want business logic tests without any EF dependency, you might mix data sources (EF + Dapper + APIs), or you want to centralize caching/auditing.

Typical answer: "For a small CRUD app I use `DbContext` directly. For a larger domain-rich application I use specific (not generic) repositories per aggregate, with `DbContext` as the unit of work."

### Q169. Did you do unit testing with Repository?

Yes (typical answer). The business/service layer depends on `IOrderRepository`/`IUnitOfWork`, so in unit tests I replace it with a mock (Moq, NSubstitute) or a fake in-memory implementation. The tests verify business rules (discount calculation, validation, that `Add` and `SaveChangesAsync` were called) without a database. Repository implementations themselves are covered by integration tests against a real database (SQLite in-memory or SQL Server in a Docker container via Testcontainers). See Q170-Q171.

### Q170. How does repository pattern make unit testing easy?

Because business code depends on an **interface**, not on the database:

- You can inject a mock/fake instead of the real repository, so tests run **fast, in isolation and without a DB**.
- Test data is fully controlled (no seeding, no cleanup, deterministic results).
- You can simulate edge cases easily: "repository returns null", "throws timeout exception".
- You can verify interactions (was `Add` called once? was `SaveChanges` skipped on validation failure?).

Without it, `new SqlConnection(...)` inside business code would force every test to hit a real database.

### Q171. How can we do mock testing with Repository?

Use a mocking framework such as **Moq** or **NSubstitute** to create a fake implementation of the repository interface, set up return values, inject it into the class under test, and verify calls.

```csharp
public class DiscountService(ICustomerRepository repo)
{
    public async Task<decimal> GetDiscountAsync(int id)
    {
        var c = await repo.GetByIdAsync(id) ?? throw new KeyNotFoundException();
        return c.IsGold ? 0.10m : 0m;
    }
}

public class DiscountServiceTests
{
    [Fact]
    public async Task GoldCustomer_Gets10Percent()
    {
        // Arrange
        var repo = new Mock<ICustomerRepository>();
        repo.Setup(r => r.GetByIdAsync(1)).ReturnsAsync(new Customer { Id = 1, IsGold = true });
        var sut = new DiscountService(repo.Object);

        // Act
        var discount = await sut.GetDiscountAsync(1);

        // Assert
        Assert.Equal(0.10m, discount);
        repo.Verify(r => r.GetByIdAsync(1), Times.Once);
    }

    [Fact]
    public async Task UnknownCustomer_Throws()
    {
        var repo = Substitute.For<ICustomerRepository>();          // NSubstitute alternative
        repo.GetByIdAsync(Arg.Any<int>()).Returns((Customer?)null);
        await Assert.ThrowsAsync<KeyNotFoundException>(() => new DiscountService(repo).GetDiscountAsync(99));
    }
}
```

---

[<- Back to Module 2 - .NET / C#](README.md)
