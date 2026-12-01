# Part 1: Basic Architecture Interview Questions (Q1-25)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 1. Explain your project architecture?

Describe the system top-down in about two minutes: the business problem, the main components, how one request flows, and how it is deployed. Adapt this template to your real project:

> "It is an HR and payroll platform. An **Angular** SPA calls an **ASP.NET Core 8 Web API** secured with **JWT**. The backend follows **Clean Architecture**: **Domain** (entities, rules), **Application** (use cases, DTOs, validation, interfaces), **Infrastructure** (EF Core, SQL Server, external services) and **API** (controllers, middleware). Dependencies point inward and are wired through the built-in DI container. We use **Redis** for caching, **Hangfire** for background jobs, **Serilog** for logging, and deploy Docker images to **Azure** through a CI/CD pipeline. Tests use xUnit and Moq."

- Explain *why* each choice was made, not just *what* was used.
- Be ready to walk one request end to end: controller -> validator -> handler -> repository -> DbContext -> SQL.

### 2. Architecture style VS Architecture pattern VS Design pattern.

They are three levels of granularity.

| Aspect | Architecture Style | Architecture Pattern | Design Pattern |
|---|---|---|---|
| Level | Whole system | Application structure | Classes and objects |
| Answers | What shape is the system? | How are main components organised? | How is this coding problem solved? |
| Examples | Microservices, Monolith, Event-driven, REST, SOA | MVC, MVVM, Layered, CQRS, Clean/Hexagonal | Singleton, Factory, Strategy, Observer |

Example: a microservices style, Clean Architecture inside each service, and Repository/Strategy in the code.

### 3. What are design patterns?

Proven, reusable solutions to recurring software design problems. They are templates, not finished code. The classic catalogue is the 23 **Gang of Four (GoF)** patterns (1994).

- Give the team a shared vocabulary.
- Promote loose coupling, high cohesion and extensibility.
- Use them only when the problem exists; over-use adds complexity.
- .NET has several built in: Iterator (`IEnumerable`/`yield`), Observer (`event`), `Lazy<T>`, DI container.

### 4. Which are the different types of design patterns?

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** (5) | Object creation | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** (7) | Object composition | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** (11) | Object interaction | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

Common non-GoF patterns: Repository, Unit of Work, Dependency Injection, CQRS, MVC/MVVM, Options pattern.

### 5. Which design pattern have you used in your project?

Name 3-5 you actually used, each with *where* and *why*:

- **Dependency Injection**: services depend on interfaces; easy to unit test.
- **Repository + Unit of Work**: keeps data access out of business logic; one transaction per operation.
- **Strategy**: per-country tax calculation selected at runtime (keyed services in .NET 8).
- **Factory**: creates the correct notification sender (Email/SMS/Push) from configuration.
- **Decorator**: adds caching/logging around a repository without modifying it.
- **Mediator (MediatR)**: commands/queries with validation and logging pipeline behaviors.
- **Singleton** via `AddSingleton`, and the **Options pattern** (`IOptions<T>`) for configuration.

Only name patterns you can explain in code.

### 6. Explain Singleton Pattern and the use of the same?

Singleton ensures a class has **only one instance** and provides a **global access point** to it.

- Implemented with a `private` constructor, a `static` field holding the instance, and a `public static` accessor.
- Uses: logger, configuration, cache, connection-pool manager, other shared resources.
- Drawbacks: global state, hidden dependencies, harder unit testing; must be thread-safe.
- In ASP.NET Core, prefer `services.AddSingleton<IService, Service>()` so the container manages the lifetime.

### 7. How did you implement singleton pattern?

```csharp
public sealed class AppLogger
{
    private static readonly Lazy<AppLogger> _instance = new(() => new AppLogger());
    public static AppLogger Instance => _instance.Value;

    private AppLogger() { }

    public void Log(string message) => Console.WriteLine($"{DateTime.UtcNow:O} {message}");
}
```

- `sealed` prevents subclasses from creating extra instances.
- `Lazy<T>` gives lazy, thread-safe creation.
- In ASP.NET Core, a plain class registered with `AddSingleton` is usually preferred.

### 8. Can we use Static class rather than using a private constructor?

Yes for stateless utilities (e.g. `Math`, extension methods). No when you need a real object: a static class **cannot implement interfaces, be inherited, be passed as a parameter, be injected or be mocked**, and you have little control over its initialisation. See Q9.

