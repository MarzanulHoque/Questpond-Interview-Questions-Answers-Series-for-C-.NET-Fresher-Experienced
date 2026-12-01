# Part 1: Basic Architecture Interview Questions (Q1-25)

[<- Module 1 - Software Architecture & Design Patterns](README.md)

### 1. Explain your project architecture?

**In simple words:** Describe your project from the top down. Say what business problem it solves, what the main parts are, how one request travels through them, and how the system is deployed. Keep it to about two minutes and let the interviewer choose what to dig into.

**Real-life example:** It is like showing a guest around a restaurant. First you say what kind of food you serve. Then you show the dining hall (front end), the waiters (API), the kitchen (business logic) and the store room (database). You do not explain every recipe unless they ask.

**How it works / key points:**
- **Front end:** the part the user sees (here, an Angular app).
- **Back end / API:** the server code that receives requests and sends back data.
- **Layers:** separate projects, each with one job (Domain, Application, Infrastructure, API).
- **Deployment:** how and where the code runs (Docker, Azure, pipelines).
- Always say *why* you chose something, not only *what* you used.

**Template answer (adapt it to your real project):**

> "Our project is an HR and payroll platform for mid-sized clients. The front end is an **Angular** SPA (Single Page Application: one page that updates itself without full reloads). It talks to an **ASP.NET Core 8 Web API** over REST/JSON, secured with **JWT bearer tokens** (a signed token that proves who the user is) issued by our identity provider (Azure AD / IdentityServer).
>
> The backend follows **Clean Architecture** with four projects:
> 1. **Domain**: entities, value objects, domain rules. It has no dependencies.
> 2. **Application**: use cases (services or MediatR command/query handlers), DTOs, validation with FluentValidation, and interfaces such as `IEmployeeRepository` and `IEmailSender`.
> 3. **Infrastructure**: EF Core 8 `DbContext`, repository implementations, SQL Server, email, blob storage, external API clients.
> 4. **API (Presentation)**: controllers or minimal APIs, middleware for global exception handling, logging and auth, plus Swagger.
>
> Dependencies point inward: API -> Application -> Domain, and Infrastructure implements the interfaces defined in Application. Everything is wired through the built-in **.NET DI container**.
>
> Data lives in **SQL Server**. We use EF Core for most CRUD and Dapper or stored procedures for heavy reports. **Redis** caches lookups. Background jobs (payroll runs, emails) run in **Hangfire** or a hosted `BackgroundService`.
>
> Cross-cutting: **Serilog** to Seq or Application Insights, health checks, API versioning, rate limiting.
>
> Deployment: Docker images built by an **Azure DevOps / GitHub Actions** pipeline and deployed to **Azure App Service / AKS** across Dev, QA, Staging and Prod.
>
> Testing: **xUnit + Moq** unit tests on the Application layer, plus integration tests with `WebApplicationFactory` and Testcontainers."

**Say this in the interview:** "Our system is an Angular front end calling an ASP.NET Core 8 Web API built with Clean Architecture: Domain, Application, Infrastructure and API layers, with dependencies pointing inward. Data is in SQL Server through EF Core, with Redis for caching and Hangfire for background jobs. We deploy Docker images through a CI/CD pipeline to Azure. I am happy to walk you through one request end to end."

**Common mistake / tip:**
- Draw it if you can: Angular -> API Gateway/API -> Application -> Domain, with Infrastructure -> SQL Server/Redis.
- Be ready to explain one request end to end, e.g. "Create Employee": controller -> validator -> handler -> repository -> DbContext -> SQL.
- Only claim what you actually worked on. Interviewers follow up.

### 2. Architecture style VS Architecture pattern VS Design pattern.

**In simple words:** These three sit at different "zoom levels". An **architecture style** is the overall shape of the whole system. An **architecture pattern** is a reusable way to organise the main parts of an application. A **design pattern** is a reusable fix for a small coding problem inside classes.

**Real-life example:** Think of building a city. The **style** is "this is a city with many small houses" vs "one big tower". The **pattern** is how one building is laid out (ground floor shops, upper floors flats). The **design pattern** is how one door or window is built.

| Aspect | Architecture Style | Architecture Pattern | Design Pattern |
|---|---|---|---|
| Level | Whole system, most abstract | Subsystem / application structure | Classes and objects inside code |
| Answers | "What shape does the system have?" | "How do I organise the main components?" | "How do I solve this coding problem?" |
| Examples | REST, Microservices, Event-driven, SOA, Monolith, Client-server | MVC, MVVM, MVP, Layered, CQRS, Clean/Hexagonal | Singleton, Factory, Strategy, Observer, Repository |
| Concrete? | Principles only | Structural blueprint | Close to code, often shown in UML |

