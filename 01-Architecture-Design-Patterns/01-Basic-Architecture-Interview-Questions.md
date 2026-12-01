# Part 1: Basic Architecture Interview Questions (Q1-25)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 1. Explain your project architecture?

**Answer:** Describe the system top-down in about two minutes: the business problem, the main components, how a request flows through them, and how the system is built and deployed. Let the interviewer choose what to drill into.

**Why interviewers ask:** It tests whether you understand the system beyond your own tickets, and whether you can justify design decisions.

**Sample answer (adapt to your real project):**

> "It is an HR and payroll platform for mid-sized clients. The front end is an **Angular** SPA that calls an **ASP.NET Core 8 Web API** over REST, secured with **JWT** tokens from our identity provider.
>
> The backend follows **Clean Architecture** with four projects:
> - **Domain** - entities, value objects and business rules, with no external dependencies.
> - **Application** - use cases, DTOs, validation (FluentValidation) and interfaces such as `IEmployeeRepository`.
> - **Infrastructure** - EF Core, SQL Server, email, blob storage and external API clients.
> - **API** - controllers, global exception middleware, authentication and Swagger.
>
> Dependencies point inward and everything is wired through the built-in DI container. Data is in **SQL Server**, accessed with EF Core, with Dapper for heavy reports. **Redis** caches lookup data, and **Hangfire** runs payroll and email jobs. We log with **Serilog**, build Docker images in **GitHub Actions / Azure DevOps**, and deploy to **Azure** across Dev, QA, Staging and Prod. Unit tests use xUnit and Moq; integration tests use `WebApplicationFactory`."

**Tips:**
- Explain *why* each choice was made (e.g. "Clean Architecture so the domain is independent of EF Core").
- Be ready to trace one request end to end: controller -> validator -> handler -> repository -> DbContext -> SQL.
- Only mention what you actually worked on; every item invites a follow-up question.

**Follow-up to expect:** Why Clean Architecture? How do you handle exceptions, logging, authentication, transactions? How is it deployed?

### 2. Architecture style VS Architecture pattern VS Design pattern.

**Answer:** They describe design at three levels of granularity: an **architecture style** defines the overall shape of the whole system, an **architecture pattern** defines how the main components of an application are organised, and a **design pattern** solves a specific problem at class and object level.

| Aspect | Architecture Style | Architecture Pattern | Design Pattern |
|---|---|---|---|
| Level | Whole system | Application / subsystem | Classes and objects |
| Question answered | What shape is the system? | How are the main components organised? | How is this coding problem solved? |
| Examples | Microservices, Monolith, Event-driven, SOA, REST | MVC, MVVM, Layered, CQRS, Clean/Hexagonal | Singleton, Factory, Strategy, Observer |
| Abstraction | Principles only | Structural blueprint | Close to code |

**In practice:** "Our system uses a microservices style; each service is built with Clean Architecture and CQRS; inside the code we use Repository, Strategy and Factory."

**Note:** The boundaries are not strict in the industry (MVC is sometimes called a style). What matters is showing you understand the three levels.

### 3. What are design patterns?

**Answer:** Design patterns are proven, reusable solutions to recurring software design problems. They are templates that you adapt to your context, not finished code. The classic catalogue is the 23 patterns in the **Gang of Four (GoF)** book, *Design Patterns* (1994).

**Why they matter:**
- **Shared vocabulary** - "use a Strategy here" communicates a whole design in a few words.
- **Better design** - they promote loose coupling, high cohesion and extensibility.
- **Proven** - they avoid reinventing solutions that have known pitfalls.

**In .NET:** Many patterns are built into the platform: Iterator (`IEnumerable` / `yield`), Observer (`event`, `IObservable<T>`), lazy initialisation (`Lazy<T>`), Dependency Injection (built-in container), Options (`IOptions<T>`).

**Trade-off:** Applying patterns where the problem does not exist adds indirection and makes code harder to read. Start simple and refactor towards a pattern when the need appears.

**Follow-up to expect:** What types of patterns are there? Which have you used?

### 4. Which are the different types of design patterns?

**Answer:** The GoF patterns are grouped into three categories based on their purpose.

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** (5) | Control how objects are created | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** (7) | Compose classes and objects into larger structures | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** (11) | Define how objects communicate and share responsibility | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

**Beyond GoF:** In enterprise .NET work you will also be asked about Repository, Unit of Work, Dependency Injection, Service Locator, CQRS, Specification, MVC/MVVM and the Options pattern.