### 9. Static vs Singleton pattern?

| Feature | Static class | Singleton |
|---|---|---|
| Instance | None | Exactly one object |
| Implements interfaces | No | Yes |
| Inheritance / polymorphism | No | Yes |
| Pass as parameter / DI | No | Yes |
| Lazy loading | Limited | Full control (`Lazy<T>`) |
| Unit testing | Hard | Easy via interface/DI |
| Typical use | Stateless helpers | Shared stateful services (cache, config, logger) |

### 10. How did you implement thread safety in Singleton?

Without protection, two threads can both see `null` and create two instances. Options:

1. **`lock`** around creation (simple, but locks on every call).
2. **Double-checked locking** (Q11).
3. **Static readonly field**: the CLR runs static initialisation once and thread-safely.
4. **`Lazy<T>`**: thread-safe by default (`ExecutionAndPublication`). Recommended.
5. **`AddSingleton`** in the DI container.

```csharp
public sealed class Config
{
    public static Config Instance { get; } = new Config(); // CLR guarantees one, thread-safe init
    static Config() { }                                    // avoids beforefieldinit (lazier init)
    private Config() { }
}
```

Note: thread-safe *creation* does not make the *members* thread-safe; shared mutable state still needs locks or concurrent collections.

### 11. What is double null check in Singleton?

Double-checked locking checks for `null` **outside** the lock (performance: no locking once created) and again **inside** the lock (correctness: a waiting thread does not create a second instance).

```csharp
private static volatile Config? _instance;
private static readonly object _lock = new();

public static Config Instance
{
    get
    {
        if (_instance == null)
        {
            lock (_lock)
            {
                if (_instance == null)
                    _instance = new Config();
            }
        }
        return _instance;
    }
}
```

`volatile` prevents publishing a reference to a partially constructed object.

### 12. Can Singleton pattern code be made easy with Lazy keyword?

Yes. `Lazy<T>` (a class, not a keyword) gives lazy and thread-safe initialisation in one line, replacing manual locks and double checks.

```csharp
private static readonly Lazy<Config> _lazy = new(() => new Config());
public static Config Instance => _lazy.Value;
```

Default mode `LazyThreadSafetyMode.ExecutionAndPublication` ensures the factory runs only once.

### 13. Can we rid of this double null check code?

Yes:
- Use `Lazy<T>` (Q12), or
- a `static readonly` field (CLR thread-safe static initialisation), or
- in ASP.NET Core, drop the manual singleton and register the class with `builder.Services.AddSingleton<IConfigService, ConfigService>()`.

### 14. What are GUI architecture patterns, can you name some?

Patterns that separate the UI from presentation logic and business data, for testability and maintainability.

- **MVC** (ASP.NET Core MVC)
- **MVP** (WinForms, Web Forms) - variants: Passive View, Supervising Controller
- **MVVM** (WPF, .NET MAUI, WinUI)
- **Presentation Model**, **MVU**, **Flux/Redux** (NgRx)

### 15. Explain term Separation of concerns ( SOC ) ?

Dividing a system into parts where each part addresses **one concern** and knows as little as possible about the others.

- Examples: UI / business / data access layers; HTML / CSS / JS; MVC; ASP.NET Core middleware.
- Benefits: maintainability, testability, reuse, parallel development, localised changes.
- SRP is SoC at class level; layering is SoC at architecture level.

### 16. Explain MVC Architecture Pattern?

**Model** (data and business logic), **View** (UI), **Controller** (handles input, works with the model, selects the view). In web MVC the controller is the entry point for each request.

```csharp
public class EmployeesController(IEmployeeService service) : Controller
{
    public async Task<IActionResult> Index()
    {
        var employees = await service.GetAllAsync(); // Model
        return View(employees);                      // View
    }
}
```

- Benefits: SoC, testable controllers, multiple views over one model.
- A Web API is MVC without the view; it returns JSON.

### 17. Explain MVP Architecture pattern?

The **View** is the entry point and stays thin; it forwards user actions to the **Presenter**, which works with the **Model** and updates the view through an **interface** (`IView`). Usually one view per presenter.