**Key points:**
- The lines are blurry in practice. Many people call MVC a pattern and Microservices a style. What interviewers want is the three levels of granularity (how big or small the thing is).
- Example: a **microservices** style, where each service uses **Clean Architecture/CQRS** patterns, and the code inside uses **Factory/Strategy/Repository** design patterns.

**Say this in the interview:** "They are three zoom levels. A style like microservices describes the whole system, a pattern like Clean Architecture or MVC organises one application, and a design pattern like Factory or Strategy solves a problem inside the code. In my project we used a microservices style, Clean Architecture inside each service, and Repository and Strategy in the code."

### 3. What are design patterns?

**In simple words:** Design patterns are proven, reusable solutions to common software design problems. They are templates (ideas you adapt), not finished code. The classic list is the 23 patterns in the "Gang of Four" (GoF) book from 1994.

**Real-life example:** A cooking recipe like "how to make a sauce base". You do not copy the exact dish, but you reuse the method again and again for many dishes.

**Key points:**
- They give developers a **shared vocabulary**: "use a Strategy here" says a lot in a few words.
- They push toward **loose coupling** (parts depend little on each other), **high cohesion** (each part is focused on one job) and **extensibility** (easy to add new features).
- They are **not** something to force into code. Use a pattern only when the problem it solves is actually there.
- Modern C# has built some patterns into the language or framework:
  - Iterator: `IEnumerable` / `yield`
  - Observer: `event`, `IObservable<T>`
  - Lazy initialisation: `Lazy<T>`
  - DI: the built-in container

**Say this in the interview:** "Design patterns are proven, reusable solutions to recurring design problems, made famous by the Gang of Four book with 23 patterns. They give the team a shared vocabulary and lead to loosely coupled code. I use them only when the problem actually exists, and many are already built into .NET, like `IEnumerable` for Iterator and events for Observer."

**Common mistake / tip:** Adding patterns "just because" makes code harder to read. Start simple, refactor into a pattern when the need shows up.

### 4. Which are the different types of design patterns?

**In simple words:** The GoF book puts patterns into three groups: **Creational** (how objects are made), **Structural** (how objects are joined together) and **Behavioral** (how objects talk to each other).

**Real-life example:** In a company: **Creational** is HR hiring people, **Structural** is how teams and departments are arranged, **Behavioral** is how people communicate and pass work.

| Category | Purpose | Patterns |
|---|---|---|
| **Creational** (5) | How objects are created | Singleton, Factory Method, Abstract Factory, Builder, Prototype |
| **Structural** (7) | How classes/objects are composed | Adapter, Bridge, Composite, Decorator, Facade, Flyweight, Proxy |
| **Behavioral** (11) | How objects communicate and share responsibility | Chain of Responsibility, Command, Interpreter, Iterator, Mediator, Memento, Observer, State, Strategy, Template Method, Visitor |

**Also asked (not in GoF):** Repository, Unit of Work, Dependency Injection, Service Locator, MVC/MVVM, CQRS, Specification, Null Object, Options pattern.

**Say this in the interview:** "The Gang of Four split patterns into three groups: 5 creational patterns about creating objects, like Singleton and Factory; 7 structural patterns about composing objects, like Adapter and Decorator; and 11 behavioral patterns about how objects interact, like Strategy and Observer. In .NET work we also use non-GoF patterns like Repository, Unit of Work and DI."

### 5. Which design pattern have you used in your project?

**In simple words:** Name 3-5 patterns you really used. For each, say **where** you used it and **why**. A list of names alone does not count.

**Real-life example:** If someone asks a chef "which tools do you use?", a good answer is "a pressure cooker for lentils because it saves time", not just "pressure cooker, knife, pan".

