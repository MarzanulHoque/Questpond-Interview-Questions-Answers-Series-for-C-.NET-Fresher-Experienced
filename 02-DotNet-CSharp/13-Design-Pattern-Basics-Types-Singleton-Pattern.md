# Lesson 13 - Design Pattern Basics, Types, Singleton Pattern

[<- Module 2 - .NET / C#](README.md)

### Q151. What are design patterns?

Design patterns are **proven, reusable solutions to commonly recurring software design problems**. They are not finished code but templates/blueprints describing how classes and objects should collaborate. The best-known catalogue is the 23 **Gang of Four (GoF)** patterns from the 1994 book *Design Patterns: Elements of Reusable Object-Oriented Software*.

- Give a shared vocabulary ("use a Strategy here").
- Capture experience, improve maintainability and flexibility.
- Should be applied where a real problem exists, not forced in.

### Q152. Which are the different types of design patterns?

GoF patterns fall into three categories:

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** (5) | How objects are created | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** (7) | How classes/objects are composed into bigger structures | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** (11) | How objects communicate and share responsibilities | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

Beyond GoF: enterprise/architectural patterns such as Repository, Unit of Work, MVC/MVVM, CQRS, DI, Service Locator, Circuit Breaker.

### Q153. Explain structural, Behavioral and Creational design pattern?

- **Creational**: abstract and control the **instantiation** process, so code is not tied to concrete classes. Example: **Singleton** guarantees one instance; **Factory** hides `new`; **Builder** builds complex objects step by step; **Prototype** creates by cloning an existing object (`ICloneable`, `record with { }`).
- **Structural**: deal with **composition** of classes and objects. Example: **Adapter** converts one interface into another a client expects (wrapping a legacy XML service behind `IDataService`); **Decorator** adds behavior without changing the class (`BufferedStream` around `FileStream`); **Facade** gives one simple entry point to a subsystem.
- **Behavioral**: deal with **communication and responsibility** between objects. Example: **Strategy** swaps algorithms at runtime; **Observer** notifies subscribers (C# events, `IObservable<T>`); **Template Method** defines the skeleton of an algorithm in a base class and lets subclasses fill in steps; **Iterator** is `IEnumerable`/`yield`.

```csharp
// Adapter (structural)
public interface IPaymentGateway { void Pay(decimal amount); }
public class LegacyPayPal { public void SendPayment(double amt) { } }
public class PayPalAdapter(LegacyPayPal legacy) : IPaymentGateway
{
    public void Pay(decimal amount) => legacy.SendPayment((double)amount);
}

// Template Method (behavioral)
public abstract class DataImporter
{
    public void Import() { var d = Read(); Validate(d); Save(d); }   // fixed skeleton
    protected abstract string Read();
    protected virtual void Validate(string d) { }
    protected abstract void Save(string d);
}
```

### Q154. Explain Singleton Pattern and the use of the same?

Singleton is a creational pattern that ensures **a class has only one instance and provides a global point of access to it**.

How: private constructor, a static field holding the single instance, and a static property/method returning it; usually `sealed`.

Uses:
- Shared resources where one instance makes sense: configuration/settings, logger, cache, connection pool manager, hardware access (printer spooler), in-memory lookup data.
- Expensive objects you want to create once.

Cautions: it is global state, hides dependencies, makes unit testing harder and must be thread-safe. In modern .NET, prefer registering a normal class with **`AddSingleton<T>()`** in the DI container, which gives one instance per container while keeping the class testable.

### Q155. How did you implement singleton pattern?

Several ways, in order of evolution:

```csharp
// 1. Basic (NOT thread-safe) - two threads can both see null and create two instances
public sealed class Logger
{
    private static Logger? _instance;
    private Logger() { }
    public static Logger Instance => _instance ??= new Logger();
}

// 2. Eager / static initialization (thread-safe, simple)
public sealed class Logger
{
    public static Logger Instance { get; } = new Logger();
    static Logger() { }      // explicit static ctor removes 'beforefieldinit' -> less eager
    private Logger() { }
}

// 3. Lock (thread-safe, lazy) - see Q158
// 4. Double-checked locking - see Q159
// 5. Lazy<T> (recommended) - see Q160
```

In an application with DI: write a normal class and register `builder.Services.AddSingleton<ILogger, Logger>();`.

### Q156. Can we use Static class rather than using a private constructor?

You can if you only need a set of utility methods with no state or abstraction, but a static class is **not** a Singleton. With a static class you lose:

- The ability to implement interfaces and inherit (static classes are `sealed abstract`), so no polymorphism.
- Passing it as a parameter or injecting it via DI; mocking it in tests.
- Lazy creation control (statics initialize when the type is first touched).
- Disposal and instance state lifecycle.

So: stateless helpers (`Math`, extension methods) = static class. A shared object with state, an interface or DI needs = Singleton (or DI singleton lifetime).

### Q157. Static vs Singleton pattern?

| | Static class | Singleton |
|---|---|---|
| Instance | No instance at all | Exactly one object instance |
| Interfaces / inheritance | Cannot implement interfaces or inherit | Can implement interfaces, can inherit from a base class |
| Pass as parameter / DI | No | Yes |
| Unit testing / mocking | Hard | Possible through an interface |
| Initialization | When the type is first accessed (by the CLR) | Can be lazy and controlled (`Lazy<T>`) |
| Polymorphism | No | Yes |
| Memory | Static fields on the high-frequency heap / static storage | Object on the managed heap (static reference to it) |
| Disposal | Not possible | Can implement `IDisposable` |
| Use for | Stateless utility/helper methods | Shared stateful service |

### Q158. How did you implement thread safety in Singleton?

Options:

1. **lock** around creation (simple but every call takes the lock):

```csharp
public sealed class Logger
{
    private static Logger? _instance;
    private static readonly object _sync = new();
    private Logger() { }
    public static Logger Instance
    {
        get
        {
            lock (_sync)
            {
                return _instance ??= new Logger();
            }
        }
    }
}
```

2. **Double-checked locking** to avoid locking after creation (Q159).
3. **Static initializer**: the CLR guarantees static initialization is thread-safe (Q155 option 2).
4. **`Lazy<T>`**: thread-safe by default (Q160). Recommended.
5. **Nested holder class** (Q161).

In .NET 9+ you can use the new `System.Threading.Lock` type instead of `object` for the lock.

### Q159. What is double null check in Singleton?

Double-checked locking checks for `null` **once outside the lock** (fast path, no locking once created) and **again inside the lock** (because another thread may have created the instance while this thread was waiting for the lock).

```csharp
public sealed class Logger
{
    private static volatile Logger? _instance;      // volatile: safe publication
    private static readonly object _sync = new();
    private Logger() { }

    public static Logger Instance
    {
        get
        {
            if (_instance is null)                  // 1st check: avoid lock cost
            {
                lock (_sync)
                {
                    if (_instance is null)          // 2nd check: another thread may have created it
                        _instance = new Logger();
                }
            }
            return _instance;
        }
    }
}
```

- Without the inner check, two threads that passed the outer check would both create an instance.
- `volatile` prevents a thread from seeing a reference to a partially constructed object under weaker memory models. On .NET's x86/x64 memory model it usually works without it, but `volatile` is the correct, portable choice. It is easy to get wrong, which is why `Lazy<T>` is preferred.

### Q160. Can Singleton pattern code be made easy with Lazy keyword?

Yes. `Lazy<T>` (a class, not a keyword) gives lazy, thread-safe creation in one line. By default it uses `LazyThreadSafetyMode.ExecutionAndPublication`, which internally does the locking/double-checking for you.

```csharp
public sealed class Logger
{
    private static readonly Lazy<Logger> _lazy = new(() => new Logger());
    public static Logger Instance => _lazy.Value;     // created on first access only
    private Logger() { }
}
```

- `_lazy.IsValueCreated` tells whether the instance exists.
- Thread-safety modes: `ExecutionAndPublication` (default, one creation), `PublicationOnly` (several threads may create, first one wins), `None` (not thread-safe, fastest).
- Note: if the factory throws, `Lazy<T>` caches the exception in the default mode.

### Q161. Can we rid of this double null check code?

Yes, in three ways that all rely on the CLR's thread-safe type initialization:

1. **`Lazy<T>`** (Q160) - the cleanest and most common answer.
2. **Static readonly field / property initializer** (eager, Q155 option 2).
3. **Nested holder class** - fully lazy without locks: the nested class's static field is initialized only when `Instance` is first accessed.

```csharp
public sealed class Logger
{
    private Logger() { }
    public static Logger Instance => Holder.Instance;

    private static class Holder
    {
        static Holder() { }                       // prevents beforefieldinit
        internal static readonly Logger Instance = new();
    }
}
```

4. Or skip hand-written singletons entirely and use `services.AddSingleton<T>()`.

---

[<- Back to Module 2 - .NET / C#](README.md)