```csharp
public interface ICustomerView
{
    string CustomerName { get; }
    void ShowMessage(string msg);
}

public class CustomerPresenter(ICustomerView view, ICustomerRepository repo)
{
    public void Save()
    {
        if (string.IsNullOrWhiteSpace(view.CustomerName)) { view.ShowMessage("Name is required"); return; }
        repo.Add(new Customer(view.CustomerName));
        view.ShowMessage("Saved");
    }
}
```

Suited to WinForms and Web Forms (no data binding). The presenter is unit-testable with a mock view.

### 18. What is the importance of interface in MVP ?

The `IView` interface decouples the presenter from the UI technology.

- **Testability**: inject a mock view in unit tests.
- **Replaceability**: the same presenter can drive different UIs.
- **Contract**: defines exactly what the presenter can read from and write to the view (Dependency Inversion).

### 19. What is passive view?

An MVP variant where the view has **no logic and no access to the model**; the presenter sets every value through the view interface. It maximises testability at the cost of more code. The alternative, **Supervising Controller**, lets the view use data binding for simple cases.

### 20. Explain MVVM architecture pattern?

**Model** (data/business), **View** (XAML/HTML), **ViewModel** (state and commands for the view). The view connects to the ViewModel through **data binding** and **commands**; the ViewModel has no reference to the view.

```csharp
public partial class EmployeeViewModel : ObservableObject   // CommunityToolkit.Mvvm
{
    [ObservableProperty] private string name = "";
    [RelayCommand] private void Save() { /* call service */ }
}
```
```xml
<TextBox Text="{Binding Name}" />
<Button Content="Save" Command="{Binding SaveCommand}" />
```

- Built on `INotifyPropertyChanged`, `ICommand`, `ObservableCollection<T>`.
- Used in WPF, .NET MAUI, WinUI; Angular is conceptually similar.

### 21. What is the difference between MVP and MVVM

| Aspect | MVP | MVVM |
|---|---|---|
| Link to view | Presenter holds `IView` reference | ViewModel has no view reference |
| Updating the view | Manual (presenter sets values) | Automatic via data binding |
| Mapping | 1 view : 1 presenter | 1 ViewModel : many views |
| Needs binding framework | No | Yes |
| Typical platforms | WinForms, Web Forms | WPF, MAUI, WinUI |

### 22. What is a ViewModel?

A class shaped for **one specific screen**, containing the data it displays and the actions it exposes.

- **MVVM**: bindable properties (`INotifyPropertyChanged`) and commands (`ICommand`).
- **ASP.NET MVC**: a DTO with exactly the fields a view needs. It keeps EF entities out of views and prevents over-posting.

```csharp
public class EmployeeDetailsViewModel
{
    public string Name { get; set; } = "";
    public string DepartmentName { get; set; } = "";
    public List<string> Projects { get; set; } = new();
}
```

### 23. When to use what MVP / MVC / MVVM?

- **MVC**: server-side web apps and Web APIs (ASP.NET Core MVC, Razor Pages).
- **MVP**: UI technologies with weak or no data binding (WinForms, Web Forms).
- **MVVM**: UI technologies with strong data binding (WPF, .NET MAUI, WinUI, Angular).

### 24. MVC vs MVP vs MVVM?

| Aspect | MVC | MVP | MVVM |
|---|---|---|---|
| Entry point | Controller | View | View |
| Knows the view? | Selects a view | Yes, via `IView` | No |
| View-Model link | View can read the model | View never touches the model | View binds to ViewModel |
| Mapping | 1 controller : many views | 1 : 1 | 1 ViewModel : many views |
| Data binding | Not required | Not required | Required |
| Typical tech | ASP.NET Core MVC | WinForms, Web Forms | WPF, MAUI |

### 25. Layered architecture vs Tiered?

**Layers are logical** (code organisation); **tiers are physical** (where code runs). A three-layer app can be deployed as a single tier.

| Aspect | Layer | Tier |
|---|---|---|
| Nature | Logical | Physical |
| Boundary | Projects / assemblies | Machines / processes |
| Communication | In-process calls | Network calls (HTTP, gRPC) |
| Goal | Maintainability, SoC | Scalability, security, independent deployment |
| Example | UI, BLL, DAL in one app | Angular on CDN, API on App Service, SQL on DB server |

Each extra tier adds latency and deployment complexity, so split physically only when needed.

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
