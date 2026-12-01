# Part 2: SOLID Principles (Q26-45)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 26. What is SOLID?

**In simple words:** SOLID is a set of five object-oriented design principles, collected by Robert C. Martin ("Uncle Bob"). They help you write code that is easy to maintain, extend and test.

**Real-life example:** Think of the safety rules for building a house. They do not tell you the exact design, but if you follow them, the house is easier to repair and extend later.

**Key points:**
- They fight the signs of bad design:
  - **Rigidity**: hard to change.
  - **Fragility**: one change breaks other things.
  - **Immobility**: hard to reuse.
  - **Tight coupling**: classes depend too much on each other.
- They are **principles** (guidelines), not patterns (concrete solutions). See Q44.

**Say this in the interview:** "SOLID is five object-oriented design principles from Robert C. Martin. They help avoid rigid, fragile and tightly coupled code, so the system is easier to change and test. They are guidelines, not concrete patterns."

### 27. What is the full form of SOLID?

**In simple words:** Each letter is one principle.

| Letter | Principle | One-line meaning |
|---|---|---|
| **S** | Single Responsibility Principle | A class should have only one reason to change |
| **O** | Open/Closed Principle | Open for extension, closed for modification |
| **L** | Liskov Substitution Principle | Subtypes must be usable wherever their base type is expected |
| **I** | Interface Segregation Principle | Clients should not be forced to depend on methods they do not use |
| **D** | Dependency Inversion Principle | Depend on abstractions, not concretions |

**Say this in the interview:** "S is Single Responsibility, O is Open/Closed, L is Liskov Substitution, I is Interface Segregation, and D is Dependency Inversion."

**Common mistake / tip:** Do not confuse **D**ependency **I**nversion (a principle) with **D**ependency **I**njection (a technique). See Q44.

### 28. What is the goal of SOLID ?

**In simple words:** To build software that is **loosely coupled** (parts depend little on each other), **highly cohesive** (each part is focused), easy to change and easy to test. New requirements can then be added with minimal changes to existing, working code.

**Real-life example:** A phone with a replaceable battery and SIM. You can change one part without opening the whole phone.

**Key points:**
- Lower cost of change and fewer **regressions** (old features breaking).
- Better readability and reuse.
- Makes unit testing possible (through abstractions and DI).
- Scales across a team: smaller, focused classes mean fewer merge conflicts.

**Say this in the interview:** "The goal is loosely coupled, cohesive code that is easy to change and test. When a new requirement comes, we add code instead of rewriting working code, so there are fewer regressions and less merge pain in a team."

### 29. Explain SRP with a example ?

**In simple words:** A class should have **one responsibility, which means one reason to change**. If it changes both for "business rule" reasons and for "logging format" reasons, split it.

**Real-life example:** In a hospital, the doctor treats, the pharmacist gives medicine, and the cashier takes payment. If the billing rules change, only the cashier's work changes.

**Code example - violation (one class, many jobs):**
```csharp
public class InvoiceService
{
    public decimal Calculate(Invoice inv) => inv.Lines.Sum(l => l.Qty * l.Price); // business rule
    public void SaveToDb(Invoice inv)  { /* ADO.NET code */ }                       // database job
    public void SendEmail(Invoice inv) { /* SMTP code */ }                          // email job
    public void LogError(Exception ex) { File.AppendAllText("log.txt", ex.Message); } // logging job
}
```
**Code example - fixed (one job per class):**
```csharp
public class InvoiceCalculator                       // only calculates
{
    public decimal Calculate(Invoice inv) => inv.Lines.Sum(l => l.Qty * l.Price);
}
public interface IInvoiceRepository { Task SaveAsync(Invoice inv); }          // only saves
public interface IEmailSender { Task SendAsync(string to, string body); }     // only sends email
// Logging comes from ILogger<T>
```

**Key points:**
- "Responsibility" means a **reason to change**, usually tied to one actor or stakeholder (a person or team who asks for changes). It does **not** mean "only one method".

**Say this in the interview:** "SRP says a class should have only one reason to change. For example, an InvoiceService that calculates, saves to the database, sends email and logs has four reasons to change, so I split it into a calculator, a repository, an email sender and use `ILogger` for logging."

