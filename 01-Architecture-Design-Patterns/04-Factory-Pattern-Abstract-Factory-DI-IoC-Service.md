# Part 4: Factory Pattern, Abstract Factory, DI, IoC, Service Locator (Q56-67)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 56. What is Factory pattern and how does it benefit?

**Answer:** The Factory pattern **moves object creation into a dedicated factory**. The client requests an object (usually by type or key) and receives an **interface**, without knowing or instantiating the concrete class.

**Why / when:** When the concrete type depends on input or configuration, or when construction is complex, and you do not want `new ConcreteClass()` spread through business code.

**How:**

```csharp
public interface INotifier { void Send(string message); }
public class EmailNotifier : INotifier { public void Send(string message) { /* SMTP */ } }
public class SmsNotifier   : INotifier { public void Send(string message) { /* SMS gateway */ } }

public static class NotifierFactory
{
    public static INotifier Create(string channel) => channel switch
    {
        "email" => new EmailNotifier(),
        "sms"   => new SmsNotifier(),
        _       => throw new ArgumentException($"Unknown channel: {channel}")
    };
}

// Client
INotifier notifier = NotifierFactory.Create(config["Channel"]!);
notifier.Send("Hello");
```

**Benefits:**
- **Loose coupling** - clients depend on `INotifier`, not on concrete classes.
- **Centralised creation** - constructor parameters, configuration and caching are handled in one place.
- **Extensibility** - new types are added in one place.
- **Encapsulation** - complex construction is hidden from the client.

**In practice:** "We used a factory to return the correct notification sender (Email, SMS, Push) based on the user's preference."

**Note:** The code above is strictly a **Simple Factory** (Q73). The GoF **Factory Method** delegates creation to subclasses (Q68-69).

**Follow-up to expect:** Simple Factory vs Factory Method vs Abstract Factory; is DI a factory?

### 57. How does centralizing object creation helps in loose coupling ?

**Answer:** When `new ConcreteClass()` appears in many places, every one of those places is coupled to that class and must change when it changes - a rename, a new constructor parameter, or a replacement implementation. Centralising creation in a factory or DI container means **only one place knows the concrete types**; all other code depends only on the interface.

**Benefits:**
- Implementation, constructor or configuration changes are made in **one place**.
- Clients compile against abstractions only, so they can live in separate assemblies.
- Test doubles, decorators (logging, caching) and runtime selection of implementations become possible without touching clients.

### 58. Question 174 :- What is IOC and DI ?

**Answer:** **Inversion of Control (IoC)** is the principle of transferring control over object creation and program flow to an external framework or container. **Dependency Injection (DI)** is the most common implementation of IoC: dependencies are **passed into** an object, usually through its constructor, instead of being created by the object.

**Reference:** Full IoC explanation in **Q42**; full DI example with lifetimes in **Q43**.

### 59. DI vs IOC ?

**Answer:** IoC is the general principle; DI is one specific technique for implementing it.

| Aspect | IoC | DI |
|---|---|---|
| Type | Principle | Pattern / technique |
| Scope | Broad: any inverted control (creation, flow, events) | Narrow: how dependencies are obtained |
| Implementations | DI, Service Locator, events/callbacks, Template Method, frameworks | Constructor, property and method injection |
| Relationship | The "what" | One of the "hows" |

**Key point:** All DI is IoC, but not all IoC is DI.

### 60. What is a service locator ?

**Answer:** Service Locator is a pattern in which a **central registry** holds service registrations, and classes **request their dependencies from the locator at runtime** instead of receiving them through the constructor.

**How:**

```csharp
public class OrderService
{
    public void Place(Order order)
    {
        var repo = ServiceLocator.Current.GetInstance<IOrderRepository>(); // pulled from a global locator
        repo.Save(order);
    }
}

// ASP.NET Core equivalent - an anti-pattern when used inside business classes
public class OrderService2(IServiceProvider sp)
{
    public void Place(Order order) => sp.GetRequiredService<IOrderRepository>().Save(order);
}
```

**Key points:**
- It is a form of **IoC** (the class does not `new` its dependency), but the class **pulls** dependencies; with DI they are **pushed** in.
- It is widely regarded as an **anti-pattern** for application code (Mark Seemann) because it hides dependencies. See Q62.

### 61. What is a service locator ?

**Answer:** This repeats **Q60**. A service locator is a central registry that classes query for their dependencies at runtime (`locator.GetService<T>()`). It is a form of IoC, but dependencies are **pulled and hidden** rather than **injected and visible** in the constructor.

### 62. Which is good to use Service Locator or DI ?

**Answer:** **Prefer Dependency Injection** for application and business code. Use a service locator only at **framework or composition boundaries** where constructor injection is not possible.

| Aspect | Service Locator | Dependency Injection |
|---|---|---|
| Dependencies visible | No - hidden inside method bodies | Yes - declared in the constructor |
| Failure time | Runtime, when the missing service is first requested | At startup or resolution (fails fast; `ValidateOnBuild`) |
| Coupling | Every class depends on the locator | Classes depend only on their real dependencies |
| Unit testing | Requires configuring the global locator | Pass mocks to the constructor |
| Design feedback | Hides "too many dependencies" | A long constructor exposes the SRP smell |