**Follow-up to expect:** Give one example from each category that you have used.

### 5. Which design pattern have you used in your project?

**Answer:** Name three to five patterns you genuinely used, and for each one state **where** and **why**. A list of names without context is a weak answer.

**Sample answer:**
- **Dependency Injection** - throughout the application via the ASP.NET Core container, so services depend on interfaces and can be unit tested.
- **Repository and Unit of Work** - around EF Core, to keep data access out of business logic and commit related changes in a single transaction.
- **Strategy** - for tax calculation; each country implements `ITaxStrategy` and the correct one is resolved at runtime (keyed services in .NET 8).
- **Factory** - to create the right notification sender (Email, SMS, Push) based on configuration.
- **Decorator** - to add caching and logging around a repository without modifying it.
- **Mediator (MediatR)** - to dispatch commands and queries, with pipeline behaviors for validation and logging.
- **Singleton** - through `AddSingleton` for configuration and cache services, not a hand-written static singleton.

**Tip:** Expect "show me how you implemented it". Only name patterns you can explain with code.

### 6. Explain Singleton Pattern and the use of the same?

**Answer:** Singleton is a creational pattern that ensures a class has **only one instance** for the lifetime of the application and provides a **global point of access** to it.

**Why / when:** For shared resources where multiple instances would be wasteful or inconsistent: logging, configuration, in-memory cache, connection-pool managers, hardware access such as a print spooler.

**How it works:**
- A `private` constructor prevents creation with `new` from outside.
- A `static` field holds the single instance.
- A `public static` property or method returns that instance.

**In practice:** "In ASP.NET Core we do not hand-write singletons. We register a normal class with `builder.Services.AddSingleton<ICacheService, CacheService>()`. The container guarantees one instance and the class remains testable."

**Trade-offs:**
- It introduces global state and hides dependencies.
- It is harder to unit test when accessed statically.
- Instance creation must be thread-safe (Q10).
- Its members must also be thread-safe because every request shares the same object.

**Follow-up to expect:** How did you implement it? How do you make it thread-safe? Static class vs Singleton?

### 7. How did you implement singleton pattern?

**Answer:** I make the class `sealed`, give it a `private` constructor, and expose the single instance through a static property backed by `Lazy<T>`, which provides lazy and thread-safe creation.

```csharp
public sealed class AppLogger
{
    private static readonly Lazy<AppLogger> _instance = new(() => new AppLogger());

    public static AppLogger Instance => _instance.Value;   // single access point

    private AppLogger() { }                                  // blocks 'new' from outside

    public void Log(string message) => Console.WriteLine($"{DateTime.UtcNow:O} {message}");
}

// Usage
AppLogger.Instance.Log("Application started");
```

**Key points:**
- `sealed` prevents a derived class from creating additional instances.
- `Lazy<T>` creates the object on first use and is thread-safe by default.

**In practice:** In ASP.NET Core applications I register a plain class with `AddSingleton` instead, which gives the same single instance while keeping the class injectable and mockable.

### 8. Can we use Static class rather than using a private constructor?

**Answer:** Yes, if all you need is a set of **stateless helper methods** (for example `Math` or extension methods). No, if you need a real **object**, because a static class has significant limitations.

**Limitations of a static class:**
- Cannot implement interfaces, so it cannot be abstracted.
- Cannot be inherited, passed as a parameter, or injected through DI.
- Cannot be mocked, which makes code that uses it hard to unit test.
- Initialisation timing is controlled by the runtime (type initialiser), not by you.

**Rule of thumb:** Stateless utility -> static class. Shared stateful service that must be testable -> singleton, preferably a DI singleton.

**Follow-up to expect:** Static vs Singleton (Q9).

### 9. Static vs Singleton pattern?

**Answer:** A static class is a type with no instance; a singleton is exactly one real object. Because a singleton is an object, it supports interfaces, inheritance, dependency injection and mocking.

| Feature | Static class | Singleton |
|---|---|---|
| Instance | None (type only) | Exactly one object |
| Implements interfaces | No | Yes |
| Inheritance / polymorphism | No | Yes |
| Pass as parameter / inject via DI | No | Yes |
| Lazy initialisation | Limited control | Full control (`Lazy<T>`) |
| Unit testing / mocking | Difficult | Easy through an interface |
| State | Global static state, hard to reset | Instance state, easier to manage |
| Typical use | Stateless utilities, extension methods | Shared services: cache, configuration, logger |