### 30. What is the benefit of SRP ?

**In simple words:** Small, focused classes are easier to change, test and reuse.

**Real-life example:** If each kitchen worker has one task, a new dessert recipe only affects the dessert chef.

**Key points:**
- **Easier maintenance**: a change touches one small class.
- **Fewer side effects**: changing email logic cannot break calculations.
- **Testability**: small classes with few dependencies are easy to unit test.
- **Reusability**: `IEmailSender` can be reused anywhere.
- **Readability and fewer merge conflicts**: developers work in different classes.

**Say this in the interview:** "With SRP, a change touches one small class, so there are fewer side effects. Small classes are easy to unit test and reuse, like an `IEmailSender` used across modules, and the team gets fewer merge conflicts."

### 31. Explain OCP with a example ?

**In simple words:** Code should be **open for extension but closed for modification**. You add new behavior by **adding new code** (new classes), not by editing tested code. This is usually done with **abstraction** (an interface) and **polymorphism** (different classes behind the same interface), as in the Strategy pattern.

**Real-life example:** A power strip. To use a new device you plug it in. You do not rewire the strip.

**Code example - violation (every new customer type means editing this method):**
```csharp
public decimal GetDiscount(string customerType, decimal amount)
{
    if (customerType == "Regular") return amount * 0.05m;
    if (customerType == "Gold")    return amount * 0.10m;
    // adding "Platinum" means modifying this method again
    return 0;
}
```
**Code example - fixed:**
```csharp
// The abstraction: every discount follows this shape
public interface IDiscountStrategy { decimal Apply(decimal amount); }

public class RegularDiscount  : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.05m; }
public class GoldDiscount     : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.10m; }
public class PlatinumDiscount : IDiscountStrategy { public decimal Apply(decimal a) => a * 0.15m; } // new class, no edits

public class Checkout
{
    // Checkout never changes when a new discount type is added
    public decimal Total(decimal amount, IDiscountStrategy discount) => amount - discount.Apply(amount);
}
```

**Say this in the interview:** "OCP means I extend behavior by adding new classes, not by editing tested code. Instead of an if-else on customer type, I create an `IDiscountStrategy` interface with one class per discount. Adding Platinum is a new class, and the checkout code stays untouched."

**Common mistake / tip:** A growing `if/else` or `switch` on a type is the classic sign that OCP is being broken.

### 32. What is the benefit of OCP ?

**In simple words:** You can add features without touching code that already works.

**Real-life example:** Adding a new app to your phone does not require reinstalling the operating system.

**Key points:**
- Existing, tested code is not touched, so there is **less regression risk**.
- New features are **plug-ins** (new classes), which suits teams and modular releases.
- It pushes you toward abstractions, which also helps testing and DI.
- Real examples: ASP.NET Core middleware, filters, `IValidator<T>`, EF Core conventions. You extend them by adding code, not editing it.

**Say this in the interview:** "OCP lowers regression risk because working code is not edited. New features become plug-in classes. ASP.NET Core itself works this way: I add middleware or filters without changing the framework."

### 33. Can you explain LISKOV Principle and its violation ?

**In simple words:** LSP says a **subclass object must be usable wherever the base class is expected, without breaking the program**. The subclass must keep the base class's **contract** (its promises): no stronger **preconditions** (stricter input rules), no weaker **postconditions** (weaker results), no unexpected exceptions.

**Real-life example:** If a company says "any driver can drive the company car", then a new driver who cannot drive manual cars breaks that promise when given a manual car.

**Code example - classic violation, Rectangle/Square:**
```csharp
public class Rectangle
{
    public virtual int Width  { get; set; }
    public virtual int Height { get; set; }
    public int Area => Width * Height;
}
public class Square : Rectangle
{
    // A square forces width and height to stay equal
    public override int Width  { get => base.Width;  set { base.Width = value; base.Height = value; } }
    public override int Height { get => base.Height; set { base.Width = value; base.Height = value; } }
}

Rectangle r = new Square();  // used as a Rectangle
r.Width = 5;
r.Height = 10;               // also changes Width to 10
Console.WriteLine(r.Area);   // caller expects 50, gets 100: LSP broken
```