**Legitimate uses of `IServiceProvider` as a locator:**
- Creating a scope inside a singleton or `BackgroundService`:
  `using var scope = scopeFactory.CreateScope(); var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();`
- Factories that resolve implementations by key at runtime (largely replaced by .NET 8 keyed services).
- Middleware, legacy code and plugin systems.

### 63. Can not we use a simple class rather than interface for DI ?

**Answer:** Yes. The .NET container can inject concrete classes (`services.AddScoped<OrderService>()`), which is appropriate for classes with **a single implementation** that do not need to be mocked or replaced - application services, validators, handlers. DI still manages their creation and lifetime.

**Use an interface (or abstract class) when:**
- There are, or may be, **multiple implementations** (strategies, environment-specific implementations, decorators).
- The dependency must be **mocked** in unit tests (Moq can only mock virtual members of concrete classes).
- It is an **infrastructure boundary** - database, email, file system, external API - as DIP requires.
- It crosses layers or assemblies and you want to avoid a compile-time dependency on the implementation.

**Key point:** Injecting a concrete class gives you DI (externalised creation) but **not DIP** (decoupling from the concrete type).

### 64. Is DI a Factory Pattern?

**Answer:** No, although they are related. Both **move object creation out of the client**; they differ in **who initiates it** and in scope.

| Aspect | Factory | Dependency Injection |
|---|---|---|
| How the client gets the object | Client **calls** the factory (pull) | Container **supplies** it (push) |
| Client knows about | The factory | Only the interface |
| Scope | Creates one kind or family of objects | Builds the whole object graph; manages lifetime and disposal |
| Category | Creational design pattern | IoC technique |

**In practice:** They are often combined. A container uses factory logic internally, and you can register factory delegates (`services.AddScoped<INotifier>(sp => ...)`) or inject factories such as `Func<T>` or `IHttpClientFactory`.

### 65. So If you just centralize object creation is it Factory pattern?

**Answer:** Not in the strict GoF sense. Moving `new` calls into one class with an `if`/`switch` is a **Simple Factory** (Q73) - a common idiom, but not one of the 23 GoF patterns.

**The GoF creational patterns are defined by how creation is delegated:**
- **Factory Method** - an abstract creator declares a factory method and **subclasses override it** to decide which concrete product to create (Q68). New products are added through inheritance and polymorphism, not by editing a switch.
- **Abstract Factory** - creates **families of related objects** without specifying their concrete classes (Q71).

**Key point:** Centralising creation is the *goal*; the *pattern* is determined by the delegation mechanism.

### 66. Static DI and Dynamic DI ?

**Answer:** The terms describe **when the implementation to inject is decided**:

- **Static DI** - the mapping is fixed at startup, e.g. `services.AddScoped<IRepo, SqlRepo>()`. Every consumer receives `SqlRepo` until the code is changed and redeployed.
- **Dynamic DI** - the implementation is selected **at runtime** based on input, configuration, tenant or user choice, using factory delegates, keyed services, or a resolver.

**How:**

```csharp
// Static: fixed mapping
builder.Services.AddScoped<IPaymentGateway, StripeGateway>();

// Dynamic, option 1: factory delegate decides at resolution time
builder.Services.AddScoped<IPaymentGateway>(sp =>
{
    var tenant = sp.GetRequiredService<ITenantContext>();
    return tenant.Region == "IN"
        ? sp.GetRequiredService<RazorpayGateway>()
        : sp.GetRequiredService<StripeGateway>();
});

// Dynamic, option 2 (.NET 8): keyed services
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>("stripe");
builder.Services.AddKeyedScoped<IPaymentGateway, PayPalGateway>("paypal");

public class CheckoutService(IServiceProvider sp)
{
    public Task PayAsync(string provider, decimal amount) =>
        sp.GetRequiredKeyedService<IPaymentGateway>(provider).ChargeAsync(amount);
}
```

**Note:** Some material uses "static DI" for a hard-coded composition root and "dynamic DI" for configuration- or reflection-driven registration (e.g. reading the type name from `appsettings.json`). The underlying idea is the same: fixed versus decided at runtime.

### 67. In which scenarios to use Static DI vs Dynamic DI ?

**Answer:** Use static DI by default; use dynamic DI only when the implementation genuinely depends on runtime information.

**Static DI when:**
- There is one implementation per environment or deployment - the normal case for repositories, loggers and email senders.
- You want simplicity, startup validation and the best performance.

**Dynamic DI when:**
- The implementation depends on **runtime data** - user-selected payment provider, tenant or region, feature flags, file type (PDF or Excel exporter), A/B tests.
- **Plugin architectures** discover or load implementations at runtime.
- Implementations must be switched through **configuration** without redeployment.

**Best practice:** Keep runtime selection in **one** factory or keyed-service resolver rather than scattering `IServiceProvider` calls through the codebase, which would reintroduce the service-locator problem (Q62).

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
