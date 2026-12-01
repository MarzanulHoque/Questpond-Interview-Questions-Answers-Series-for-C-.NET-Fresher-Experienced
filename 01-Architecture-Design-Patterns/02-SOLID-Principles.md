# Part 2: SOLID Principles (Q26-45)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 26. What is SOLID?

**Answer:** SOLID is a set of five object-oriented design principles, popularised by Robert C. Martin ("Uncle Bob"), that help produce code which is easy to maintain, extend and test.

**Why it exists:** It addresses the common symptoms of poor design:
- **Rigidity** - a small change forces changes in many places.
- **Fragility** - a change in one area breaks unrelated areas.
- **Immobility** - code cannot be reused because it is entangled with other code.
- **Tight coupling** - classes depend directly on each other's concrete implementations.

**Key point:** SOLID consists of **principles** (guidelines for good design), not **patterns** (concrete, reusable solutions). See Q44.

**Follow-up to expect:** What does each letter stand for? Explain any one with an example.

### 27. What is the full form of SOLID?

**Answer:**

| Letter | Principle | Meaning |
|---|---|---|
| **S** | Single Responsibility Principle | A class should have only one reason to change |
| **O** | Open/Closed Principle | Software entities should be open for extension but closed for modification |
| **L** | Liskov Substitution Principle | Subtypes must be substitutable for their base types without breaking behavior |
| **I** | Interface Segregation Principle | Clients should not be forced to depend on methods they do not use |
| **D** | Dependency Inversion Principle | Depend on abstractions, not on concrete implementations |

**Common mistake:** Confusing **Dependency Inversion** (a design principle) with **Dependency Injection** (a technique for supplying dependencies). See Q44.

### 28. What is the goal of SOLID ?

**Answer:** The goal is software that is **loosely coupled**, **highly cohesive**, and easy to change and test, so that new requirements can be added with minimal modification to existing, working code.

**Benefits:**
- Lower cost of change and fewer **regressions** (existing features breaking).
- Better readability and reuse.
- Testability, because abstractions allow dependencies to be replaced with mocks.
- Better team scalability: small, focused classes reduce merge conflicts.

**In practice:** "When a new requirement arrives, we add a new class rather than modifying a tested one, which keeps regression risk low."

### 29. Explain SRP with a example ?

**Answer:** The Single Responsibility Principle states that a class should have **only one reason to change**. A "responsibility" is a reason to change, usually driven by one actor or stakeholder - not "one method".

**Violation:** one class with four reasons to change (business rules, database, email, logging).

```csharp
public class InvoiceService
{
    public decimal Calculate(Invoice inv) => inv.Lines.Sum(l => l.Qty * l.Price); // business rule
    public void SaveToDb(Invoice inv)  { /* ADO.NET code */ }                       // persistence
    public void SendEmail(Invoice inv) { /* SMTP code */ }                          // notification
    public void LogError(Exception ex) { File.AppendAllText("log.txt", ex.Message); } // logging
}
```

**Refactored:** each responsibility in its own type.

```csharp
public class InvoiceCalculator
{
    public decimal Calculate(Invoice inv) => inv.Lines.Sum(l => l.Qty * l.Price);
}
public interface IInvoiceRepository { Task SaveAsync(Invoice inv); }
public interface IEmailSender       { Task SendAsync(string to, string body); }
// Logging is provided by ILogger<T>
```

**In practice:** "A change to the email template now only affects the email sender; the calculation logic is never touched or re-tested."

**Trade-off:** Taken too far, SRP produces many tiny classes that are hard to navigate. Split by reasons to change, not by number of methods.

### 30. What is the benefit of SRP ?

**Answer:** SRP produces small, focused classes that are easier to understand, change, test and reuse.

**Benefits:**
- **Easier maintenance** - a change affects one small class.
- **Fewer side effects** - changing email logic cannot break invoice calculation.
- **Testability** - classes with few dependencies are simple to unit test.
- **Reusability** - a focused `IEmailSender` can be reused across modules.
- **Fewer merge conflicts** - developers work in different classes.

### 31. Explain OCP with a example ?

**Answer:** The Open/Closed Principle states that classes should be **open for extension but closed for modification**: new behavior is added by writing new code, not by editing existing, tested code. It is typically achieved with **abstraction and polymorphism**, for example the Strategy pattern.

**Violation:** every new customer type requires editing this method.