**Another common violation:** a subclass that throws for a base method.
```csharp
public class Bird { public virtual void Fly() { } }
public class Ostrich : Bird { public override void Fly() => throw new NotSupportedException(); } // breaks the promise
```
Code written against `Bird` breaks when it receives an `Ostrich`.

**Key points:**
- Signs of a violation: `if (obj is Square)` type checks, `NotImplementedException` overrides, overrides that silently do nothing.

**Say this in the interview:** "Liskov says a subclass must work anywhere its base class is used, without surprises. The classic violation is Square inheriting Rectangle: setting width and height gives the wrong area. Another is an Ostrich class throwing from `Fly()`. Type checks and `NotImplementedException` overrides are warning signs."

### 34. How can we fix LISKOV Problem ?

**In simple words:** Fix the abstraction. Build the class hierarchy around **behavior**, not around real-world "is-a". Put the shared part in a common abstraction, and split abilities into separate interfaces, so each class only promises what it can actually do.

**Real-life example:** Instead of one job title "Driver" that promises everything, use "Car driver" and "Truck driver" licences. Each person only holds the licence they can honour.

**Code example:**

```csharp
// Shared behavior: every shape has an area
public interface IShape { int Area { get; } }
public record Rectangle(int Width, int Height) : IShape { public int Area => Width * Height; }
public record Square(int Side) : IShape { public int Area => Side * Side; }   // no longer a Rectangle

// Flying is a separate ability, not part of every bird
public abstract class Bird { }
public interface IFlyingBird { void Fly(); }
public class Sparrow : Bird, IFlyingBird { public void Fly() { } }
public class Ostrich : Bird { }   // makes no promise to fly
```

**Key points:**
- Prefer **composition over inheritance** (build objects from parts instead of deep class trees) when the "is-a" relationship is doubtful.
- **Immutable** types (records whose values do not change after creation) avoid many setter-based LSP problems.

**Say this in the interview:** "I fix it by redesigning the abstraction around behavior. Rectangle and Square both implement an `IShape` interface instead of inheriting from each other. For birds, I move flying into an `IFlyingBird` interface so Ostrich does not promise something it cannot do."

### 35. Explain Interface Seggregation Principle?

**In simple words:** **Clients should not be forced to depend on methods they do not use.** Split big ("fat") interfaces into smaller, role-specific ones.

**Real-life example:** A restaurant menu split into "Veg", "Non-veg" and "Drinks". A vegetarian customer does not have to read through the meat dishes.

**Code example - violation:**
```csharp
public interface IMachine { void Print(); void Scan(); void Fax(); }  // one fat interface
public class BasicPrinter : IMachine
{
    public void Print() { }
    public void Scan() => throw new NotSupportedException();  // forced to implement, cannot
    public void Fax()  => throw new NotSupportedException();  // forced to implement, cannot
}
```
**Code example - fixed:**
```csharp
// Small, focused interfaces
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IFax     { void Fax(); }

public class BasicPrinter : IPrinter { public void Print() { } }        // only what it can do
public class MultiFunctionPrinter : IPrinter, IScanner, IFax          // picks all three
{
    public void Print() { }
    public void Scan() { }
    public void Fax() { }
}
```

**Key points:**
- .NET examples: `IEnumerable<T>`, `IReadOnlyList<T>`, `ICollection<T>`, `IList<T>`. A consumer asks only for what it needs.

**Say this in the interview:** "ISP says no class should be forced to implement methods it does not use. Instead of one `IMachine` with Print, Scan and Fax, I create `IPrinter`, `IScanner` and `IFax`, so a basic printer only implements `IPrinter`. .NET does this with `IEnumerable`, `IReadOnlyList` and `IList`."

### 36. Is there a connection between LISKOV and ISP ?

**In simple words:** Yes. A fat interface often **forces** classes to throw `NotSupportedException` for methods they cannot support, and that is an LSP violation. Splitting interfaces (ISP) removes those fake methods, so ISP often **fixes or prevents** LSP problems.

