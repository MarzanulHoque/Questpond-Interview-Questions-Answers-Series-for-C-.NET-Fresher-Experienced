# Part 4: Factory Pattern, Abstract Factory, DI, IoC, Service Locator (Q56-67)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 56. What is Factory pattern and how does it benefit?

**Direct answer:** The Factory pattern **moves object creation into a separate factory**, so the client asks for an object (usually by type or key) and gets back an **interface**, without knowing or `new`-ing the concrete class.

```csharp
public interface INotifier { void Send(string msg); }
public class EmailNotifier : INotifier { public void Send(string msg) { /* SMTP */ } }
public class SmsNotifier   : INotifier { public void Send(string msg) { /* SMS gateway */ } }

public static class NotifierFactory
{
    public static INotifier Create(string channel) => channel switch
    {
        "email" => new EmailNotifier(),
        "sms"   => new SmsNotifier(),
        _       => throw new ArgumentException($"Unknown channel {channel}")
    };
}

// Client
INotifier notifier = NotifierFactory.Create(config["Channel"]!);
notifier.Send("Hello");
```

**Benefits:**
- **Loose coupling**: clients depend on `INotifier`, not on concrete classes.
- **Centralised creation**: construction logic (parameters, configuration, caching) lives in one place.
- **Easy to extend**: add a new type in one place (or, with Factory Method, by adding a subclass; see Q68).
- **Hides complex construction** from the client.

Strictly speaking, the code above is a **Simple Factory** (Q73). GoF's **Factory Method** uses subclasses to decide what to create (Q68-69).

### 57. How does centralizing object creation helps in loose coupling ?

**Direct answer:** When `new ConcreteClass()` is spread across 50 places, all 50 are coupled to that class and must change when it changes (rename, new constructor parameter, replacement). Putting creation in one place (a factory or DI container) means **only that place knows the concrete types**. Everyone else knows only the interface.

- Change the implementation, its constructor or its configuration in **one place**.
- Clients compile against abstractions only, so they can live in different assemblies.
- Makes it possible to swap in test doubles, add decorators (logging, caching), or choose an implementation at runtime.

### 58. Question 174 :- What is IOC and DI ?

**Direct answer:** **IoC** is the principle of handing control over object creation and flow to an external framework or container. **DI** is the most common way to implement IoC: dependencies are *passed into* an object (usually through its constructor) instead of the object creating them.

- Full explanation of IoC: see **Q42**. Full DI example with lifetimes: see **Q43**.

### 59. DI vs IOC ?

| Aspect | IoC | DI |
|---|---|---|
| Type | Principle (concept) | Pattern/technique (an implementation) |
| Scope | Broad: any control inverted (object creation, flow, events) | Narrow: inverting how *dependencies* are obtained |
| Implementations | DI, Service Locator, events/callbacks, Template Method, frameworks | Constructor, property and method injection |
| Relationship | The "what" | One of the "hows" |

**One-liner:** All DI is IoC, but not all IoC is DI.

### 60. What is a service locator ?

**Direct answer:** Service Locator is a pattern where a **central registry** (the locator) holds service registrations, and classes **ask the locator** for their dependencies at runtime instead of receiving them through the constructor.

```csharp
public class OrderService
{
    public void Place(Order o)
    {
        // pulls its dependency from a global locator
        var repo = ServiceLocator.Current.GetInstance<IOrderRepository>();
        repo.Save(o);
    }
}

// ASP.NET Core equivalent (anti-pattern when used inside business classes)
public class OrderService2(IServiceProvider sp)
{
    public void Place(Order o) => sp.GetRequiredService<IOrderRepository>().Save(o);
}
```

- It is **IoC** (the class does not `new` the dependency), but the class still **pulls** it. With DI, dependencies are **pushed** in.
- Often called an **anti-pattern** for application code (Mark Seemann): it hides dependencies. See Q62.

### 61. What is a service locator ?

This repeats **Q60**. In short: a central registry that classes query for their dependencies at runtime (`locator.GetService<T>()`). It is a form of IoC, but dependencies are *pulled* and hidden rather than *injected* and visible in the constructor.

### 62. Which is good to use Service Locator or DI ?

**Direct answer:** **Prefer DI** for application and business code. Use Service Locator only at **framework/composition boundaries** where constructor injection is not possible.