**In practice:** "I use static classes for extension methods and pure helpers, and DI singletons for anything that holds state or needs to be mocked."

### 10. How did you implement thread safety in Singleton?

**Answer:** The risk is a race condition: two threads check the instance at the same time, both see `null`, and both create an object. I prevent this with one of the following approaches; my default is `Lazy<T>` or a DI singleton.

**Options:**
1. **`lock`** - simple, but every access takes the lock.
2. **Double-checked locking** - lock only while the instance is still null (Q11).
3. **Static readonly field** - the CLR guarantees static initialisation runs once and is thread-safe.
4. **`Lazy<T>`** - thread-safe by default (`LazyThreadSafetyMode.ExecutionAndPublication`).
5. **`AddSingleton`** - the DI container manages creation safely.

```csharp
// Option 1: simple lock
public sealed class Config
{
    private static Config? _instance;
    private static readonly object _lock = new();
    private Config() { }

    public static Config Instance
    {
        get { lock (_lock) { return _instance ??= new Config(); } }
    }
}

// Option 3: static readonly field
public sealed class Settings
{
    public static Settings Instance { get; } = new Settings();
    static Settings() { }   // explicit static ctor: removes beforefieldinit, so init is lazier
    private Settings() { }
}
```

**Important:** Thread-safe *creation* does not make the singleton's *members* thread-safe. Any shared mutable state inside it still needs locking or concurrent collections such as `ConcurrentDictionary`.

### 11. What is double null check in Singleton?

**Answer:** Double-checked locking checks whether the instance is `null` twice: once **outside** the lock and once **inside** it.

- **First check (performance):** once the instance exists, threads return immediately without acquiring the lock.
- **Second check (correctness):** if two threads pass the first check together, the second one to enter the lock sees the instance already created and does not create another.

```csharp
public sealed class Config
{
    private static volatile Config? _instance;
    private static readonly object _lock = new();
    private Config() { }

    public static Config Instance
    {
        get
        {
            if (_instance == null)                 // 1st check - avoid locking
            {
                lock (_lock)
                {
                    if (_instance == null)         // 2nd check - avoid double creation
                        _instance = new Config();
                }
            }
            return _instance;
        }
    }
}
```

**Why `volatile`:** It prevents other threads from seeing a reference to an object that is not yet fully constructed due to instruction reordering.

**Trade-off:** The code is verbose and easy to get wrong; `Lazy<T>` achieves the same result more safely (Q12).

### 12. Can Singleton pattern code be made easy with Lazy keyword?

**Answer:** Yes. `Lazy<T>` (a class, not a keyword) provides lazy and thread-safe initialisation in a single line, replacing manual locks and double-checked locking.

```csharp
public sealed class Config
{
    private static readonly Lazy<Config> _lazy = new(() => new Config());

    public static Config Instance => _lazy.Value;   // created on first access only

    private Config() { }
}
```

**Key points:**
- Default mode `LazyThreadSafetyMode.ExecutionAndPublication` guarantees the factory runs only once, even under concurrent access.
- The object is not created until `.Value` is first read.
- `IsValueCreated` reports whether the instance has been created.

**Tip:** If the interviewer says "Lazy keyword", politely clarify that it is the `Lazy<T>` class.

### 13. Can we rid of this double null check code?

**Answer:** Yes, there are three cleaner alternatives:

1. **`Lazy<T>`** - lazy and thread-safe in one line (Q12).
2. **Static readonly field** - relies on the CLR's thread-safe static initialisation (Q10, option 3).
3. **DI container** - in ASP.NET Core, remove the hand-written singleton entirely:

```csharp
builder.Services.AddSingleton<IConfigService, ConfigService>();
```

**In practice:** Option 3 is the modern choice. The container manages lifetime and thread-safe creation, and consumers depend on an interface that can be mocked in tests.

### 14. What are GUI architecture patterns, can you name some?

**Answer:** GUI architecture patterns separate the **user interface** from **presentation logic** and **business data**, so that each can be developed, tested and changed independently.

**Common patterns:**
- **MVC (Model-View-Controller)** - ASP.NET Core MVC, Spring MVC.
- **MVP (Model-View-Presenter)** - WinForms, ASP.NET Web Forms; variants are Passive View and Supervising Controller.
- **MVVM (Model-View-ViewModel)** - WPF, .NET MAUI, WinUI; Angular follows a similar approach.
- **Presentation Model** - Martin Fowler's pattern that MVVM evolved from.
- **MVU, Flux / Redux** - unidirectional data flow (NgRx in Angular, Redux in React).