**Real-life example:** If a job description lists ten duties and a new hire can only do three, they will "fail" at the rest. Write smaller job descriptions and nobody fails.

**Key points:**
- LSP is about **correct substitutability** of implementations (they can safely replace each other).
- ISP is about **right-sized contracts**.
- `BasicPrinter` in Q35 breaks both: ISP (fat interface) and LSP (throws where the contract promises behavior).

**Say this in the interview:** "Yes. A fat interface forces classes to throw for methods they cannot support, which breaks Liskov. When I apply ISP and split the interface, each class only promises what it can do, so the LSP violation goes away. The BasicPrinter example breaks both."

### 37. Define depedency inversion?

**In simple words:** DIP has two rules:
1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
2. **Abstractions should not depend on details. Details should depend on abstractions.**

**Real-life example:** A wall socket. Your laptop (high-level) does not care which power plant (low-level) makes the electricity. Both follow the socket standard (abstraction).

**Key points:**
- **Abstraction** = an interface or abstract class that describes *what* is done, not *how*.
- **Why "inversion":** normally business logic depends on data access. With DIP, the business layer **owns the interface** (`IOrderRepository`) and the data layer **implements** it. So the source-code dependency points *against* the flow of control.

**Code example:**

```csharp
// Business layer owns the abstraction
public interface IOrderRepository { void Save(Order o); }

// Data layer depends on (implements) the business layer's interface
public class SqlOrderRepository : IOrderRepository { public void Save(Order o) { /* SQL */ } }
```

**Say this in the interview:** "DIP says high-level and low-level modules should both depend on abstractions, and details should depend on abstractions. In practice the business layer defines `IOrderRepository` and the data layer implements it, so the dependency is inverted compared to the normal flow."

### 38. What is higher level module and lower level module ?

**In simple words:** The **high-level module** holds the business rules (the "what"). The **low-level module** holds technical details (the "how").

**Real-life example:** A manager decides "send this report to the client" (high-level). Whether it goes by email, courier or fax is a detail (low-level).

**Key points:**
- **High-level module:** business policy, e.g. `OrderService`, which places orders and applies business rules.
- **Low-level module:** implementation details, e.g. `SqlOrderRepository`, `SmtpEmailSender`, `FileLogger`, HTTP clients.
- High-level modules are the most valuable and should be the most **stable** part of the system. They should not break when a detail changes (SQL Server to Cosmos DB, SMTP to SendGrid).

**Say this in the interview:** "A high-level module holds business rules, like `OrderService`. A low-level module holds technical details, like `SqlOrderRepository` or an SMTP sender. Business rules should stay stable even if we switch the database or email provider."

### 39. How does depedency inversion benefit , show with an example ?

**In simple words:** With DIP you can swap the database (or any detail) and test business code with fakes, without touching the business code.

**Real-life example:** A TV with an HDMI port can connect to any device that has HDMI. A TV with one device soldered inside cannot.

**Code example - before DIP (tight coupling):**
```csharp
public class OrderService
{
    private readonly SqlOrderRepository _repo = new SqlOrderRepository(); // depends on a detail
    public void Place(Order o) => _repo.Save(o);
}
```
- You cannot switch databases without editing `OrderService`.
- You cannot unit test without a real SQL database.

**Code example - after DIP:**
```csharp
public interface IOrderRepository { void Save(Order o); }   // abstraction, owned by the business layer

public class SqlOrderRepository      : IOrderRepository { public void Save(Order o) { /* SQL */ } }
public class InMemoryOrderRepository : IOrderRepository { public void Save(Order o) { /* list */ } } // for tests

public class OrderService
{
    private readonly IOrderRepository _repo;
    public OrderService(IOrderRepository repo) => _repo = repo;   // injected from outside
    public void Place(Order o) => _repo.Save(o);
}

// Program.cs: choose the real implementation in one place
builder.Services.AddScoped<IOrderRepository, SqlOrderRepository>();
builder.Services.AddScoped<OrderService>();
```

**Benefits:** swap implementations without touching business code, unit test with mocks or fakes, build layers in parallel, and keep business logic free of compile-time references to infrastructure.