```csharp
public decimal GetDiscount(string customerType, decimal amount)
{
    if (customerType == "Regular") return amount * 0.05m;
    if (customerType == "Gold")    return amount * 0.10m;
    // adding "Platinum" means modifying this method again
    return 0;
}
```

**Refactored:** new discounts are new classes.

```csharp
public interface IDiscountStrategy { decimal Apply(decimal amount); }

public class RegularDiscount  : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.05m; }
public class GoldDiscount     : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.10m; }
public class PlatinumDiscount : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.15m; } // added, nothing edited

public class Checkout
{
    public decimal Total(decimal amount, IDiscountStrategy discount) => amount - discount.Apply(amount);
}
```

**Warning sign:** A growing `if/else` or `switch` on a type code usually indicates an OCP violation.

**Trade-off:** Do not create extension points speculatively; introduce the abstraction once variation actually appears.

### 32. What is the benefit of OCP ?

**Answer:** OCP allows new features to be added without modifying code that already works, which reduces regression risk.

**Benefits:**
- Existing, tested code stays untouched, so fewer regressions.
- New features become plug-in classes, suitable for team development and modular releases.
- It encourages abstractions, which also improves testability and DI.

**In practice:** ASP.NET Core is built on OCP - we extend it with middleware, filters, model binders and validators without modifying the framework.

### 33. Can you explain LISKOV Principle and its violation ?

**Answer:** The Liskov Substitution Principle states that **objects of a derived class must be usable wherever the base class is expected, without altering the correctness of the program**. A subclass must honour the base class's contract: no stronger preconditions, no weaker postconditions, and no unexpected exceptions.

**Classic violation - Rectangle and Square:**

```csharp
public class Rectangle
{
    public virtual int Width  { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}

public class Square : Rectangle
{
    public override int Width  { get => base.Width;  set { base.Width = value; base.Height = value; } }
    public override int Height { get => base.Height; set { base.Width = value; base.Height = value; } }
}

Rectangle r = new Square();
r.Width = 5;
r.Height = 10;
Console.WriteLine(r.Area);   // caller expects 50, gets 100 - LSP violated
```

**Another common violation:** a subclass that cannot support a base method.

```csharp
public class Bird { public virtual void Fly() { } }
public class Ostrich : Bird { public override void Fly() => throw new NotSupportedException(); }
```

**Warning signs:** `if (obj is SomeSubtype)` checks, overrides throwing `NotImplementedException`/`NotSupportedException`, and overrides that silently do nothing.

**Follow-up to expect:** How do you fix it? (Q34)

### 34. How can we fix LISKOV Problem ?

**Answer:** Redesign the abstraction around **behavior** rather than real-world "is-a" relationships. Move shared behavior into a common abstraction and separate optional capabilities into their own interfaces, so each type only promises what it can actually do.

```csharp
// Shapes share an abstraction instead of inheriting from each other
public interface IShape { int Area { get; } }
public record Rectangle(int Width, int Height) : IShape { public int Area => Width * Height; }
public record Square(int Side) : IShape { public int Area => Side * Side; }

// Flying is a separate capability
public abstract class Bird { }
public interface IFlyingBird { void Fly(); }
public class Sparrow : Bird, IFlyingBird { public void Fly() { } }
public class Ostrich : Bird { }
```

**Techniques:**
- Prefer **composition over inheritance** when the "is-a" relationship is doubtful.
- Use **immutable types** (records) to avoid setter-based contract violations.
- Use capability interfaces (ISP) instead of a base class that promises everything.

### 35. Explain Interface Seggregation Principle?

**Answer:** The Interface Segregation Principle states that **clients should not be forced to depend on methods they do not use**. Large ("fat") interfaces should be split into smaller, role-specific interfaces.

**Violation:**

```csharp
public interface IMachine { void Print(); void Scan(); void Fax(); }

public class BasicPrinter : IMachine
{
    public void Print() { }
    public void Scan() => throw new NotSupportedException();
    public void Fax()  => throw new NotSupportedException();
}
```

**Refactored:**

```csharp
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IFax     { void Fax(); }

public class BasicPrinter : IPrinter { public void Print() { } }
public class MultiFunctionPrinter : IPrinter, IScanner, IFax
{
    public void Print() { }
    public void Scan() { }
    public void Fax() { }
}
```

