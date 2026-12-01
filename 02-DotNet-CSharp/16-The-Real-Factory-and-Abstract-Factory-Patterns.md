# Lesson 16 - The Real Factory and Abstract Factory Patterns

[<- Module 2 - .NET / C#](README.md)

### Q184. The real Factory pattern?

The "real" GoF **Factory Method** pattern: *define an interface for creating an object, but let subclasses decide which class to instantiate*. Creation is deferred to subclasses through an overridable (abstract/virtual) **factory method**, instead of a `switch` in one central class.

Participants: **Product** (interface), **ConcreteProduct**, **Creator** (declares the factory method and often has business logic that uses the product), **ConcreteCreator** (overrides the factory method).

```csharp
// Product
public interface IDocument { void Open(); }
public class PdfDocument  : IDocument { public void Open() => Console.WriteLine("PDF"); }
public class WordDocument : IDocument { public void Open() => Console.WriteLine("Word"); }

// Creator
public abstract class DocumentApp
{
    protected abstract IDocument CreateDocument();      // the factory method

    public void NewDocument()                            // logic that uses the product
    {
        var doc = CreateDocument();
        doc.Open();
    }
}

// Concrete creators
public class PdfApp  : DocumentApp { protected override IDocument CreateDocument() => new PdfDocument(); }
public class WordApp : DocumentApp { protected override IDocument CreateDocument() => new WordDocument(); }

DocumentApp app = new PdfApp();
app.NewDocument();   // PDF
```

Real .NET examples: `DbProviderFactory.CreateConnection()`, `WebRequest.Create()`, `IHttpClientFactory.CreateClient()` (more a factory than factory method), `Stream` subclasses.

### Q185. Factory Method vs Factory pattern?

"Factory pattern" in day-to-day talk usually means the **Simple Factory** (one class with a `switch` that returns an interface). "Factory Method" is the GoF pattern.

| | Simple Factory ("Factory pattern") | Factory Method (GoF) |
|---|---|---|
| Mechanism | One class/static method with conditional logic | Abstract/virtual method overridden in subclasses |
| Who decides the type | The factory, based on a parameter | The subclass (inheritance + polymorphism) |
| Adding a new product | Edit the factory's `switch` (violates OCP) | Add a new creator subclass (OCP-friendly) |
| Classes involved | Factory + products | Creator hierarchy + product hierarchy |
| GoF pattern? | No, an idiom | Yes |

### Q186. How are new behaviors created in FP?

In the Factory Method pattern, new behavior is added **by extension, not modification**:

1. Create a new **ConcreteProduct** implementing the product interface (e.g. `ExcelDocument : IDocument`).
2. Create a new **ConcreteCreator** subclass that overrides the factory method to return it (`ExcelApp : DocumentApp`).

No existing class is edited, so the pattern follows the Open/Closed Principle. A subclass can also override the factory method to add behavior around creation (decorate, cache, configure) while reusing the base creator's algorithm.

```csharp
public class ExcelDocument : IDocument { public void Open() => Console.WriteLine("Excel"); }
public class ExcelApp : DocumentApp { protected override IDocument CreateDocument() => new ExcelDocument(); }
```

### Q187. What is Abstract Factory Pattern?

Abstract Factory provides **an interface for creating families of related or dependent objects without specifying their concrete classes**. Each concrete factory creates a consistent set of products that are meant to be used together.

Classic examples: UI themes (Windows vs Mac buttons and checkboxes), database providers (SqlConnection + SqlCommand vs NpgsqlConnection + NpgsqlCommand, as in ADO.NET's `DbProviderFactory`), or customer tiers that need a matching discount and a matching invoice format.

```csharp
// Products
public interface IButton   { void Render(); }
public interface ICheckBox { void Render(); }
public class WinButton   : IButton   { public void Render() => Console.WriteLine("Win button"); }
public class WinCheckBox : ICheckBox { public void Render() => Console.WriteLine("Win checkbox"); }
public class MacButton   : IButton   { public void Render() => Console.WriteLine("Mac button"); }
public class MacCheckBox : ICheckBox { public void Render() => Console.WriteLine("Mac checkbox"); }

// Abstract factory
public interface IUiFactory
{
    IButton CreateButton();
    ICheckBox CreateCheckBox();
}

// Concrete factories: each produces a consistent family
public class WinUiFactory : IUiFactory
{
    public IButton CreateButton() => new WinButton();
    public ICheckBox CreateCheckBox() => new WinCheckBox();
}
public class MacUiFactory : IUiFactory
{
    public IButton CreateButton() => new MacButton();
    public ICheckBox CreateCheckBox() => new MacCheckBox();
}

// Client depends only on abstractions
public class LoginForm(IUiFactory ui)
{
    public void Draw() { ui.CreateButton().Render(); ui.CreateCheckBox().Render(); }
}

// Choose the family once (e.g. at startup / via DI)
IUiFactory factory = OperatingSystem.IsWindows() ? new WinUiFactory() : new MacUiFactory();
new LoginForm(factory).Draw();
```

Benefit: guarantees products from the same family are used together and makes switching families a one-line change. Drawback: adding a **new product type** (e.g. `ITextBox`) means changing the abstract factory interface and every concrete factory.

### Q188. Does Abstract Factory Pattern use FP inside?

Yes, usually. Each `CreateXxx()` method in an abstract factory is effectively a **factory method**: it is declared abstractly in the factory interface and implemented by each concrete factory subclass, which decides the concrete product. GoF itself notes that Abstract Factories are often implemented with Factory Methods (and sometimes with Prototype). The difference is the focus: Factory Method creates **one product** via inheritance; Abstract Factory creates a **family of products** via an object (composition) that the client holds.

### Q189. Explain Simple Factory Pattern?

Simple Factory is a **single class (often with a static method) that encapsulates object creation and returns an abstraction, choosing the concrete type based on an input parameter**. It is the most common "factory" seen in code, but not a GoF pattern.

```csharp
public interface INotifier { void Send(string msg); }
public class EmailNotifier : INotifier { public void Send(string m) { } }
public class SmsNotifier   : INotifier { public void Send(string m) { } }

public static class NotifierFactory
{
    public static INotifier Create(string channel) => channel switch
    {
        "email" => new EmailNotifier(),
        "sms"   => new SmsNotifier(),
        _ => throw new NotSupportedException(channel)
    };
}
```

Pros: simple, centralizes creation, clients are decoupled from concrete classes. Cons: the `switch` must be edited for every new type (violates OCP) and the factory can grow large.

### Q190. Simple Factory vs Factory (Factory Method) vs Abstract Factory?

| | Simple Factory | Factory Method | Abstract Factory |
|---|---|---|---|
| Intent | Centralize creation of one product based on a parameter | Let subclasses decide which single product to create | Create families of related products |
| Mechanism | One class, conditional logic (`switch`/`if`) | Inheritance: abstract method overridden by subclasses | Composition: client holds a factory object with several create methods |
| Products created | One product (many variants) | One product per creator | Several related products per factory |
| Adding a new variant | Modify the factory (breaks OCP) | Add a new creator subclass | Add a new concrete factory |
| Adding a new product type | Add a new factory or method | Add a new creator hierarchy | Change the interface and all factories |
| Complexity | Lowest | Medium | Highest |
| GoF pattern | No (idiom) | Yes (creational) | Yes (creational) |
| .NET example | `Enum` switch helper in your code | `DbProviderFactory.CreateConnection()` in each provider | `DbProviderFactory` as a whole (connection, command, parameter for one provider) |

### Q191. How to remove IF conditions from Simple Factory?

Replace the `switch`/`if` chain with a **lookup** so adding a type does not mean editing branching logic:

1. **Dictionary of creators** (key to `Func<T>`), possibly populated at startup.
2. **DI container with keyed services** (.NET 8) - the container is the lookup.
3. **Reflection / convention**: map the key to a type name and use `Activator.CreateInstance`, or scan the assembly for implementations with an attribute or a `Key` property (plugin style).
4. **Polymorphism**: let each implementation say whether it handles a key (`CanHandle`) and inject `IEnumerable<T>`.

```csharp
// 1. Dictionary-based factory
public static class NotifierFactory
{
    private static readonly Dictionary<string, Func<INotifier>> _creators = new(StringComparer.OrdinalIgnoreCase)
    {
        ["email"] = () => new EmailNotifier(),
        ["sms"]   = () => new SmsNotifier(),
    };

    public static void Register(string key, Func<INotifier> creator) => _creators[key] = creator;

    public static INotifier Create(string key) =>
        _creators.TryGetValue(key, out var create) ? create() : throw new NotSupportedException(key);
}

// 2. .NET 8 keyed services
builder.Services.AddKeyedTransient<INotifier, EmailNotifier>("email");
builder.Services.AddKeyedTransient<INotifier, SmsNotifier>("sms");
// resolve: sp.GetRequiredKeyedService<INotifier>(channel)

// 3. Reflection / convention ("Email" -> "MyApp.EmailNotifier")
INotifier CreateByName(string key) =>
    (INotifier)Activator.CreateInstance(Type.GetType($"MyApp.{key}Notifier", throwOnError: true)!)!;

// 4. Polymorphic selection with IEnumerable<T>
public interface IChannelNotifier : INotifier { string Channel { get; } }
public class NotifierResolver(IEnumerable<IChannelNotifier> all)
{
    public INotifier For(string channel) => all.Single(n => n.Channel == channel);
}
```

With options 2 to 4, adding a new notifier means adding a new class (and a registration), with no edits to existing conditional code, so the factory follows OCP.

---

[<- Back to Module 2 - .NET / C#](README.md)
