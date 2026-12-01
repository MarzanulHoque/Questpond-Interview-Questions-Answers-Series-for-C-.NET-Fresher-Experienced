# Part 5: Factory and Abstract Factory Pattern Continued (Q68-75)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 68. The real Factory pattern ?

**Answer:** The "real" GoF pattern is **Factory Method**: *"Define an interface for creating an object, but let subclasses decide which class to instantiate."* The base (creator) class contains the logic that **uses** the product and calls an **abstract factory method**; each subclass overrides that method to create its own product.

**Why / when:** When a base class or framework controls a workflow but the exact object it works with must be supplied by derived classes.

**How:**

```csharp
// Product
public interface IDocument { void Open(); }
public class PdfDocument  : IDocument { public void Open() => Console.WriteLine("PDF"); }
public class WordDocument : IDocument { public void Open() => Console.WriteLine("Word"); }

// Creator
public abstract class DocumentApp
{
    protected abstract IDocument CreateDocument();   // the factory method

    public void NewDocument()                        // shared logic uses the product
    {
        var doc = CreateDocument();
        doc.Open();
    }
}

// Concrete creators
public class PdfApp  : DocumentApp { protected override IDocument CreateDocument() => new PdfDocument(); }
public class WordApp : DocumentApp { protected override IDocument CreateDocument() => new WordDocument(); }

// Client
DocumentApp app = new PdfApp();
app.NewDocument();
```

**Key points:**
- Participants: **Product**, **ConcreteProduct**, **Creator**, **ConcreteCreator**.
- No `if`/`switch` - polymorphism selects the product, so new products follow OCP.

**Trade-off:** Every new product requires a new creator subclass, which increases the number of classes.

### 69. Factory Method VS Factory pattern ?

**Answer:** "Factory pattern" is commonly used loosely to mean the **Simple Factory** - one class with a method that switches on a parameter. **Factory Method** is the GoF pattern in which **subclasses override a method** to decide what to create.

| Aspect | Simple Factory ("Factory pattern") | Factory Method (GoF) |
|---|---|---|
| Mechanism | One class with conditional logic | Inheritance: subclass overrides the creation method |
| Adding a product | Modify the factory (violates OCP) | Add a new creator subclass (follows OCP) |
| GoF pattern | No - an idiom | Yes |
| Complexity | Very simple | More classes |
| Typical use | Select an implementation by key or configuration | Frameworks where the base class controls the flow |

### 70. How are new behaviors created in Factory pattern ?

**Answer:** By **adding new classes rather than modifying existing ones**:

1. Create a new **concrete product** implementing the product interface (e.g. `ExcelDocument : IDocument`).
2. With Factory Method, create a new **concrete creator** that overrides the factory method (`ExcelApp : DocumentApp`).
3. Existing client and creator code remains unchanged - the Open/Closed Principle in practice.

**Note:** With a Simple Factory you must also add a new `case` to the switch, unless the conditionals are replaced with a registration mechanism (Q75).

### 71. What is Abstract Factory Pattern ?

**Answer:** Abstract Factory provides **an interface for creating families of related or dependent objects without specifying their concrete classes**. It guarantees that products from the same family are used together.

**Why / when:** When the system must work with several interchangeable families of objects - UI themes, database providers, cloud providers - and must not mix products from different families.

**How:**

```csharp
// Abstract products
public interface IButton   { void Render(); }
public interface ICheckbox { void Render(); }

// Abstract factory
public interface IUiFactory
{
    IButton CreateButton();
    ICheckbox CreateCheckbox();
}

// Family 1: Light theme
public class LightButton   : IButton   { public void Render() => Console.WriteLine("Light button"); }
public class LightCheckbox : ICheckbox { public void Render() => Console.WriteLine("Light checkbox"); }
public class LightUiFactory : IUiFactory
{
    public IButton CreateButton()     => new LightButton();
    public ICheckbox CreateCheckbox() => new LightCheckbox();
}

// Family 2: Dark theme
public class DarkButton   : IButton   { public void Render() => Console.WriteLine("Dark button"); }
public class DarkCheckbox : ICheckbox { public void Render() => Console.WriteLine("Dark checkbox"); }
public class DarkUiFactory : IUiFactory
{
    public IButton CreateButton()     => new DarkButton();
    public ICheckbox CreateCheckbox() => new DarkCheckbox();
}

// Client works with any family
public class LoginScreen(IUiFactory ui)
{
    public void Draw() { ui.CreateButton().Render(); ui.CreateCheckbox().Render(); }
}
```

**In .NET:** `DbProviderFactory` is an Abstract Factory - it creates a matching `DbConnection`, `DbCommand` and `DbParameter` for SQL Server, Oracle or another provider.