**In .NET:** The collection interfaces follow ISP - `IEnumerable<T>`, `IReadOnlyCollection<T>`, `IReadOnlyList<T>`, `ICollection<T>`, `IList<T>`. A method should request only the narrowest interface it needs.

**Benefits:** Smaller contracts, fewer forced dummy implementations, and changes to one capability do not affect clients of another.

### 36. Is there a connection between LISKOV and ISP ?

**Answer:** Yes. A fat interface often forces implementers to throw `NotSupportedException` for members they cannot support, which is an LSP violation. Applying ISP removes those members from the contract, so ISP frequently **prevents or fixes** LSP violations.

**Distinction:**
- **LSP** is about correct **substitutability** of implementations.
- **ISP** is about **right-sized contracts**.

**Example:** `BasicPrinter` in Q35 violates both: ISP (it depends on `Scan` and `Fax` it does not need) and LSP (it throws where the contract promises behavior).

### 37. Define depedency inversion?

**Answer:** The Dependency Inversion Principle has two parts:
1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
2. **Abstractions should not depend on details. Details should depend on abstractions.**

**Why "inversion":** In a traditional layered design, business logic depends directly on data access. With DIP, the business layer **owns the interface** and the data layer **implements** it, so the source-code dependency points in the opposite direction to the flow of control.

```csharp
// Business layer defines the abstraction
public interface IOrderRepository { void Save(Order order); }

// Data layer implements it - the detail depends on the abstraction
public class SqlOrderRepository : IOrderRepository { public void Save(Order order) { /* SQL */ } }
```

**Follow-up to expect:** What are high-level and low-level modules? Is DIP the same as DI?

### 38. What is higher level module and lower level module ?

**Answer:** A **high-level module** contains business policy - the "what" (for example `OrderService`, which places orders and applies business rules). A **low-level module** contains implementation details - the "how" (for example `SqlOrderRepository`, `SmtpEmailSender`, `FileLogger`, HTTP clients).

**Key point:** High-level modules hold the most business value and should be the most **stable** part of the system. Replacing a detail - SQL Server with Cosmos DB, or SMTP with SendGrid - should not require changes to business logic.

### 39. How does depedency inversion benefit , show with an example ?

**Answer:** DIP allows implementations to be swapped and business logic to be tested in isolation, without modifying the business code.

**Before DIP - tightly coupled:**

```csharp
public class OrderService
{
    private readonly SqlOrderRepository _repo = new SqlOrderRepository();
    public void Place(Order order) => _repo.Save(order);
}
```
- The database cannot be changed without editing `OrderService`.
- It cannot be unit tested without a real SQL database.

**After DIP:**

```csharp
public interface IOrderRepository { void Save(Order order); }

public class SqlOrderRepository      : IOrderRepository { public void Save(Order order) { /* SQL */ } }
public class InMemoryOrderRepository : IOrderRepository { public void Save(Order order) { /* list */ } }

public class OrderService(IOrderRepository repo)
{
    public void Place(Order order) => repo.Save(order);
}

// Program.cs - the implementation is chosen in one place
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<OrderService>();
```

**Benefits:**
- Swap implementations through configuration only.
- Unit test with mocks or in-memory fakes.
- Develop layers in parallel against agreed interfaces.
- Business logic has no compile-time reference to infrastructure.

### 40. Will only Dependency inversion solve decoupling problem ?

**Answer:** No. DIP decouples the **types**, but if the class still creates its dependency with `new`, it remains coupled to the concrete class. Object **creation** must also be moved out of the class - through a Factory, a Service Locator, or preferably **Dependency Injection with an IoC container**.

```csharp
// Depends on the interface (good), but 'new' still couples it to SqlOrderRepository (bad)
private readonly IOrderRepository _repo = new SqlOrderRepository();
```

**Key point:** DIP provides the abstraction; IoC/DI provides decoupled creation. Real loose coupling requires both.

### 41. Why do developers move object creation outside high level module?

**Answer:** Because `new` is a hard-coded dependency. Code that creates an object must know its concrete type, constructor parameters, lifetime and its own dependencies. Moving creation to a factory or DI container removes that knowledge from business code.

**Benefits:**
- Business logic does not reference concrete classes, so implementations can be changed through configuration.
- Construction of complex object graphs is centralised in one place.
- **Lifetimes** (singleton, scoped, transient) and **disposal** are managed consistently.
- Mocks can be supplied in unit tests.
- It respects SRP: **using** an object and **constructing** it are separate responsibilities.