**Sample answer points:**
- **Dependency Injection**: everywhere, through the ASP.NET Core container, so services depend on interfaces and are easy to unit test.
- **Repository + Unit of Work**: around EF Core, to keep data access out of business logic and to commit several changes in one transaction.
- **Strategy**: for payment/tax calculation. Each country has its own `ITaxStrategy` and the right one is picked at runtime (keyed services in .NET 8).
- **Factory**: to create the correct notification sender (Email/SMS/Push) from configuration.
- **Decorator**: to add caching or logging around a repository without changing it (e.g. with Scrutor's `Decorate`).
- **Mediator (MediatR)**: to send commands/queries to handlers, with pipeline behaviors for validation and logging.
- **Singleton**: through DI lifetime (`AddSingleton`) for configuration and cache services. Not a hand-written static singleton.
- **Options pattern**: `IOptions<T>` for strongly typed configuration.

**Say this in the interview:** "I used Dependency Injection everywhere so services depend on interfaces and are easy to test. I wrapped EF Core in Repository and Unit of Work to keep data access out of business logic. For tax rules per country I used the Strategy pattern, and a Factory to create the right notification sender from configuration."

**Common mistake / tip:** Do not name a pattern you cannot explain with code. The next question will be "show me how".

### 6. Explain Singleton Pattern and the use of the same?

**In simple words:** Singleton makes sure a class has **only one object (instance)** in the whole app, and gives everyone one **global access point** to it.

**Real-life example:** A school has only one principal. Everyone who needs the principal goes to the same person. Nobody can "create" a second principal.

**How it works / key points:**
- A `private` constructor stops outside code from calling `new`.
- A `static` field (belongs to the class, not to an object) holds the single instance.
- A `public static` property/method returns that instance.
- **Typical uses:** logger, configuration reader, cache manager, connection-pool manager, hardware access (printer spooler). In short, a shared resource where several instances would be wasteful or would conflict.

**Caveats (worth mentioning):**
- It is **global state**, which hides dependencies and makes unit testing harder.
- It must be **thread-safe** (safe when many threads use it at the same time).
- In modern .NET, prefer `services.AddSingleton<IMyService, MyService>()`. The DI container controls the lifetime and the class stays an ordinary, testable class.

**Say this in the interview:** "Singleton ensures a class has only one instance and provides a global access point to it, using a private constructor and a static property. I would use it for shared resources like a logger or configuration. In ASP.NET Core I prefer registering the class with `AddSingleton`, because the container manages the single instance and the class stays easy to test."

### 7. How did you implement singleton pattern?

**In simple words:** Make the class `sealed`, give it a private constructor, and expose the one instance through a static property. The simplest thread-safe version uses `Lazy<T>`.

**Real-life example:** An office has one shared printer. The printer room is locked (private constructor), and there is just one sign pointing to it (static property).

**Code example:**

```csharp
public sealed class AppLogger                       // sealed: no child class can create extra instances
{
    // Lazy<T> creates the object only on first use, and is thread-safe by default
    private static readonly Lazy<AppLogger> _instance = new(() => new AppLogger());

    // The single global access point
    public static AppLogger Instance => _instance.Value;

    private AppLogger() { }   // private: nobody outside can call new

    public void Log(string message) => Console.WriteLine($"{DateTime.UtcNow:O} {message}");
}

// Usage: always go through Instance
AppLogger.Instance.Log("Started");
```

**Key points:**
- `sealed` blocks subclasses, which could otherwise create more instances.
- In ASP.NET Core you normally write a plain class and register it with `builder.Services.AddSingleton<IAppLogger, AppLogger>();`.

**Say this in the interview:** "I made the class sealed with a private constructor, and held the instance in a static `Lazy<T>` field exposed through an `Instance` property. That gives lazy, thread-safe creation in one line. In ASP.NET Core projects I usually just register a normal class with `AddSingleton` instead."

### 8. Can we use Static class rather than using a private constructor?

**In simple words:** **Yes**, if you only need a set of stateless helper methods (e.g. `Math`, extension methods). **No**, if you need a real object: one that implements an interface, gets passed around, is injected, is mocked, or is created lazily.

**Real-life example:** A calculator on the wall (static class) is fine for quick sums. But if you need a staff member who can be replaced by a trainee during training (mocking), you need a real person (an object), not a wall fixture.

**Key points:**
- A static class **cannot implement interfaces**, cannot be inherited, cannot be passed as a parameter and cannot be injected through DI.
- Static members are initialised by the runtime (the **type initialiser**), so you have less control over when and how.
- Singleton is an object, so it supports **polymorphism** (using it through a base type/interface), lazy loading, and swapping in a **mock** (fake object) for tests.
- See Q9 for the full comparison.

**Say this in the interview:** "A static class works for stateless helpers like `Math`. But it cannot implement an interface, cannot be injected or mocked, and I do not control when it is initialised. When I need a real shared object that is testable, I use a singleton, ideally through DI."

### 9. Static vs Singleton pattern?

**In simple words:** A static class is just a type with no object. A singleton is exactly one real object. Because it is an object, a singleton can do everything objects can: interfaces, DI, mocking.

**Real-life example:** A static class is like a public notice board: anyone reads it, but you cannot hand it to someone. A singleton is like the single office manager: there is only one, but you can introduce them, replace them on leave, and they follow a job description (interface).

| Feature | Static class | Singleton |
|---|---|---|
| Instance | None, it is a type only | Exactly one object |
| Implements interfaces | No | Yes |
| Inheritance / polymorphism | No (sealed and abstract by design) | Can inherit from a base class; can be passed around as an interface |
| Pass as parameter / inject via DI | No | Yes |
| Lazy loading | Limited (type initialiser timing) | Full control (`Lazy<T>`) |
| Unit testing / mocking | Hard | Easy when used through an interface/DI |
| State | Can hold static state, but it is global and hard to reset | Instance state, easier to manage |
| Memory | Loaded when the type is first accessed | Created on first use (if lazy) |
| Typical use | Stateless utilities, extension methods | Shared stateful services (cache, config, logger) |

**Say this in the interview:** "I use a static class for stateless helpers like extension methods. I use a singleton, ideally a DI singleton, when I need one shared object that holds state, implements an interface, or must be mocked in tests."

### 10. How did you implement thread safety in Singleton?

**In simple words:** Without protection, two threads can both see `instance == null` at the same moment and both create an object. Then you have two "singletons". We add protection so only one is ever created.

**Real-life example:** Two people reach an empty meeting room at the same time and both book it. A lock on the booking system makes sure only one booking goes through.

**Ways to make it safe:**

1. **`lock`** around the creation (simple, but takes the lock on every call):
```csharp
public sealed class Config
{
    private static Config? _instance;                  // holds the single instance
    private static readonly object _lock = new();      // object used only for locking
    private Config() { }

    public static Config Instance
    {
        get
        {
            lock (_lock)                               // only one thread at a time enters here
            {
                return _instance ??= new Config();     // create only if still null
            }
        }
    }
}
```
2. **Double-checked locking**: only lock when the instance is null (see Q11).
3. **Static readonly field (eager)**: the CLR (the .NET runtime) guarantees the type initialiser runs only once and is thread-safe.
```csharp
public sealed class Config
{
    public static Config Instance { get; } = new Config(); // CLR creates it once, thread-safely
    static Config() { }   // explicit static ctor stops beforefieldinit, so init is lazier
    private Config() { }
}
```
4. **`Lazy<T>`**: thread-safe by default (`LazyThreadSafetyMode.ExecutionAndPublication`). This is the recommended option (Q12).
5. **DI container `AddSingleton`**: the container manages it in a thread-safe way.

**Say this in the interview:** "The risk is two threads both seeing null and creating two instances. I can fix it with a lock, double-checked locking, a static readonly field, or `Lazy<T>`. My default is `Lazy<T>` or simply `AddSingleton` in DI. I also remember that safe creation does not make the members thread-safe, so shared state still needs locks or concurrent collections."

**Common mistake / tip:** A thread-safe *instance creation* does not make the *members* thread-safe. Shared mutable state inside the singleton still needs locks or concurrent collections (`ConcurrentDictionary`).

### 11. What is double null check in Singleton?

**In simple words:** Double-checked locking checks `instance == null` **twice**: once *outside* the lock, so later calls skip the lock completely, and once *inside* the lock, so two threads that both passed the first check do not each create an instance.

**Real-life example:** You glance at the meeting room door: "Booked?" If yes, you walk away without queueing (first check). If not, you join the queue at the desk. When your turn comes, you check again, because the person in front of you may have just booked it (second check).

**Code example:**

```csharp
public sealed class Config
{
    private static volatile Config? _instance;     // volatile: other threads see a fully built object
    private static readonly object _lock = new();
    private Config() { }

    public static Config Instance
    {
        get
        {
            if (_instance == null)              // 1st check: no lock once created (fast path)
            {
                lock (_lock)                    // only one thread can enter
                {
                    if (_instance == null)      // 2nd check: another thread may have created it
                    {
                        _instance = new Config();
                    }
                }
            }
            return _instance;
        }
    }
}
```

**Key points:**
- **Why the first check:** performance. After creation, no thread ever takes the lock.
- **Why the second check:** correctness. Thread A and thread B both pass check 1. A takes the lock and creates the instance. When B then takes the lock, check 2 stops it from creating a second one.
- **`volatile`**: stops the instance reference being published before the object is fully constructed. On the .NET memory model this is mostly safe anyway, but `volatile` (or `Lazy<T>`) is the defensive choice.

**Say this in the interview:** "Double-checked locking checks for null outside the lock for speed, then again inside the lock for correctness. The first check means we skip the lock after the object exists. The second check stops a waiting thread from creating a second instance. I mark the field `volatile`, though in practice I prefer `Lazy<T>`, which does all this for me."

### 12. Can Singleton pattern code be made easy with Lazy keyword?

**In simple words:** Yes. `Lazy<T>` (it is a **class**, not a keyword) gives lazy, thread-safe creation in one line, with no manual locks or double checks.

**Real-life example:** A hotel that only switches on the room's air conditioning when the guest actually walks in, and the system makes sure it is switched on only once.

**Code example:**

```csharp
public sealed class Config
{
    // The lambda runs only once, on first access, and only on one thread
    private static readonly Lazy<Config> _lazy = new(() => new Config());

    public static Config Instance => _lazy.Value;   // first read creates it; later reads reuse it
    private Config() { }
}
```

**Key points:**
- Default mode `LazyThreadSafetyMode.ExecutionAndPublication` means only one thread runs the factory.
- The object is created only when `.Value` is first read.
- `_lazy.IsValueCreated` tells you whether it has been created yet.

**Say this in the interview:** "Yes, `Lazy<T>` is a class that creates the object on first access and is thread-safe by default with `ExecutionAndPublication` mode. It replaces all the lock and double-null-check code with one line, so it is my default way to write a manual singleton."

**Common mistake / tip:** Interviewers sometimes say "Lazy keyword" to test you. Politely point out it is the `Lazy<T>` class.

### 13. Can we rid of this double null check code?

**In simple words:** Yes. Use `Lazy<T>` (Q12), or a `static readonly` field that relies on the CLR's thread-safe static initialisation (Q10, option 3). Best of all in ASP.NET Core: drop the hand-written singleton and register the class with `AddSingleton`, so the container handles lifetime and thread safety.

**Real-life example:** Instead of guarding the meeting room yourself, you let the building's booking system (the DI container) handle it.

**Code example:**

```csharp
// Register once at startup; the container creates one instance and shares it everywhere
builder.Services.AddSingleton<IConfigService, ConfigService>();
```

**Say this in the interview:** "Yes. I can replace double-checked locking with `Lazy<T>` or a static readonly field, because the CLR initialises statics thread-safely. In ASP.NET Core I usually remove the manual singleton entirely and register the class with `AddSingleton`, which also keeps it testable."

### 14. What are GUI architecture patterns, can you name some?

**In simple words:** GUI (Graphical User Interface) architecture patterns keep the **screen (presentation)** separate from the **screen logic** and the **data/business logic**. This makes the UI easier to test, maintain and change.

**Real-life example:** In a TV, the screen, the remote and the internal circuit are separate. You can change the remote without rebuilding the TV.

**Common ones:**
- **MVC**: Model-View-Controller (ASP.NET Core MVC, Rails, Spring MVC).
- **MVP**: Model-View-Presenter (WinForms, older ASP.NET Web Forms). Variants: Passive View, Supervising Controller.
- **MVVM**: Model-View-ViewModel (WPF, Xamarin/.NET MAUI; Angular and Knockout are close to it).
- **Presentation Model** (Martin Fowler), which MVVM grew out of.
- Others: **MVU / Elm architecture** (MAUI Comet, Fabulous), **Flux/Redux** (React, NgRx in Angular), **VIPER** (iOS).

**Say this in the interview:** "GUI architecture patterns separate the UI from UI logic and business data so each can be tested and changed alone. The main ones are MVC, MVP and MVVM, plus others like Presentation Model, MVU and Flux/Redux."

### 15. Explain term Separation of concerns ( SOC ) ?

**In simple words:** Separation of Concerns means splitting a program into parts where each part handles **one concern** (one area of responsibility) and knows as little as possible about the others.

**Real-life example:** In a restaurant, the chef cooks, the waiter serves, and the cashier takes payment. The chef does not handle the bill. If the payment system changes, the chef is not affected.

**Key points:**
- Examples: UI vs business logic vs data access (layers); HTML for structure, CSS for style, JS for behavior; MVC's Model/View/Controller; middleware in ASP.NET Core, each handling one cross-cutting concern.
- Benefits: easier maintenance, parallel team work, reuse, testability, and changes stay local.
- SoC is the general principle. **SRP** (Q29) applies the same idea at class level, and **layering** applies it at architecture level.

**Say this in the interview:** "Separation of Concerns means each part of the system handles one responsibility and knows little about the others, like UI, business logic and data access in separate layers. It makes code easier to maintain and test, and changes stay local. SRP is the same idea at class level."

### 16. Explain MVC Architecture Pattern?

**In simple words:** MVC splits an app into **Model** (data and business logic), **View** (the UI) and **Controller** (takes user input, works with the model, picks the view). In web MVC the **controller is the entry point** for every request.

**Real-life example:** In a restaurant, the **waiter** (Controller) takes your order, asks the **kitchen** (Model) to prepare food, and brings it on a **plate** (View).

**Flow in ASP.NET Core MVC:**
1. The request hits routing and goes to a **Controller** action.
2. The controller calls services to get or update the **Model**.
3. The controller passes the model to a **View** (Razor), which renders HTML.

**Code example:**

```csharp
public class EmployeesController : Controller
{
    private readonly IEmployeeService _service;
    // The service is injected by DI
    public EmployeesController(IEmployeeService service) => _service = service;

    public async Task<IActionResult> Index()            // runs for GET /Employees
    {
        var employees = await _service.GetAllAsync();   // Model: get the data
        return View(employees);                          // View: render it as HTML
    }
}
```

**Key points:**
- Benefits: SoC, testable controllers, several views over the same model, parallel development.
- A Web API is "MVC without the V": controllers return JSON and the "view" is the client (e.g. Angular).

**Say this in the interview:** "MVC splits the app into Model for data and logic, View for UI, and Controller for handling input. In ASP.NET Core the request goes to a controller action, which calls services for the model and returns a view. A Web API is the same idea without the view; it returns JSON."

### 17. Explain MVP Architecture pattern?

**In simple words:** In MVP the **View** is the entry point and is kept thin (very little code). It passes every user action to a **Presenter**. The presenter talks to the **Model** and updates the view **through an interface** (`IView`). View and presenter usually map one-to-one.

**Real-life example:** A TV news anchor (View) only reads what the producer (Presenter) puts on the teleprompter. The producer gathers the news (Model) and decides what is shown.

**Code example:**

```csharp
// The contract between presenter and view
public interface ICustomerView
{
    string CustomerName { get; }      // presenter reads input from the view
    void ShowMessage(string msg);     // presenter pushes output to the view
}

public class CustomerPresenter
{
    private readonly ICustomerView _view;
    private readonly ICustomerRepository _repo;

    public CustomerPresenter(ICustomerView view, ICustomerRepository repo)
        => (_view, _repo) = (view, repo);

    public void Save()
    {
        if (string.IsNullOrWhiteSpace(_view.CustomerName))   // validation lives in presenter
        {
            _view.ShowMessage("Name is required");
            return;
        }
        _repo.Add(new Customer(_view.CustomerName));         // talk to the model
        _view.ShowMessage("Saved");                          // update the view
    }
}

// WinForms form implements ICustomerView and calls presenter.Save() on button click.
```

**Key points:**
- Popular with WinForms and ASP.NET Web Forms, where there is no data binding and code-behind tends to bloat.
- The presenter has no reference to UI controls, so it can be unit tested with a mock view.

**Say this in the interview:** "In MVP the view is thin and forwards every user action to the presenter. The presenter calls the model and updates the view through an `IView` interface. Because the presenter never touches real UI controls, I can unit test it with a mock view. It suits WinForms and Web Forms."

### 18. What is the importance of interface in MVP ?

**In simple words:** The `IView` interface separates the presenter from the actual UI technology. That gives you **testability** (use a mock view in unit tests) and **replaceability** (the same presenter can drive a WinForms form, a Web Form, or a console view).

**Real-life example:** A phone charger uses a standard USB port (interface). Any phone with that port works, and you can test the charger with a test device instead of a real phone.

**Key points:**
- The presenter depends on an abstraction (**DIP**, Dependency Inversion Principle), not on `Form1` or `TextBox`.
- It acts as a **contract**: it lists exactly what the presenter can read from and push to the view.
- Without the interface, the presenter would be tied to UI classes and could not be tested without spinning up the UI.

**Say this in the interview:** "The interface decouples the presenter from the UI. The presenter only knows `IView`, so in tests I pass a mock, and in production any UI that implements the interface can be used. It also acts as a clear contract for what the view exposes."

### 19. What is passive view?

**In simple words:** Passive View is a version of MVP where the view is completely **"dumb"**: no logic and no direct link to the model. The **presenter** handles all UI logic and sets every value on the view through the view interface.

**Real-life example:** A puppet. It does nothing by itself. The puppeteer (presenter) moves every part.

**Key points:**
- Opposite variant: **Supervising Controller**, where the view uses data binding for simple cases and the presenter handles only complex logic.
- Passive View gives the most testability, since nearly everything sits in the presenter, at the cost of more code.

**Say this in the interview:** "Passive View is an MVP variant where the view has no logic and never touches the model; the presenter sets everything. It gives maximum testability but needs more code. The alternative is Supervising Controller, where the view does simple data binding itself."

### 20. Explain MVVM architecture pattern?

**In simple words:** MVVM splits the UI into **Model** (data/business), **View** (XAML/HTML markup) and **ViewModel** (the state and commands the view needs). The view connects to the ViewModel through **two-way data binding** (changes flow automatically both ways) and **commands**, so there is almost no code-behind. The ViewModel knows nothing about the view.

**Real-life example:** A car dashboard (View) shows the speed from the engine computer (ViewModel). When speed changes, the needle moves by itself. The engine computer does not know what kind of dashboard is attached.

**Code example:**

```csharp
// CommunityToolkit.Mvvm generates the boilerplate for us
public partial class EmployeeViewModel : ObservableObject
{
    [ObservableProperty] private string name = "";   // generates a Name property that notifies the UI on change

    [RelayCommand]                                    // generates SaveCommand for the button
    private void Save() => /* call service */ Console.WriteLine($"Saving {Name}");
}
```
```xml
<!-- Two-way binding: typing updates Name, and changes to Name update the box -->
<TextBox Text="{Binding Name, UpdateSourceTrigger=PropertyChanged}" />
<!-- Clicking runs SaveCommand in the ViewModel -->
<Button Content="Save" Command="{Binding SaveCommand}" />
```

**Key points:**
- Built on `INotifyPropertyChanged` (tells the UI a value changed), `ICommand` (an action the UI can trigger) and `ObservableCollection<T>` (a list that tells the UI when items change).
- Used in WPF, UWP/WinUI, .NET MAUI. Angular components with templates follow a similar idea.
- Benefits: testable ViewModels, designer/developer separation, little glue code.

**Say this in the interview:** "MVVM has a Model, a View and a ViewModel. The view binds to ViewModel properties and commands with two-way data binding, so there is almost no code-behind, and the ViewModel has no reference to the view. That makes ViewModels easy to unit test. I would use it in WPF or .NET MAUI."

### 21. What is the difference between MVP and MVVM

**In simple words:** In MVP the presenter *pushes* data into the view by hand. In MVVM the view *binds* to the ViewModel and updates automatically.

**Real-life example:** MVP is a teacher writing each answer on the board by hand. MVVM is a smart board that shows answers as soon as the teacher's notes change.

| Aspect | MVP | MVVM |
|---|---|---|
| View-to-logic link | Presenter holds a reference to `IView` and calls its methods | View binds to the ViewModel; the ViewModel has **no** reference to the view |
| Communication | Manual (presenter sets view properties) | Automatic through data binding and commands |
| Mapping | Usually 1 view : 1 presenter | 1 ViewModel can serve several views |
| Needs binding framework | No | Yes (WPF/MAUI/Angular) |
| Code volume | More glue code | Less glue code |
| Typical platforms | WinForms, Web Forms, Android (older) | WPF, MAUI, WinUI, Angular-ish |

**Say this in the interview:** "In MVP the presenter knows the view through an interface and updates it manually. In MVVM the ViewModel does not know the view at all; data binding keeps them in sync. So MVP fits platforms without good binding like WinForms, and MVVM fits WPF or MAUI."

### 22. What is a ViewModel?

**In simple words:** A ViewModel is a class shaped for **one specific screen**. It holds the data the screen shows (often flattened or combined from several models) and the actions the screen can trigger.

**Real-life example:** A bank statement. The bank stores lots of raw data, but your statement shows only what you need, arranged for you.

**Key points:**
- **In MVVM (WPF/MAUI):** exposes bindable properties (`INotifyPropertyChanged`) and commands (`ICommand`). It is the view's state and behavior.
- **In ASP.NET MVC:** a plain **DTO** (Data Transfer Object: a simple class that only carries data) holding exactly what a Razor view needs, e.g. `EmployeeDetailsViewModel { Name, DepartmentName, Projects }`. It avoids passing EF entities to the view, which prevents **over-posting** (users sending extra fields you did not expect) and lazy-loading problems.
- Interviewers may be checking that you know the term means slightly different things in the two worlds.

**Code example:**

```csharp
// ASP.NET MVC style ViewModel: only what the page needs, no EF entity
public class EmployeeDetailsViewModel
{
    public string Name { get; set; } = "";
    public string DepartmentName { get; set; } = "";       // flattened from Department entity
    public List<string> Projects { get; set; } = new();    // combined from another table
}
```

**Say this in the interview:** "A ViewModel is a class built for one screen. In MVVM it holds bindable properties and commands. In ASP.NET MVC it is a simple DTO with only the fields the view needs, which keeps EF entities out of the view and avoids over-posting."

### 23. When to use what MVP / MVC / MVVM?

**In simple words:** Pick based on the UI technology and how strong its data binding is.

**Real-life example:** You choose a vehicle by the road: a car for highways (MVC for web), a tractor for fields (MVP for old desktop tech), a train on tracks (MVVM where binding "tracks" already exist).

- **MVC:** request/response web applications. ASP.NET Core MVC, Razor Pages (a page-focused variant) and Web APIs. Use it when the controller should be the entry point and the UI is rendered on the server.
- **MVP:** UI technology with **weak or no data binding**: WinForms, legacy Web Forms. Use it when you want to unit test UI logic that would otherwise sit in code-behind.
- **MVVM:** UI technology with **strong data binding**: WPF, .NET MAUI, WinUI, Blazor (partly), Angular. Use it for rich, stateful desktop or mobile clients.

**Say this in the interview:** "I use MVC for server-side web apps and Web APIs where the controller handles each request. I use MVP for WinForms or Web Forms, which lack good binding, so the presenter can be tested. I use MVVM for WPF, MAUI or similar rich clients with strong data binding."

### 24. MVC vs MVP vs MVVM?

**In simple words:** All three separate UI from logic. They differ in who receives the user's action first, and how the view gets updated.

**Real-life example:** MVC is a waiter taking orders, MVP is a producer feeding a news anchor, MVVM is a dashboard that updates itself from sensors.

| Aspect | MVC | MVP | MVVM |
|---|---|---|---|
| Entry point | Controller | View | View |
| Middle component | Controller | Presenter | ViewModel |
| Knows about the view? | Selects/returns a view | Yes, through `IView` interface | No |
| View-Model link | View can read the model directly | View never touches the model | View binds to the ViewModel |
| Mapping | 1 controller : many views | 1 : 1 | 1 ViewModel : many views |
| Data binding | Not required | Not required | Required |
| Testability | Good | Very good (mock `IView`) | Very good |
| Typical tech | ASP.NET Core MVC, Spring MVC | WinForms, Web Forms | WPF, MAUI, Angular |

**Say this in the interview:** "In MVC the controller is the entry point and picks a view. In MVP the view is the entry point and the presenter updates it through an interface. In MVVM the view binds to a ViewModel that does not know the view. MVP and MVVM give the best testability; MVVM needs a binding framework."

### 25. Layered architecture vs Tiered?

**In simple words:** **Layers are logical**: how code is organised (UI, Business, Data Access). **Tiers are physical**: where the code runs (separate machines or processes). A 3-layer app can be deployed as 1 tier. You can have more layers than tiers, but not the other way round in a meaningful design.

**Real-life example:** Layers are the departments in an office (sales, accounts, HR), even if they all sit in one building. Tiers are separate buildings in different cities.

| Aspect | Layer | Tier |
|---|---|---|
| Nature | Logical separation | Physical separation |
| Boundary | Projects/namespaces/assemblies | Machines/servers/processes |
| Communication | In-process method calls | Network calls (HTTP, gRPC, TCP) |
| Goal | Maintainability, SoC | Scalability, security, independent deployment |
| Example | Presentation, BLL, DAL in one ASP.NET app | Angular on CDN, API on App Service, SQL Server on a DB server (3-tier) |

**Say this in the interview:** "Layers are a logical split of code, like presentation, business and data access projects. Tiers are a physical split across machines or processes that talk over the network. One app can have three layers but run as a single tier, and I only add tiers when I need scale, security or separate deployment."

**Common mistake / tip:** More tiers add latency, serialization and deployment complexity, so only split physically when you have a reason (scale, security, separate teams).

---

[<- Back to Module 1 - Software Architecture & Design Patterns](README.md)