**Say this in the interview:** "Without DIP, `OrderService` creates `SqlOrderRepository` itself, so I cannot change the database or test without SQL. With DIP, it depends on `IOrderRepository` and receives it through the constructor. Now I can use SQL in production and an in-memory fake in tests, and I only change the registration in Program.cs."

### 40. Will only Dependency inversion solve decoupling problem ?

**In simple words:** No. DIP decouples the *types* (the class uses an interface). But if the class still calls `new SqlOrderRepository()` itself, it still depends on the concrete class. You also need to **move object creation out** of the class, using a **Factory**, a **Service Locator** or, best, **Dependency Injection with an IoC container**.

**Real-life example:** You agreed to "any courier company" (interface), but you still hard-wired the phone number of one courier into your process. You are still tied to them.

**Code example:**

```csharp
// Field type is the interface (good), but "new" still ties us to SqlOrderRepository (bad)
private readonly IOrderRepository _repo = new SqlOrderRepository();
```

**Key points:**
- DIP gives you the abstraction. IoC/DI gives you decoupled *creation*. You need both for real loose coupling.

**Say this in the interview:** "No. Even if my class uses an interface, calling `new` on the concrete class keeps it coupled. I also need to move creation out, ideally with DI through an IoC container. DIP gives the abstraction; DI gives decoupled creation."

### 41. Why do developers move object creation outside high level module?

**In simple words:** Because `new` is a hard-coded dependency. The code that creates an object must know its concrete type, constructor parameters, lifetime and its own dependencies. Moving creation to a factory or DI container removes all that knowledge from business code.

**Real-life example:** A restaurant chef does not grow vegetables. A supplier delivers them. The chef can switch suppliers without changing recipes.

**Key points (moving creation outside):**
- Takes knowledge of concrete classes out of business logic, so implementations can be swapped through configuration.
- Puts construction of complex **object graphs** (objects that need other objects, which need others) in one place.
- Lets one place manage **lifetimes** (singleton/scoped/transient) and **disposal** (cleaning up resources).
- Makes unit testing possible, because mocks can be passed in.
- Respects SRP: *using* an object and *building* an object are different responsibilities.

**Say this in the interview:** "Because `new` hard-codes the concrete class. If creation moves to a factory or DI container, business code does not know concrete types, lifetimes are managed in one place, and I can pass mocks in tests. It also follows SRP, since building an object and using it are different jobs."

### 42. Explain IOC (Inversion of control) ?

**In simple words:** IoC is a **broad principle**: control over part of the program's flow (creating objects, managing their life, or calling your code) is **handed to a framework or container** instead of staying in your code. It is often called the Hollywood principle: *"Don't call us, we'll call you."*

**Real-life example:** At a restaurant you do not go into the kitchen to cook. You order, and the restaurant calls you when your food is ready.

**Forms of IoC:**
- **Dependency Injection**: the container creates and supplies dependencies.
- **Service Locator**: code asks a central registry for its dependencies.
- **Events, delegates, callbacks**: the framework calls your handler.
- **Template Method**: the base class controls the algorithm and calls your overrides.
- **Frameworks**: ASP.NET Core creates your controllers, calls your actions and runs your middleware. You never write the HTTP request loop yourself.

**Say this in the interview:** "Inversion of Control means handing control of object creation or program flow to a framework, the Hollywood principle: don't call us, we'll call you. DI is the most common form, but events, Template Method and ASP.NET Core calling my controllers are also IoC."

### 43. Explain Dependency Injection with an example?

**In simple words:** DI is a technique, and one way to implement IoC, where an object's dependencies are **given to it from outside** (usually by a container) instead of being created inside the object.

**Real-life example:** A new employee gets a laptop, ID card and email account from the IT team on day one. They do not build these themselves.

**Types of injection:**
- **Constructor injection** (preferred): for required dependencies; they stay **immutable** (cannot be changed later).
- **Property/setter injection**: for optional dependencies. The default .NET container does not support it; Autofac and others do.
- **Method injection**: when the dependency is needed for one call only, e.g. `[FromServices]` on an action parameter.

**Code example:**