**Follow-up to expect:** Explain MVC, MVP and MVVM, and when to use each (Q16-Q24).

### 15. Explain term Separation of concerns ( SOC ) ?

**Answer:** Separation of Concerns is the principle of dividing a system into distinct parts, each responsible for **one concern**, with minimal knowledge of the others.

**Examples:**
- Presentation, business logic and data access in separate layers.
- HTML for structure, CSS for presentation, JavaScript for behavior.
- Model, View and Controller in MVC.
- ASP.NET Core middleware, where each component handles one cross-cutting concern (logging, authentication, exception handling).

**Benefits:** Easier maintenance, independent testing, reuse, parallel team development, and changes that stay local to one part.

**Related principles:** SRP (Q29) applies the same idea at class level; layered architecture applies it at system level.

### 16. Explain MVC Architecture Pattern?

**Answer:** MVC divides an application into three components:
- **Model** - data and business logic.
- **View** - the user interface that renders the model.
- **Controller** - receives the request, works with the model, and selects the view to return.

In web MVC, the **controller is the entry point** for every request.

**Request flow in ASP.NET Core MVC:** Routing maps the URL to a controller action -> the action calls services to get or update the model -> the action returns a view (Razor) that renders HTML.

```csharp
public class EmployeesController(IEmployeeService service) : Controller
{
    public async Task<IActionResult> Index()
    {
        var employees = await service.GetAllAsync();   // Model
        return View(employees);                         // View
    }
}
```

**Benefits:** Separation of concerns, testable controllers, multiple views over the same model, parallel UI and backend development.

**Note:** A Web API is MVC without the view: controllers return JSON and the client (e.g. Angular) is responsible for rendering.

**Follow-up to expect:** MVC vs MVP vs MVVM (Q24).

### 17. Explain MVP Architecture pattern?

**Answer:** In Model-View-Presenter, the **View** is the entry point and is kept thin. It forwards every user action to the **Presenter**, which interacts with the **Model** and updates the view through an **interface** (`IView`). Views and presenters usually have a one-to-one relationship.

```csharp
public interface ICustomerView
{
    string CustomerName { get; }
    void ShowMessage(string message);
}

public class CustomerPresenter(ICustomerView view, ICustomerRepository repository)
{
    public void Save()
    {
        if (string.IsNullOrWhiteSpace(view.CustomerName))
        {
            view.ShowMessage("Name is required");
            return;
        }
        repository.Add(new Customer(view.CustomerName));
        view.ShowMessage("Saved");
    }
}
// The WinForms form implements ICustomerView and calls presenter.Save() on button click.
```

**Why / when:** It suits technologies without strong data binding, such as WinForms and Web Forms, where logic otherwise accumulates in code-behind.

**Benefit:** The presenter has no reference to UI controls, so it can be unit tested with a mock view.

### 18. What is the importance of interface in MVP ?

**Answer:** The `IView` interface decouples the presenter from the concrete UI technology. The presenter depends on an abstraction rather than on a form or page (Dependency Inversion).

**Benefits:**
- **Testability** - pass a mock `IView` in unit tests; no UI needs to be created.
- **Replaceability** - the same presenter can drive a WinForms form, a Web Form or a console view.
- **Clear contract** - the interface defines exactly what the presenter can read from and write to the view.

Without the interface, the presenter would reference UI classes directly and could not be tested in isolation.

### 19. What is passive view?

**Answer:** Passive View is a variant of MVP in which the view contains **no logic** and has **no access to the model**. The presenter handles all UI logic and sets every value on the view through the view interface.

**Trade-off:** It gives maximum testability, because nearly all behavior lives in the presenter, but requires more code to push every value to the view.

**Alternative:** In **Supervising Controller**, the view uses data binding for simple cases and the presenter handles only the complex logic, reducing boilerplate at some cost to testability.

### 20. Explain MVVM architecture pattern?

**Answer:** Model-View-ViewModel separates the UI into:
- **Model** - data and business logic.
- **View** - markup (XAML or HTML).
- **ViewModel** - the state and commands the view needs.

The view connects to the ViewModel through **data binding** and **commands**, so there is little or no code-behind, and the ViewModel has **no reference to the view**.

