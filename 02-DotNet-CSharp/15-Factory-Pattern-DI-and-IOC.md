# Lesson 15 - Factory Pattern, DI and IOC

[<- Module 2 - .NET / C#](README.md)

### Q172. What is Factory pattern and how does it benefit?

The Factory pattern is a creational pattern that **moves object creation into a separate factory class/method, so the client asks for an object (usually through an interface) without using `new` on concrete classes**.

Benefits:
- **Loose coupling**: clients depend on interfaces, not concrete types.
- **Centralized creation logic**: one place to change when a class is added, renamed or needs new constructor arguments.
- **Hides complex creation** (configuration, pooling, caching, choosing a subtype).
- **OCP-friendly**: new products can be added with minimal changes to clients.
- Easier to test (factory can return fakes).

```csharp
public interface ICustomer { decimal Discount(); }
public class GoldCustomer   : ICustomer { public decimal Discount() => 0.10m; }
public class SilverCustomer : ICustomer { public decimal Discount() => 0.05m; }

public static class CustomerFactory
{
    public static ICustomer Create(string type) => type switch
    {
        "Gold"   => new GoldCustomer(),
        "Silver" => new SilverCustomer(),
        _ => throw new ArgumentOutOfRangeException(nameof(type))
    };
}

ICustomer c = CustomerFactory.Create("Gold");   // UI does not know GoldCustomer
```

(This is technically a **Simple Factory**; the GoF Factory Method and Abstract Factory are in Lesson 16.)

### Q173. How does centralizing object creation helps in loose coupling?

When every client calls `new GoldCustomer()`, each client is coupled to the concrete class, its namespace, its constructor signature and its lifetime. Centralizing creation means:

- Clients only know the **interface** and the **factory**; concrete classes can change freely.
- A change in creation (new constructor parameter, new subtype, switch to a cached/pooled instance) is made **in one place** instead of in every client.
- Implementations can be swapped through configuration or a DI container without recompiling clients.
- The decision "which class" (a responsibility) is separated from "using the class" (SRP).

### Q174. What is IOC and DI?

Already covered in Q96 and Q97. In short:

- **IOC** (Inversion of Control) is the **principle**: a class gives up control of creating its dependencies (or of program flow) to something external.
- **DI** (Dependency Injection) is a **technique/pattern** that implements IOC by **passing dependencies in** (constructor, property or method) instead of the class creating them.

### Q175. DI vs IOC?

| | IOC | DI |
|---|---|---|
| Type | Principle / concept | Pattern / implementation technique |
| Scope | Broad: any inversion of control (creation, flow, events) | Specific: inverting control of dependency creation |
| Ways to achieve | DI, Factory, Service Locator, events, Template Method, frameworks | Constructor, property, method injection |
| Relationship | The "what" | One "how" |
| Example | ASP.NET Core calls your controller (flow inversion) | Controller receives `IOrderService` in its constructor |

All DI is IOC, but not all IOC is DI.

### Q176. What is a service locator?

Service Locator is a pattern where a class **asks a central registry for its dependencies at runtime** (`locator.GetService<T>()`) instead of receiving them from outside. It is a form of IOC (the class does not `new` the concrete type) but the class still **pulls** the dependency.

```csharp
public class OrderService(IServiceProvider sp)
{
    public void Place(Order o)
    {
        var email = sp.GetRequiredService<IEmailSender>();   // service locator usage
        email.SendAsync(o.CustomerEmail, "Placed");
    }
}
```

In .NET, `IServiceProvider` / `HttpContext.RequestServices` used directly inside business classes is service locator usage.

### Q177. Service Locator vs DI?

| | Service Locator | Dependency Injection |
|---|---|---|
| Direction | Class **pulls** dependencies from a registry | Dependencies are **pushed** into the class |
| Dependency visibility | Hidden inside method bodies | Explicit in the constructor signature |
| Coupling | Every class depends on the locator itself | Classes depend only on their real abstractions |
| Errors | Missing registration found at runtime, at the call site | Detected when the object graph is built (`ValidateOnBuild`) |
| Testing | Must configure the locator in tests | Just pass mocks to the constructor |
| Typical use | Legacy code, framework plumbing, factories | Default for application code |

### Q178. Which is good to use Service Locator or DI?

**DI** for application code. Service Locator is widely considered an **anti-pattern** (Mark Seemann) because it hides dependencies, couples classes to the container and moves errors to runtime.

Acceptable places for a locator: composition roots and framework plumbing, factories that must create objects on demand by runtime key (`IServiceProvider` inside a factory), middleware `Invoke` resolution, legacy code where constructor injection is not possible (e.g. attributes), or `IServiceScopeFactory` inside a singleton background service to create scopes.

### Q179. Can not we use a simple class rather than interface for DI?

Yes. DI containers can inject concrete classes (`services.AddScoped<OrderService>();`), and this is still DI: the class does not create its dependency, and its lifetime is managed externally. But you lose much of the benefit:

- Consumers are coupled to a concrete type, which violates DIP.
- Swapping implementations needs code changes.
- Mocking requires `virtual` members or extra tooling (Moq can only override virtual members of a class).

Common practical stance: use interfaces at boundaries that vary or need mocking (repositories, external services, email, clock), and concrete classes for simple internal helpers, options/config objects and DTO-like services where an interface would add no value.

### Q180. Is DI a Factory Pattern?

No. They are related but different:

- **Factory** is a creational pattern: the **client calls** the factory to get an object (pull).
- **DI** is about **supplying** dependencies to an object from outside (push); the object does not call anything.
- A **DI container** internally acts like a big, configurable, generic factory (with lifetime management and auto-wiring), and factories are often registered in DI (`services.AddScoped<IShape>(sp => ...)` or `Func<T>`). But DI as a pattern is not Factory.

### Q181. So If you just centralize object creation is it Factory pattern?

Not in the strict GoF sense. Centralizing creation in a class with a `switch`/`if` that returns an interface is a **Simple Factory** (also called Static Factory), which is an idiom, not one of the 23 GoF patterns. The GoF patterns are **Factory Method** (creation deferred to subclasses via an overridable method) and **Abstract Factory** (an interface for creating families of related objects). Also, centralizing creation without returning abstractions (e.g. a "creator" that returns concrete types) gives little decoupling. See Lesson 16.

### Q182. Static DI and Dynamic DI?

These terms are not formal GoF terms; they describe **when the concrete dependency is decided**:

- **Static DI**: the mapping from abstraction to implementation is **fixed at compile time / application startup** in code. The same implementation is always injected. Example: `services.AddScoped<IEmailSender, SmtpEmailSender>();` or manually `new OrderService(new SmtpEmailSender())`. (Source-generator containers such as Jab or Pure.DI are also "static" in the sense that the graph is generated at compile time.)
- **Dynamic DI**: the implementation is **decided at runtime**, based on data, configuration or user input: reading the type name from `appsettings.json` and loading it with reflection, keyed services resolved by a runtime key, a factory delegate that picks the implementation per request, or plugins loaded from assemblies.

```csharp
// Static DI
builder.Services.AddScoped<IPaymentGateway, StripeGateway>();

// Dynamic DI - chosen at runtime
builder.Services.AddKeyedScoped<IPaymentGateway, StripeGateway>("stripe");
builder.Services.AddKeyedScoped<IPaymentGateway, PayPalGateway>("paypal");
builder.Services.AddScoped<Func<string, IPaymentGateway>>(sp =>
    key => sp.GetRequiredKeyedService<IPaymentGateway>(key));

public class CheckoutService(Func<string, IPaymentGateway> gatewayFor)
{
    public void Pay(Order o) => gatewayFor(o.PaymentMethod).Pay(o.Total);  // decided per order
}

// Dynamic DI from configuration
var typeName = config["Logger:Type"];   // e.g. "MyApp.FileLogger, MyApp"
builder.Services.AddSingleton(typeof(ILogger), Type.GetType(typeName!)!);
```

### Q183. In which scenarios to use Static DI vs Dynamic DI?

| Use Static DI when | Use Dynamic DI when |
|---|---|
| One implementation per environment/app is enough | Implementation depends on runtime data (user choice, tenant, country, payment method, file type) |
| You want compile-time safety, speed, simplicity | You need plugins/extensibility without recompiling |
| Most application services: repositories, logging, email | Multi-tenant apps, strategy selection, feature flags, A/B testing |
| Native AOT / trimming (reflection-free) | Implementation configured in a config file by operations teams |

Default to static DI; add dynamic resolution (keyed services, factory delegates) only where the choice genuinely varies at runtime. Dynamic DI costs runtime errors, reflection overhead and weaker tooling support.

---

[<- Back to Module 2 - .NET / C#](README.md)
