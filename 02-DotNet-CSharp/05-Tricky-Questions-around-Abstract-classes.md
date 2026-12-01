# Part 5 - Tricky Questions around Abstract classes and Interfaces

[<- Module 2 - .NET / C#](README.md)

### Q50. Why do we need Abstract classes?

**An abstract class defines a common base for a family of related classes: it shares common code and state, while forcing derived classes to implement specific behavior (abstract members). It represents a half-defined concept that should never be instantiated by itself.**

```csharp
public abstract class Customer
{
    public string Name { get; set; } = "";
    public void Validate()                           // shared logic
    {
        if (string.IsNullOrWhiteSpace(Name)) throw new Exception("Name required");
    }
    public abstract decimal CalculateDiscount();     // each type must define
}

public class GoldCustomer : Customer
{
    public override decimal CalculateDiscount() => 0.20m;
}
public class SilverCustomer : Customer
{
    public override decimal CalculateDiscount() => 0.10m;
}
```

- Common code (`Validate`) lives once in the parent - no duplication.
- Forces a contract (`CalculateDiscount`) on every child at compile time.
- Prevents creating a meaningless generic `Customer`.
- Classic use: Template Method pattern.

### Q51. Are Abstract methods virtual?

**Yes. Abstract methods are implicitly virtual, which is why derived classes implement them with `override`; you cannot (and don't need to) write `virtual` together with `abstract`.**

```csharp
public abstract class Shape
{
    public abstract double Area();            // implicitly virtual, no body
    // public abstract virtual double X();   // compile error
}
public class Square : Shape
{
    public double Side { get; init; }
    public override double Area() => Side * Side;
}
```

- Difference: a `virtual` method has a default body and overriding is optional; an `abstract` method has no body and overriding is mandatory (for non-abstract derived classes).

### Q52. Can we create a instance of Abstract classes?

**No. An abstract class cannot be instantiated with `new`; you can only create instances of a concrete derived class, though you can use the abstract type as a reference variable.**

```csharp
// var c = new Customer();             // CS0144: cannot create an instance of abstract type
Customer c = new GoldCustomer();       // OK - abstract type as reference
```

- Abstract classes **can** have constructors; they run when a derived class is instantiated (typically declared `protected`).

### Q53. Is it compulsory to implement Abstract methods?

**Yes, for any concrete (non-abstract) derived class - it must override every inherited abstract member, or the code won't compile. The only exception: if the derived class is itself declared `abstract`, it can leave them unimplemented for its own children.**

```csharp
public abstract class Shape { public abstract double Area(); }

public class Circle : Shape { }                    // CS0534: does not implement Shape.Area()

public abstract class Polygon : Shape { }          // OK - still abstract, passes the duty down
public class Triangle : Polygon
{
    public override double Area() => 0.5 * 3 * 4;  // must implement here
}
```

### Q54. Why simple base class replace Abstract class?

*(i.e. "Why can't a simple base class replace an abstract class?")*

**A normal base class can share code, but it cannot force children to implement a method and it can be instantiated on its own. An abstract class does both: it guarantees the contract at compile time and prevents creating a meaningless "half" object.**

| Need | Simple base class (with `virtual`) | Abstract class |
|---|---|---|
| Share common code | Yes | Yes |
| Force child to implement a method | No - `virtual` is optional to override; child may forget | Yes - compile error if not overridden |
| Prevent instantiating the parent | No - `new Customer()` compiles | Yes |
| Need a dummy default implementation | Yes (often `throw new NotImplementedException()` - fails only at runtime) | No |

```csharp
public class Customer                                  // simple base class
{
    public virtual decimal CalculateDiscount() => 0;   // dummy body
}
var c = new Customer();     // compiles, but a "generic customer" makes no business sense
```

- Key point: abstract classes move errors from **runtime to compile time** and express the design intent clearly.

### Q55. Explain interfaces and why do we need it?

**An interface is a contract that declares what members a type must provide (methods, properties, events, indexers) without (classically) providing implementation. We need interfaces for loose coupling, multiple inheritance of contracts, polymorphism across unrelated classes, dependency injection and testability.**

```csharp
public interface INotifier
{
    void Send(string to, string message);
}
public class EmailNotifier : INotifier { public void Send(string to, string m) { /* SMTP */ } }
public class SmsNotifier   : INotifier { public void Send(string to, string m) { /* SMS API */ } }

public class OrderService(INotifier notifier)        // C# 12 primary constructor
{
    public void Complete(Order o) => notifier.Send(o.Email, "Order complete");
}

// DI registration (ASP.NET Core)
builder.Services.AddScoped<INotifier, EmailNotifier>();
```

Why:
- **Loose coupling / DI**: code depends on the abstraction, not the concrete class (Dependency Inversion).
- **Testability**: swap in mocks/fakes (`Mock<INotifier>`).
- **Multiple inheritance**: a class can implement many interfaces.
- **Polymorphism across unrelated types** (`IComparable`, `IDisposable`, `IEnumerable<T>`).
- **Plugin/extensibility**: add new implementations without changing consumers.

### Q56. Can we write logic in interface?

**Classic answer: no - interfaces only contain declarations. Modern answer (C# 8 / .NET Core 3.0+): yes - interfaces can have default interface methods (DIM) with a body, plus static members and private helper methods; they still cannot have instance fields or constructors.**

```csharp
public interface ILogger
{
    void Log(string message);                                    // abstract member

    void LogError(string message) => Log($"ERROR: {Format(message)}"); // default implementation (C# 8)

    private string Format(string m) => $"{DateTime.UtcNow:o} {m}";     // private helper (C# 8)

    static ILogger Null { get; } = new NullLogger();             // static member (C# 8)
}

public class ConsoleLogger : ILogger
{
    public void Log(string message) => Console.WriteLine(message);
}

ILogger log = new ConsoleLogger();
log.LogError("Disk full");         // works - default method
// new ConsoleLogger().LogError()  // compile error: default members are only
                                   // accessible through the interface type
```

- Allowed in interfaces today: default methods, `static` methods/fields/properties, `private`/`protected`/`internal` members, `static abstract`/`static virtual` members (C# 11, generic math).
- Not allowed: instance fields, instance constructors, finalizers.
- Main purpose of DIM: evolving an interface without breaking existing implementers (API versioning). Don't use it to turn interfaces into abstract classes.
- Not available on .NET Framework (requires runtime support).

### Q57. Can we define methods as private in interface?

**Classic answer: no - interface members were implicitly public and access modifiers were not allowed. Since C# 8, yes - a private method is allowed, but it must have a body and can only be called from other (default) members inside the same interface.**

```csharp
public interface IReport
{
    string Generate() => Header() + "Body";   // default method uses private helper
    private string Header() => "== Report ==\n";
    // private void Bad();                     // error: private member must have a body
}
```

- C# 8+ also allows `protected`, `internal`, `private protected`, `sealed`, `virtual`, `abstract` and `static` modifiers on interface members.
- Members without modifiers are still `public` by default.

### Q58. If i want to change interface what's the best practice?

**Don't modify an interface that already has implementers - adding a member breaks every implementing class. Instead, create a new interface that inherits from the old one (or, in C# 8+, add the member with a default implementation).**

```csharp
public interface ICustomer
{
    void Add();
}

// Option 1 (classic, recommended): extend via a new interface
public interface ICustomerV2 : ICustomer
{
    void Update();
}
public class NewCustomer : ICustomerV2 { public void Add() { } public void Update() { } }
// Old implementers of ICustomer remain untouched

// Option 2 (C# 8+): default interface method - non-breaking
public interface ICustomer
{
    void Add();
    void Update() => throw new NotSupportedException();   // or sensible default
}
```

- Follows the **Open/Closed principle**: open for extension, closed for modification.
- Also consider the **Interface Segregation Principle** - small focused interfaces are less likely to need change.
- Alternatives: extension methods on the interface for added helper behavior; versioned interfaces in public APIs.

### Q59. Explain Multiple inheritance in Interface?

**C# doesn't allow a class to inherit from multiple classes, but a class can implement multiple interfaces and an interface can inherit from multiple interfaces. Name conflicts are resolved with explicit interface implementation.**

```csharp
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IMultiFunction : IPrinter, IScanner { void Fax(); }  // interface inherits many

public class OfficeMachine : IMultiFunction                         // class implements many
{
    public void Print() { }
    public void Scan()  { }
    public void Fax()   { }
}
```

**Same member in two interfaces - explicit implementation:**

```csharp
public interface IFile    { void Open(); }
public interface IDatabase{ void Open(); }

public class Resource : IFile, IDatabase
{
    void IFile.Open()     => Console.WriteLine("Opening file");
    void IDatabase.Open() => Console.WriteLine("Opening DB connection");
}

var r = new Resource();
((IFile)r).Open();
((IDatabase)r).Open();
```

- Why it's safe: classic interfaces carry no implementation, so there's no "diamond problem" over which code to run. With C# 8 default methods, if two base interfaces provide conflicting defaults, the compiler forces the implementing type (or a more specific interface) to resolve it ("most specific implementation" rule).

### Q60. Explain Interface Segregation principle?

**ISP (the "I" in SOLID) says clients should not be forced to depend on methods they don't use - prefer several small, role-specific interfaces over one large "fat" interface.**

Violation:

```csharp
public interface IWorker
{
    void Work();
    void Eat();
    void GetSalary();
}
public class Robot : IWorker
{
    public void Work() { }
    public void Eat() => throw new NotImplementedException();       // forced, meaningless
    public void GetSalary() => throw new NotImplementedException();
}
```

Fix - segregate:

```csharp
public interface IWorkable { void Work(); }
public interface IFeedable { void Eat(); }
public interface IPayable  { void GetSalary(); }

public class Human : IWorkable, IFeedable, IPayable { /* all three */ public void Work(){} public void Eat(){} public void GetSalary(){} }
public class Robot : IWorkable { public void Work() { } }
```

- Benefits: no empty/`NotImplementedException` methods, less coupling, changes affect fewer classes, easier mocking.
- Related to Q58: when new methods are needed for only some clients, add a new interface instead of growing the existing one.

### Q61. Can we create instance of interface?

**No. An interface has no constructor and no complete implementation, so `new IMyInterface()` is not allowed; you create an instance of a class that implements it and hold it in an interface-typed reference.**

```csharp
// IShape s = new IShape();      // CS0144: cannot create an instance of an interface
IShape s = new Circle();         // OK - interface reference to implementing object
```

- Trivia: COM interop interfaces marked with `[CoClass]` can appear to be `new`-ed, but the compiler actually creates the co-class - not a real exception.
- An anonymous implementation needs a class (C# has no anonymous classes implementing interfaces, unlike Java).

### Q62. Can we do Multiple inheritance with Abstract classes?

**No. An abstract class is still a class, and C# supports only single class inheritance, so a class can't inherit from two abstract classes. Use interfaces for multiple inheritance (a class can inherit one abstract class and implement many interfaces).**

```csharp
public abstract class Animal { }
public abstract class Machine { }

// public class RoboDog : Animal, Machine { }     // CS1721: cannot have multiple base classes

public interface IRechargeable { void Charge(); }
public class RoboDog : Animal, IRechargeable       // OK: one class + many interfaces
{
    public void Charge() { }
}
```

- Reason: avoids the **diamond problem** (ambiguity when two parents implement the same member with state/logic).
- Multilevel inheritance (A -> B -> C) with abstract classes is allowed.

---

[<- Back to Module 2 - .NET / C#](README.md)