```csharp
public partial class EmployeeViewModel : ObservableObject   // CommunityToolkit.Mvvm
{
    [ObservableProperty] private string name = "";            // generates Name with change notification

    [RelayCommand]                                             // generates SaveCommand
    private void Save() { /* call service */ }
}
```
```xml
<TextBox Text="{Binding Name, UpdateSourceTrigger=PropertyChanged}" />
<Button Content="Save" Command="{Binding SaveCommand}" />
```

**Building blocks:** `INotifyPropertyChanged`, `ICommand`, `ObservableCollection<T>`.

**Where used:** WPF, .NET MAUI, WinUI; Angular components with templates follow a similar model.

**Benefits:** Testable ViewModels, minimal glue code, and designers and developers can work independently.

### 21. What is the difference between MVP and MVVM

**Answer:** In MVP the presenter **pushes** data into the view through an interface. In MVVM the view **binds** to the ViewModel and updates automatically; the ViewModel does not know the view exists.

| Aspect | MVP | MVVM |
|---|---|---|
| Link to the view | Presenter holds an `IView` reference | ViewModel has no view reference |
| Updating the view | Manual: presenter sets values | Automatic: data binding |
| Mapping | Usually 1 view : 1 presenter | 1 ViewModel can serve several views |
| Requires binding framework | No | Yes |
| Glue code | More | Less |
| Typical platforms | WinForms, Web Forms | WPF, MAUI, WinUI |

**When to choose:** MVP for platforms with weak binding; MVVM where the platform provides strong data binding.

### 22. What is a ViewModel?

**Answer:** A ViewModel is a class shaped for **one specific view**: it contains exactly the data the screen displays and the actions it exposes. The term has a slightly different meaning in two contexts.

- **MVVM (WPF / MAUI):** exposes bindable properties (`INotifyPropertyChanged`) and commands (`ICommand`); it represents the view's state and behavior.
- **ASP.NET MVC:** a plain DTO containing only the fields a Razor view needs, often flattened from several entities.

```csharp
public class EmployeeDetailsViewModel
{
    public string Name { get; set; } = "";
    public string DepartmentName { get; set; } = "";    // flattened from Department
    public List<string> Projects { get; set; } = new(); // combined from another table
}
```

**Why use one in MVC:** It keeps EF entities out of views, prevents **over-posting** (clients submitting fields you did not intend to bind), and avoids lazy-loading issues during rendering.

### 23. When to use what MVP / MVC / MVVM?

**Answer:** The choice depends mainly on the UI technology and how strong its data binding is.

- **MVC** - server-side web applications and Web APIs (ASP.NET Core MVC, Razor Pages), where each request is handled by a controller.
- **MVP** - UI technologies with weak or no data binding (WinForms, legacy Web Forms), when you need to unit test UI logic that would otherwise sit in code-behind.
- **MVVM** - UI technologies with strong data binding (WPF, .NET MAUI, WinUI, Angular), for rich, stateful clients.

### 24. MVC vs MVP vs MVVM?

**Answer:** All three separate the UI from logic. They differ in which component receives user input first and how the view is updated.

| Aspect | MVC | MVP | MVVM |
|---|---|---|---|
| Entry point | Controller | View | View |
| Middle component | Controller | Presenter | ViewModel |
| Knows about the view? | Selects a view | Yes, through `IView` | No |
| View and model | View can read the model | View never touches the model | View binds to the ViewModel |
| Mapping | 1 controller : many views | 1 : 1 | 1 ViewModel : many views |
| Data binding | Not required | Not required | Required |
| Testability | Good | Very good | Very good |
| Typical technology | ASP.NET Core MVC | WinForms, Web Forms | WPF, MAUI, Angular |

### 25. Layered architecture vs Tiered?

**Answer:** **Layers** are a **logical** separation of code (presentation, business logic, data access). **Tiers** are a **physical** separation, where parts run on different machines or processes and communicate over a network. A three-layer application can be deployed as a single tier.

| Aspect | Layer | Tier |
|---|---|---|
| Nature | Logical | Physical |
| Boundary | Projects, namespaces, assemblies | Servers, containers, processes |
| Communication | In-process method calls | Network calls (HTTP, gRPC, TCP) |
| Main goal | Maintainability, separation of concerns | Scalability, security, independent deployment |
| Example | UI, BLL and DAL inside one ASP.NET app | Angular on a CDN, API on App Service, SQL Server on a database server |

**Trade-off:** Every additional tier adds network latency, serialization cost and deployment complexity, so physical separation should be driven by a real need such as scaling, security or team ownership.

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
