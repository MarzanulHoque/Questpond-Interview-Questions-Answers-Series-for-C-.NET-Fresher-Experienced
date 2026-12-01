# Part 6 - Answering the most asked Question "Abstract classes vs Interface"

[<- Module 2 - .NET / C#](README.md)

### Q63. Difference between Abstract Class & Interfaces?

**An abstract class is a half-defined parent class for related types: it shares code and state and enforces some members (an "is-a" relationship, single inheritance). An interface is a pure contract that defines a capability any class can implement (a "can-do" relationship, multiple inheritance).**

Classic interview answer in one line: *"Abstract class is a half-defined parent class used for code reuse in a family of related classes; interface is a contract/standard that a class must follow. Abstract class is for inheritance, interface is for implementation."*

| Aspect | Abstract class | Interface |
|---|---|---|
| Purpose / relationship | "Is-a" - common base for related classes | "Can-do" - contract/capability, even for unrelated classes |
| Keyword | `abstract class` / `: Base` | `interface` / `: IContract` |
| Multiple inheritance | No - one base class only | Yes - implement many interfaces |
| Implementation | Abstract and concrete members | Classic: declarations only. C# 8+: default, private, static members allowed |
| Fields / state | Instance fields allowed | No instance fields (static fields allowed C# 8+) |
| Constructors | Yes (run when derived class is created) | No |
| Access modifiers | Any (`public`, `protected`, `private`...) | Classic: implicitly public, no modifiers. C# 8+: modifiers allowed, default is public |
| Implementing members | `override` keyword required | Implement normally (or explicitly, `void IFoo.Bar()`) |
| Static members | Yes | Yes (C# 8+), `static abstract` (C# 11) |
| Instantiation | No | No |
| Struct support | Structs can't inherit classes | Structs can implement interfaces |
| Adding a new member later | Add a concrete method - non-breaking | Breaks implementers, unless a default implementation is provided (C# 8+) |
| Performance | Slightly faster virtual calls (historically) | Interface dispatch; difference is negligible today |
| Typical use | Template Method pattern, shared base logic (e.g. `Stream`, `DbContext`-style bases, `ControllerBase`) | DI, testing, plugins (`IDisposable`, `IEnumerable<T>`, `ILogger<T>`, repositories) |

```csharp
// Interface = capability contract
public interface IExportable { byte[] Export(); }

// Abstract class = shared base for a family
public abstract class Report
{
    public string Title { get; }
    protected Report(string title) => Title = title;           // constructor + state

    public string Render() => $"{Title}\n{BuildBody()}";       // shared logic (template method)
    protected abstract string BuildBody();                     // children must implement
}

public class SalesReport : Report, IExportable                 // 1 base class + N interfaces
{
    public SalesReport() : base("Sales") { }
    protected override string BuildBody() => "Total: 1000";
    public byte[] Export() => System.Text.Encoding.UTF8.GetBytes(Render());
}
```

**When to use which:**
- Use an **abstract class** when related classes share code/state and you want to enforce a common skeleton, and when you need constructors, fields or non-public members.
- Use an **interface** when you define a capability that unrelated classes may provide, need multiple inheritance, want loose coupling for DI/unit testing, or are defining a public API contract.
- Often both: an interface for the contract (`IRepository<T>`) plus an abstract base class that partially implements it (`RepositoryBase<T>`) for reuse.

**Modern note (C# 8+):** default interface methods blur the line, but the core differences remain - interfaces still cannot hold instance state or constructors, and a class still has only one base class. Interviewers usually expect the classic distinctions, followed by a mention of C# 8 default/private interface members.

---

[<- Back to Module 2 - .NET / C#](README.md)