| Aspect | Service Locator | Dependency Injection |
|---|---|---|
| Dependencies visible? | No, hidden inside method bodies | Yes, declared in the constructor |
| Failure time | Runtime (missing registration found late) | At startup/resolution (fails fast; can be validated with `ValidateOnBuild`) |
| Coupling | Every class depends on the locator itself | Classes depend only on their real dependencies |
| Unit testing | Must configure the global locator | Pass mocks to the constructor |
| SRP signal | Hides "too many dependencies" | A long constructor exposes the smell |

**Legitimate uses of a locator (`IServiceProvider`):**
- Creating a scope inside a singleton/`BackgroundService`: `using var scope = _scopeFactory.CreateScope(); scope.ServiceProvider.GetRequiredService<AppDbContext>()`.
- Factories that resolve by key at runtime (although .NET 8 keyed services reduce this need).
- Middleware `Invoke` parameters, legacy code, plugin systems.

### 63. Can not we use a simple class rather than interface for DI ?

**Direct answer:** Yes. The .NET container can inject concrete classes (`services.AddScoped<OrderService>()`), and that is fine for classes with only **one implementation** that you do not need to mock or replace (e.g. application services, validators, handlers). DI still manages creation and lifetime for you.

**But use an interface (or abstract class) when:**
- There are or may be **several implementations** (strategy, environment-specific, decorators).
- You need to **mock** it in unit tests. Moq can only mock virtual members of concrete classes.
- It is a **boundary to infrastructure** (database, email, file system, external API), as DIP requires.
- It crosses layers or assemblies and you want to avoid a compile-time dependency on the implementation.

Without an interface you get DI (externalised creation) but **not DIP** (decoupling from the concrete type).

### 64. Is DI a Factory Pattern?

**Direct answer:** No, but they are related. Both **move object creation out** of the client. They differ in **who drives it**:

| Aspect | Factory | DI |
|---|---|---|
| How the client gets the object | Client **calls** the factory (pull) | Container **gives** it to the client (push) |
| Client knows about | The factory | Nothing but the interface |
| Scope | Creates one family/kind of objects | Builds the whole object graph, manages lifetime and disposal |
| Category | Creational design pattern | IoC technique |

- An IoC container *uses* factory-like logic internally, and DI and factories often work together: register a factory delegate, `services.AddScoped<INotifier>(sp => ...)`, or inject `Func<T>` / `IHttpClientFactory`.

### 65. So If you just centralize object creation is it Factory pattern?

**Direct answer:** Not in the strict GoF sense. Putting `new` calls into one class with an `if`/`switch` is a **Simple Factory** (Q73), which is an idiom, not one of the 23 GoF patterns.

- The **GoF Factory Method** pattern means: an abstract creator declares a factory method, and **subclasses override it** to decide which concrete product to create (Q68). New products are added through **inheritance/polymorphism**, not by editing a switch.
- **Abstract Factory** creates **families of related objects** (Q71).
- So "centralising creation" is the *goal*. The *pattern* is defined by how the creation is delegated.

### 66. Static DI and Dynamic DI ?

**Direct answer:** The terms describe **when the dependency to inject is decided**:

- **Static DI**: the mapping is fixed at **startup/compile time**, e.g. `services.AddScoped<IRepo, SqlRepo>()`. Every consumer always gets `SqlRepo` until the code is changed and redeployed.
- **Dynamic DI**: the concrete implementation is chosen **at runtime** based on input, configuration, tenant, user choice and so on. Done with factory delegates, keyed services, or a factory/strategy resolver.

```csharp
// Static: fixed mapping
builder.Services.AddScoped<IPaymentGateway, StripeGateway>();

// Dynamic, option 1: factory delegate reads config/request at resolve time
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

(Some material uses "static DI" for a hard-coded composition root and "dynamic DI" for configuration/reflection-driven registration, e.g. loading the type name from `appsettings.json`. The idea is the same: fixed versus decided at runtime.)

### 67. In which scenarios to use Static DI vs Dynamic DI ?

**Static DI** when:
- There is one implementation per environment/deployment (the normal case for repositories, loggers, email senders).
- You want simplicity, startup validation and the best performance.

**Dynamic DI** when:
- The implementation depends on **runtime data**: user choice (payment provider), tenant/region, feature flags, file type (PDF/Excel exporter), A/B tests.
- **Plug-in architectures** where implementations are discovered or loaded at runtime.
- Switching implementations through **configuration** without a redeploy.

Tip: keep dynamic selection in **one** factory or keyed-service resolver instead of scattering `IServiceProvider` calls through the code (the service-locator smell from Q62).

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