```csharp
public interface IEmailSender { Task SendAsync(string to, string body); }
public class SmtpEmailSender : IEmailSender
{
    public Task SendAsync(string to, string body) => Task.CompletedTask;
}

// C# 12 primary constructor: dependencies are injected through the class header
public class RegistrationService(IEmailSender email, ILogger<RegistrationService> log)
{
    public async Task RegisterAsync(string userEmail)
    {
        log.LogInformation("Registering {Email}", userEmail);   // use the injected logger
        await email.SendAsync(userEmail, "Welcome!");           // use the injected email sender
    }
}

// Program.cs: tell the container which class to use for each interface
builder.Services.AddTransient<IEmailSender, SmtpEmailSender>();
builder.Services.AddScoped<RegistrationService>();

// The endpoint gets the service injected automatically
app.MapPost("/register", (string email, RegistrationService svc) => svc.RegisterAsync(email));
```

**Lifetimes in .NET:**

| Lifetime | Instance created | Typical use |
|---|---|---|
| `Transient` | Every time it is requested | Lightweight, stateless services |
| `Scoped` | Once per HTTP request (scope) | `DbContext`, unit of work, per-request services |
| `Singleton` | Once for the application's lifetime | Configuration, cache, shared clients |

**Say this in the interview:** "Dependency Injection means a class receives its dependencies from outside instead of creating them. I use constructor injection: `RegistrationService` asks for `IEmailSender` and `ILogger`, and I register them in Program.cs. I choose the lifetime carefully: transient, scoped per request, or singleton."

**Common mistake / tip:**
- **Captive dependency**: a scoped service injected into a singleton lives forever. ASP.NET Core's scope validation catches this in Development.
- .NET 8 added **keyed services**: `AddKeyedScoped<IPayment, PayPalPayment>("paypal")` together with `[FromKeyedServices("paypal")]`.

### 44. Is SOLID, IOC and DI design pattern or principle?

**In simple words:** SOLID and IoC are principles (what to aim for). DI is a pattern/technique (how to do it). An IoC container is a tool that does DI for you.

**Real-life example:** "Eat healthy" is a principle. "Follow this meal plan" is a technique. A meal-delivery service is the tool.

| Term | What it is |
|---|---|
| **SOLID** | **Principles**: design guidelines |
| **IoC** | **Principle**: hand control to a framework or container |
| **DIP** (the "D" in SOLID) | **Principle**: depend on abstractions |
| **DI** | **Design pattern / technique**: a concrete way to implement IoC and DIP |
| **IoC container** (Microsoft.Extensions.DependencyInjection, Autofac) | **Framework/tool** that automates DI |

**Say this in the interview:** "SOLID, IoC and DIP are principles: they say what to aim for. DI is a pattern or technique that shows how to achieve it in code. An IoC container like the built-in .NET one or Autofac is the tool that automates DI."

**Common mistake / tip:** A principle says *what* to aim for. A pattern says *how* to get there in code.

### 45. Is only SOLID Enough for good code/architecture ?

**In simple words:** No. SOLID is necessary but not enough. Used blindly it can even cause **over-engineering** (making things more complex than needed): an interface for every class, dozens of one-method classes.

**Real-life example:** Knowing traffic rules does not make you a great driver. You also need experience, a good car, a map and common sense.

**Good code and architecture also need:**
- **Other principles:** DRY (Don't Repeat Yourself), KISS (Keep It Simple), YAGNI (You Aren't Gonna Need It), Law of Demeter (talk only to close friends), composition over inheritance, high cohesion and low coupling.
- **Design and architecture patterns:** GoF patterns, Clean/Onion/Hexagonal architecture, CQRS, DDD where the domain is complex.
- **Non-functional qualities:** performance, scalability, security, observability, resilience (retries and circuit breakers with Polly), deployability.
- **Practices:** automated tests, code reviews, clear naming, CI/CD, documented decisions (ADRs, Architecture Decision Records).
- **Pragmatism:** match the design to the size of the problem and the team.

**Say this in the interview:** "No. SOLID is a good base, but overusing it leads to over-engineering. Good architecture also needs principles like DRY, KISS and YAGNI, the right patterns, non-functional qualities like security and performance, and practices like testing and CI/CD. Most of all, the design should match the size of the problem."

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