### 42. Explain IOC (Inversion of control) ?

**Answer:** Inversion of Control is a broad principle in which control over part of the program - object creation, lifetime management, or the flow of execution - is **transferred from your code to a framework or container**. It is often summarised as the Hollywood principle: *"Don't call us, we'll call you."*

**Forms of IoC:**
- **Dependency Injection** - the container creates and supplies dependencies.
- **Service Locator** - code requests dependencies from a central registry.
- **Events, delegates and callbacks** - the framework invokes your handlers.
- **Template Method** - a base class controls the algorithm and calls your overrides.
- **Frameworks** - ASP.NET Core creates controllers, invokes actions and runs middleware; you never write the request-processing loop.

**Follow-up to expect:** DI vs IoC (DI is one implementation of IoC).

### 43. Explain Dependency Injection with an example?

**Answer:** Dependency Injection is a technique - and the most common implementation of IoC - in which a class **receives its dependencies from the outside**, usually from a container, instead of creating them itself.

**Types of injection:**
- **Constructor injection** (preferred) - for required dependencies; keeps them immutable and explicit.
- **Property (setter) injection** - for optional dependencies; not supported by the built-in .NET container (Autofac supports it).
- **Method injection** - when a dependency is needed for a single call, e.g. `[FromServices]` on an action parameter.

```csharp
public interface IEmailSender { Task SendAsync(string to, string body); }
public class SmtpEmailSender : IEmailSender
{
    public Task SendAsync(string to, string body) => Task.CompletedTask;
}

public class RegistrationService(IEmailSender email, ILogger<RegistrationService> log)
{
    public async Task RegisterAsync(string userEmail)
    {
        log.LogInformation("Registering {Email}", userEmail);
        await email.SendAsync(userEmail, "Welcome!");
    }
}

// Program.cs
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<RegistrationService>();

app.MapPost("/register", (string email, RegistrationService svc) => svc.RegisterAsync(email));
```

**Service lifetimes:**

| Lifetime | Instance created | Typical use |
|---|---|---|
| `Transient` | Every time it is requested | Lightweight, stateless services |
| `Scoped` | Once per HTTP request | `DbContext`, unit of work, per-request services |
| `Singleton` | Once for the application lifetime | Configuration, caches, shared clients |

**Pitfalls:**
- **Captive dependency** - injecting a scoped service into a singleton keeps it alive for the whole application. ASP.NET Core scope validation detects this in Development.
- **Constructor over-injection** - many constructor parameters usually indicate an SRP violation.

**.NET 8:** **Keyed services** allow multiple implementations of one interface: `AddKeyedScoped<IPayment, PayPalPayment>("paypal")` with `[FromKeyedServices("paypal")]`.

### 44. Is SOLID, IOC and DI design pattern or principle?

**Answer:** SOLID, DIP and IoC are **principles** - they describe *what* to aim for. DI is a **pattern/technique** - it describes *how* to achieve it in code. An IoC container is a **tool** that automates DI.

| Term | Category | Description |
|---|---|---|
| **SOLID** | Principles | Five object-oriented design guidelines |
| **DIP** | Principle | Depend on abstractions, not concretions |
| **IoC** | Principle | Hand control of creation or flow to a framework |
| **DI** | Pattern / technique | Supply dependencies from outside; implements IoC and supports DIP |
| **IoC container** | Tool | Automates DI (Microsoft.Extensions.DependencyInjection, Autofac) |

### 45. Is only SOLID Enough for good code/architecture ?

**Answer:** No. SOLID is a strong foundation but not sufficient on its own, and applied dogmatically it can lead to **over-engineering** - an interface for every class and many single-method classes that add indirection without value.

**Good code and architecture also require:**
- **Other principles** - DRY, KISS, YAGNI, Law of Demeter, composition over inheritance, high cohesion and low coupling.
- **Appropriate patterns** - GoF patterns, Clean/Onion/Hexagonal architecture, CQRS, DDD for complex domains.
- **Non-functional qualities** - performance, scalability, security, observability, resilience (retries and circuit breakers with Polly), deployability.
- **Engineering practices** - automated tests, code reviews, clear naming, CI/CD, Architecture Decision Records (ADRs).
- **Pragmatism** - match the design's complexity to the size of the problem and the team.

**In practice:** "We apply SOLID where it reduces the cost of change, but we keep simple CRUD features simple rather than adding layers of abstraction they do not need."

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
