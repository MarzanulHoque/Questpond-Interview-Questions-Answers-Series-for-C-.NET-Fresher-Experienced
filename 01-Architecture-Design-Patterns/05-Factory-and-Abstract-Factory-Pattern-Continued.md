# Part 5: Factory and Abstract Factory Pattern Continued (Q68-75)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 68. The real Factory pattern ?

**Direct answer:** The "real" GoF **Factory Method** pattern: *"Define an interface for creating an object, but let **subclasses** decide which class to instantiate."* The base (creator) class contains the logic that *uses* the product and calls an **abstract factory method**. Each subclass overrides that method to create its own product.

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

- Participants: **Product**, **ConcreteProduct**, **Creator**, **ConcreteCreator**.
- No `if`/`switch`: polymorphism selects the product.

### 69. Factory Method VS Factory pattern ?

**Direct answer:** "Factory pattern" is commonly used loosely for the **Simple Factory** (one class with a method that switches on a parameter). **Factory Method** is the GoF pattern where **subclasses override a method** to decide what to create.

| Aspect | Simple Factory ("Factory pattern") | Factory Method (GoF) |
|---|---|---|
| Mechanism | One class, conditional logic (`switch`) | Inheritance: subclass overrides creation method |
| Adding a new product | Modify the factory (breaks OCP) | Add a new creator subclass (follows OCP) |
| GoF pattern? | No, an idiom | Yes |
| Complexity | Very simple | More classes |
| Typical use | Choose an implementation by key/config | Frameworks where the base class controls the flow and subclasses supply the product |

### 70. How are new behaviors created in Factory pattern ?

**Direct answer:** By **adding new classes, not changing existing ones**:
1. Create a new **concrete product** implementing the product interface (e.g. `ExcelDocument : IDocument`).
2. In Factory Method: create a new **concrete creator** subclass that overrides the factory method (`ExcelApp : DocumentApp`).
3. Existing client and creator code stays unchanged, which is OCP in action.

In a Simple Factory you also add a new `case`, unless you remove the conditionals (Q75).

### 71. What is Abstract Factory Pattern ?

**Direct answer:** Abstract Factory provides **an interface for creating families of related or dependent objects without specifying their concrete classes**. It ensures products from the same family are used together.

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
    public IButton CreateButton() => new LightButton();
    public ICheckbox CreateCheckbox() => new LightCheckbox();
}

// Family 2: Dark theme
public class DarkButton   : IButton   { public void Render() => Console.WriteLine("Dark button"); }
public class DarkCheckbox : ICheckbox { public void Render() => Console.WriteLine("Dark checkbox"); }
public class DarkUiFactory : IUiFactory
{
    public IButton CreateButton() => new DarkButton();
    public ICheckbox CreateCheckbox() => new DarkCheckbox();
}

// Client works with any family
public class LoginScreen(IUiFactory ui)
{
    public void Draw() { ui.CreateButton().Render(); ui.CreateCheckbox().Render(); }
}
```

- Real-world examples: UI themes/OS widgets, database providers (`DbProviderFactory` creates matching `DbConnection`, `DbCommand`, `DbParameter` for SQL Server/Oracle), cloud provider SDK families.
- Adding a new **family** is easy (new factory). Adding a new **product type** (e.g. `ITextBox`) means changing every factory.

### 72. Does Abstract Factory Pattern use FP inside ?

**Direct answer:** Yes, typically. Each `CreateXxx()` method on an abstract factory is a **factory method**, and concrete factories override or implement them. Abstract Factory can be seen as a **group of related factory methods** behind one interface.

- Abstract Factory can also be implemented with Prototype (cloning) instead of factory methods, but the factory-method approach is the classic one.
- Concrete factories are often **singletons**, since one per family is enough.

### 73. Explain Simple Factory Pattern ?

**Direct answer:** A Simple Factory is **one class (often static) with a method that returns different concrete implementations of an interface based on a parameter**, usually via `if`/`switch`. It centralises creation but is **not a GoF pattern**.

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

- **Pros:** very simple, hides concrete classes, one place for creation.
- **Cons:** violates OCP (every new type edits the switch), and the factory class can grow large.

### 74. Simple Factory vs Factory (Factory Method) vs Abstract Factory ?

| Aspect | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Intent | Centralise creation of one product type | Let subclasses decide which product to create | Create **families** of related products |
| Mechanism | One class + `if`/`switch` | Inheritance + overridden method | Interface with several create methods, one concrete factory per family |
| Products created | One product (many variants) | One product per creator | Several related products |
| OCP | Violated (edit switch) | Followed (add subclass) | Followed for new families; violated for new product types |
| GoF pattern? | No (idiom) | Yes | Yes |
| Example | `NotifierFactory.Create("sms")` | `PdfApp.CreateDocument()` | `DarkUiFactory` -> `DarkButton` + `DarkCheckbox` |
| Complexity | Low | Medium | Higher |

**Memory hook:** Simple Factory = one method that decides. Factory Method = subclasses decide. Abstract Factory = a factory of factories for a whole product family.

### 75. How to remove IF conditions from Simple Factory?

**Direct answer:** Replace the conditional with a **lookup**: a dictionary that maps keys to creators, filled by registration, by reflection, or by DI. Adding a type then means adding a registration, not editing a `switch`.

**Option 1: Dictionary of creators**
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

**Option 2: Let DI collect all implementations (OCP-friendly)**
```csharp
public interface INotifier { string Channel { get; } void Send(string msg); }

builder.Services.AddTransient<INotifier, EmailNotifier>();
builder.Services.AddTransient<INotifier, SmsNotifier>();   // new channel = new class + one registration

public class NotifierFactory(IEnumerable<INotifier> notifiers)
{
    private readonly Dictionary<string, INotifier> _byChannel = notifiers.ToDictionary(n => n.Channel);
    public INotifier Create(string channel) => _byChannel[channel];
}
```

**Option 3 (.NET 8): keyed services**, which needs no custom factory at all:
```csharp
builder.Services.AddKeyedTransient<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedTransient<INotifier, SmsNotifier>("sms");
// resolve: sp.GetRequiredKeyedService<INotifier>(channel)  or  [FromKeyedServices("sms")] INotifier n
```

**Option 4: Reflection / configuration**: read the type name from config and use `Activator.CreateInstance(Type.GetType(typeName)!)`, or scan the assembly for implementations. This is flexible, but you lose compile-time safety.

Classic answer: "Use a dictionary/collection (or reflection) instead of `if`/`switch`, so new types are registered rather than coded into the factory."

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