**Trade-off:** Adding a new **family** is easy (a new factory class). Adding a new **product type** (e.g. `ITextBox`) requires changing the factory interface and every concrete factory.

### 72. Does Abstract Factory Pattern use FP inside ?

**Answer:** Yes, typically. Each `CreateXxx()` method on an abstract factory is a **factory method**, implemented by each concrete factory. Abstract Factory can be viewed as a **group of related factory methods behind one interface**.

**Key points:**
- It can alternatively be implemented with the **Prototype** pattern (cloning preconfigured instances), but factory methods are the classic approach.
- Concrete factories are often **singletons**, since one instance per family is sufficient.

### 73. Explain Simple Factory Pattern ?

**Answer:** A Simple Factory is **a single class, often static, with a method that returns different implementations of an interface based on a parameter**, usually through `if`/`switch`. It centralises creation but is **not one of the GoF patterns**.

**How:**

```csharp
public enum ShapeType { Circle, Square }

public static class ShapeFactory
{
    public static IShape Create(ShapeType type) => type switch
    {
        ShapeType.Circle => new Circle(),
        ShapeType.Square => new Square(),
        _ => throw new ArgumentOutOfRangeException(nameof(type))
    };
}
```

**Trade-offs:**
- **Pros:** very simple, hides concrete classes, single place for creation logic.
- **Cons:** violates OCP - every new type requires editing the switch - and the factory can grow large.

**In practice:** It is perfectly adequate when the set of types is small and stable; refactor to a registration-based factory (Q75) when types are added frequently.

### 74. Simple Factory vs Factory (Factory Method) vs Abstract Factory ?

**Answer:** All three encapsulate object creation; they differ in mechanism and in how many related products they create.

| Aspect | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Intent | Centralise creation of one product type | Let subclasses decide which product to create | Create **families** of related products |
| Mechanism | One class with `if`/`switch` | Inheritance and an overridden method | Interface with several create methods; one factory per family |
| Products created | One product type, many variants | One product per creator | Several related products |
| OCP | Violated (edit the switch) | Followed (add a subclass) | Followed for new families; violated for new product types |
| GoF pattern | No (idiom) | Yes | Yes |
| Example | `NotifierFactory.Create("sms")` | `PdfApp.CreateDocument()` | `DarkUiFactory` -> `DarkButton` + `DarkCheckbox` |
| Complexity | Low | Medium | Higher |

**Summary:** Simple Factory - one method decides. Factory Method - subclasses decide. Abstract Factory - one factory creates a whole family of products.

### 75. How to remove IF conditions from Simple Factory?

**Answer:** Replace the conditional logic with a **lookup**: a dictionary that maps keys to creators, populated through registration, dependency injection or reflection. Adding a new type then means adding a registration rather than editing a `switch`, which satisfies OCP.

**Option 1 - Dictionary of creators:**

```csharp
public static class NotifierFactory
{
    private static readonly Dictionary<string, Func<INotifier>> _map = new(StringComparer.OrdinalIgnoreCase)
    {
        ["email"] = () => new EmailNotifier(),
        ["sms"]   = () => new SmsNotifier(),
    };

    public static void Register(string key, Func<INotifier> creator) => _map[key] = creator;

    public static INotifier Create(string key) =>
        _map.TryGetValue(key, out var create) ? create() : throw new ArgumentException($"Unknown: {key}");
}
```

**Option 2 - Let DI collect all implementations:**

```csharp
public interface INotifier { string Channel { get; } void Send(string message); }

builder.Services.AddTransient<INotifier, EmailNotifier>();
builder.Services.AddTransient<INotifier, SmsNotifier>();   // new channel = new class + one registration

public class NotifierFactory(IEnumerable<INotifier> notifiers)
{
    private readonly Dictionary<string, INotifier> _byChannel = notifiers.ToDictionary(n => n.Channel);
    public INotifier Create(string channel) => _byChannel[channel];
}
```

**Option 3 - Keyed services (.NET 8), with no custom factory:**

```csharp
builder.Services.AddKeyedTransient<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedTransient<INotifier, SmsNotifier>("sms");
// Resolve with sp.GetRequiredKeyedService<INotifier>(channel) or [FromKeyedServices("sms")] INotifier notifier
```

**Option 4 - Reflection or configuration:** read the type name from configuration and create it with `Activator.CreateInstance(Type.GetType(typeName)!)`, or scan the assembly for implementations. This is the most flexible but loses compile-time safety.

**In practice:** "I prefer the DI-based approach or keyed services - each new implementation is a new class plus one registration, and the factory itself never changes."

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
