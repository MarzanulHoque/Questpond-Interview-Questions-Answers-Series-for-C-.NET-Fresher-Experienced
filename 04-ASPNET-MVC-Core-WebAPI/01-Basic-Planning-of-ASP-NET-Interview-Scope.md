# Part 1: Basic Planning of ASP.NET Interview Scope

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q1. What is ASP .NET MVC Core ?

**In simple words:** ASP.NET Core MVC is Microsoft's free, open-source framework for building websites and web APIs in C#. It runs on Windows, Linux and macOS. It uses the **Model-View-Controller (MVC)** pattern, which splits your code into data, screens and request handling.

**Real-life example:** Think of a modern food truck. The old restaurant (classic ASP.NET) could only work in one building (Windows + IIS). The food truck carries its own kitchen (its own web server) and can park anywhere.

**How it works / key points:**
- **Cross-platform:** runs on Windows, Linux and macOS, and works well in **Docker** (a tool that packs an app into a portable container).
- **No `System.Web` or IIS needed.** It hosts itself on **Kestrel**, its own built-in web server.
- Built in: **dependency injection** (the framework gives classes what they need), configuration, logging, and a **middleware pipeline** (a chain of steps every request passes through).
- MVC and Web API are **unified**. One `Controller` base class can return both HTML views and JSON.
- **High performance:** consistently near the top of the TechEmpower benchmarks. It also supports **side-by-side versioning** (different apps can use different .NET versions on the same machine).
- Since .NET 5 the product is just called ".NET" (for example **.NET 8 LTS**, long-term support). "Core" lives on only in the name **ASP.NET Core**.

**Say this in the interview:**
> "ASP.NET Core MVC is Microsoft's open-source, cross-platform framework for building web apps and APIs using the Model-View-Controller pattern. It runs on its own server, Kestrel, so it does not need IIS or System.Web. It has dependency injection, configuration, logging and a middleware pipeline built in, and one controller class serves both views and JSON."

**Tip:** Mention ".NET 8" and "Kestrel" by name. It shows you know the current version.

### Q2. Differentiate between ASP .NET Webforms vs MVC vs MVC core ?

**In simple words:** **Web Forms** is the oldest. It works with button-click events and hides HTML behind server controls. **MVC** gave developers full control of HTML and clean separation of code. **ASP.NET Core MVC** is MVC rebuilt from scratch to be cross-platform, fast, and with DI and middleware built in.

**Real-life example:** Web Forms is an automatic car: easy, but you cannot control much. MVC is a manual car: more control. ASP.NET Core MVC is a new electric car: full control, lighter, faster, and it can drive on any road (any operating system).

**How it works / key points:**
- **ViewState:** a hidden field in Web Forms that stores page state. It makes pages heavy.
- **Postback:** the Web Forms page sends itself back to the server on every click.
- **Tag Helpers:** Core features that look like HTML attributes (for example `asp-for`) and generate clean HTML.

| Aspect | Web Forms | ASP.NET MVC (5.x) | ASP.NET Core MVC |
|---|---|---|---|
| Pattern | Page Controller, event-driven | MVC | MVC (plus Razor Pages and Minimal APIs) |
| State | ViewState, postbacks | Stateless, no ViewState | Stateless, no ViewState |
| HTML control | Low (server controls generate it) | Full | Full (Tag Helpers) |
| Platform | Windows / .NET Framework | Windows / .NET Framework | Cross-platform / .NET 8+ |
| Hosting | IIS only | IIS only | Kestrel, IIS, Nginx, Docker |
| DI | None built in | Third-party | Built in |
| Pipeline | HTTP Modules/Handlers (`Global.asax`) | HTTP Modules/Handlers | Middleware (`Program.cs`) |
| Config | `web.config` | `web.config` | `appsettings.json`, env vars, etc. |
| Testability | Poor | Good | Excellent |
| Web API | Separate | Separate `ApiController` | Unified with MVC |
| Open source | No | Partially | Yes |

**Say this in the interview:**
> "Web Forms is event-driven and uses ViewState and postbacks, so it gives little control over HTML. ASP.NET MVC introduced separation of concerns and full HTML control, but still only on Windows. ASP.NET Core MVC is the cross-platform rewrite with built-in DI, a middleware pipeline, Kestrel hosting and JSON configuration, and it merges MVC and Web API into one framework."

### Q3. Explain MVC Architecture ?

**In simple words:** MVC splits an app into three parts. The **Model** holds data and business rules. The **View** shows the screen. The **Controller** receives the request, talks to the model, and picks which view to show.

**Real-life example:** A restaurant. The **waiter (Controller)** takes your order. The **kitchen (Model)** prepares the food using recipes (business rules). The **plate presentation (View)** is what you finally see. The waiter never cooks, and the kitchen never talks to you directly.

**How it works / key points:**
- **Model:** domain or data classes, validation, business rules.
- **View:** a Razor `.cshtml` template that only displays data.
- **Controller:** a class with **action methods** (public methods that handle a URL). It receives input, calls services and returns an `IActionResult` (the result type: a view, JSON, redirect, and so on).
- **Flow:** Request → Routing → Controller action → Model/services → View (or JSON) → Response.
- **Benefits:** separation of concerns (each part has one job), testability, parallel development (UI and backend developers work at the same time), clean URLs.

**Code example:**
```csharp
public class ProductsController : Controller          // Controller: handles /Products/... URLs
{
    private readonly IProductService _svc;            // service that talks to the Model/data
    public ProductsController(IProductService svc) => _svc = svc;   // injected by DI

    public IActionResult Index()                      // action for GET /Products
    {
        var products = _svc.GetAll();   // Model: get the data
        return View(products);          // View: send data to Index.cshtml to render
    }
}
```

**Say this in the interview:**
> "MVC separates an application into Model, View and Controller. The model holds the data and business logic, the view only renders the UI, and the controller handles the request, calls the model and chooses the view. This separation makes the code easier to test and lets teams work in parallel."

**Common mistake:** Putting business logic inside the controller or the view. Keep controllers thin and push logic into services.

### Q4. Why do we have wwwroot folder ?

**In simple words:** `wwwroot` is the **web root**. It is the only folder whose files (CSS, JavaScript, images, libraries) the browser can download directly. Everything else in the project stays private.

**Real-life example:** A shop window. Customers can see and take whatever is in the window (wwwroot). The back store room (your C# code, config files) is locked.

**How it works / key points:**
- Files are served by `app.UseStaticFiles()`. In .NET 9+ you can also use `app.MapStaticAssets()`, which adds **fingerprinting** (a hash in the file name so browsers re-download changed files) and compression.
- It is a **security boundary**. Source code, `appsettings.json` and anything else outside `wwwroot` cannot be downloaded.
- `~/` in Razor means "the web root", for example `<img src="~/images/logo.png" />`.
- You can change the folder with `WebApplicationOptions.WebRootPath`.

**Code example:**
```csharp
var app = builder.Build();
app.UseStaticFiles();   // serve files from wwwroot, e.g. /css/site.css -> wwwroot/css/site.css
```

**Say this in the interview:**
> "wwwroot is the web root folder. Only files inside it, like CSS, JavaScript and images, are served to the browser through the static files middleware. It acts as a security boundary, so source code and appsettings.json can never be downloaded."

### Q5. Explain the importance of appsettings.json ?

**In simple words:** `appsettings.json` is the main **settings file** of an ASP.NET Core app. It stores things like connection strings, logging levels and your own custom options. It replaces the old `web.config` for app settings.

**Real-life example:** The settings menu on your phone. You change brightness or language there, without rebuilding the phone. In the same way you change settings in this file without changing code.

**How it works / key points:**
- **Hierarchical JSON:** nested sections map neatly to C# classes.
- **Environment-specific overrides:** `appsettings.Development.json` and `appsettings.Production.json` are picked based on the `ASPNETCORE_ENVIRONMENT` variable.
- It is one of several **configuration providers** (sources of settings). Later providers override earlier ones: appsettings.json → appsettings.{Env}.json → User Secrets (Development only) → environment variables → command-line args.
- **Reloads on change** (`reloadOnChange: true`). `IOptionsMonitor` / `IOptionsSnapshot` can pick up the new values.
- **Never put secrets in it.** Use **User Secrets** locally, and **Azure Key Vault** or environment variables when deployed.

**Code example:**
```json
{
  "ConnectionStrings": { "Default": "Server=.;Database=Shop;Trusted_Connection=True;" },  // DB connection
  "Smtp": { "Host": "smtp.example.com", "Port": 587 },                                   // custom section
  "Logging": { "LogLevel": { "Default": "Information" } }                                // log level
}
```
(JSON does not really allow comments; they are shown here only to explain.)

**Say this in the interview:**
> "appsettings.json is the main configuration file in ASP.NET Core. It holds connection strings, logging levels and custom settings in hierarchical JSON, and environment files like appsettings.Production.json override it. It is just one provider, so environment variables and command-line arguments can override it too. I never store secrets there; I use User Secrets locally and Key Vault in the cloud."

**Common mistake:** Committing passwords or API keys in `appsettings.json` to Git.

### Q6. How to read configurations from appsettings.json ?

**In simple words:** There are two ways. You can read a key directly with `IConfiguration`. Or, better, you can load a whole section into a C# class using the **Options pattern** (`IOptions<T>`), which gives you strong typing.

**Real-life example:** Direct access is like reading one line from a printed menu. The Options pattern is like getting a neatly filled form where every field already has the right type (number, text).

**How it works / key points:**
- `builder.Configuration["Section:Key"]` reads one value. The colon `:` walks into nested sections.
- **POCO** = "plain old CLR object", a simple class with properties.
- **Options pattern:** bind a section to a POCO once, then inject `IOptions<T>` wherever you need it.
- You can **validate** settings at startup so the app fails fast if a value is missing.

**Code example:**
```csharp
// 1. Direct access
var host = builder.Configuration["Smtp:Host"];                 // read one string value
var port = builder.Configuration.GetValue<int>("Smtp:Port");   // read and convert to int
var cs   = builder.Configuration.GetConnectionString("Default"); // reads ConnectionStrings:Default

// 2. Options pattern (preferred)
public class SmtpSettings { public string Host { get; set; } = ""; public int Port { get; set; } }

builder.Services.Configure<SmtpSettings>(builder.Configuration.GetSection("Smtp")); // bind section to class
// or, with validation:
builder.Services.AddOptions<SmtpSettings>()
       .Bind(builder.Configuration.GetSection("Smtp"))  // bind the "Smtp" section
       .ValidateDataAnnotations()                       // check [Required], [Range], etc.
       .ValidateOnStart();                              // fail at startup, not at first use

public class EmailService(IOptions<SmtpSettings> opts)  // inject the options
{
    private readonly SmtpSettings _smtp = opts.Value;   // .Value gives the typed object
}
```

| Interface | Lifetime | Reloads on change? | Use |
|---|---|---|---|
| `IOptions<T>` | Singleton | No | Static config that does not change |
| `IOptionsSnapshot<T>` | Scoped | Yes, per request | Fresh values for each request |
| `IOptionsMonitor<T>` | Singleton | Yes, live, with `OnChange` | Singletons that need live values |

**Say this in the interview:**
> "For a quick read I inject IConfiguration and use keys like 'Smtp:Host'. For real code I prefer the Options pattern: I bind a section to a class with Configure or AddOptions, add validation with ValidateOnStart, and inject IOptions of T. If I need values that reload at runtime, I use IOptionsSnapshot or IOptionsMonitor."

### Q7. What is dependency injection ?

**In simple words:** **Dependency Injection (DI)** means a class does not create the objects it needs with `new`. Instead, someone outside gives them to it, usually through the constructor. It is a form of **Inversion of Control (IoC)**: the control of creating objects moves from the class to a container.

**Real-life example:** A chef in a hotel does not go to the market to buy vegetables. The hotel supplies the ingredients. The chef just asks: "I need tomatoes." If the supplier changes, the chef does not care.

**How it works / key points:**
- A **dependency** is any object a class needs to do its job (a repository, a logger, an email sender).
- The class depends on an **abstraction** (an interface), not a concrete class. This is the **Dependency Inversion Principle**.
- An **IoC container** creates the objects and manages their lifetimes. In .NET it is `IServiceCollection` (where you register) and `IServiceProvider` (which builds objects).

**Code example:**
```csharp
// Without DI: tightly coupled, hard to test
public class OrderService { private readonly SqlRepo _repo = new SqlRepo(); }

// With DI: the dependency is passed in from outside
public class OrderService(IOrderRepo repo) { }   // container supplies IOrderRepo
```

**Say this in the interview:**
> "Dependency injection is a design pattern where a class receives its dependencies from outside, usually through the constructor, instead of creating them with new. It is a form of inversion of control. In .NET, the built-in container, IServiceCollection and IServiceProvider, creates these objects and manages their lifetimes."

### Q8. Why do we need dependency injection ?

**In simple words:** DI gives **loose coupling**: classes are not glued to specific implementations. You can swap an implementation (for example use a fake in tests) without touching the class that uses it. The container also manages how long objects live.

**Real-life example:** A phone charger with a standard USB port. You can plug in any brand of cable. If the phone had a cable soldered in, you would need a new phone when the cable broke.

**How it works / key points:**
- **Testability:** inject fakes or **mocks** (pretend objects) in unit tests.
- **Maintainability:** change the implementation in one registration line.
- **Lifetime management:** singleton, scoped and transient lifetimes, plus disposal, are handled in one place.
- **Single Responsibility:** classes do not build their own dependency graphs.
- **Configuration:** use different implementations per environment, for example a fake email sender in Development.

**Code example:**
```csharp
if (builder.Environment.IsDevelopment())
    builder.Services.AddScoped<IEmailSender, FakeEmailSender>();  // dev: no real emails
else
    builder.Services.AddScoped<IEmailSender, SmtpEmailSender>();  // prod: real SMTP
// Controllers just ask for IEmailSender and never change.
```

**Say this in the interview:**
> "We need DI for loose coupling. It lets me swap implementations, for example a mock in unit tests or a fake email sender in development, by changing one registration line. The container also manages lifetimes and disposal centrally, and classes stay focused on their single responsibility."

### Q9. How do we implement dependency injection ?

**In simple words:** Three steps. Create an interface and a class. **Register** the mapping in `Program.cs`. Then **ask for the interface** in a constructor, and the framework fills it in automatically.

**Real-life example:** Registering at a staffing agency. You tell the agency, "When someone asks for a driver, send Ravi." Later a company just asks for "a driver" and gets Ravi.

**How it works / key points:**
- **Registration:** `builder.Services.AddScoped<IFoo, Foo>()` means "when someone asks for `IFoo`, give them a `Foo`".
- **Resolution:** when ASP.NET Core creates a controller, it looks at the constructor and supplies every registered type.
- **Primary constructor** (C# 12): parameters written right after the class name.

**Code example:**
```csharp
// 1. Abstraction and implementation
public interface IProductRepository { IEnumerable<Product> GetAll(); }
public class SqlProductRepository : IProductRepository { /* ... */ }

// 2. Register (Program.cs): IProductRepository -> SqlProductRepository, one per request
builder.Services.AddScoped<IProductRepository, SqlProductRepository>();

// 3. Consume (constructor injection; C# 12 primary constructor)
public class ProductsController(IProductRepository repo) : Controller  // framework passes repo
{
    public IActionResult Index() => View(repo.GetAll());               // use it
}
```

**Say this in the interview:**
> "I define an interface and an implementation, register the mapping in Program.cs with AddScoped, AddTransient or AddSingleton, and then request the interface in the constructor. The framework resolves the whole dependency graph automatically when it creates the controller."

### Q10. What is the use of Middleware ?

**In simple words:** **Middleware** are small components joined into a **pipeline**. Every HTTP request passes through them one by one. Each one can look at or change the request, then pass it on (or stop it), and look at or change the response on the way back.

**Real-life example:** Airport security. You pass the ticket check, then the ID check, then the bag scan, then boarding. Any checkpoint can stop you. On the way back, you pass them in reverse order.

**How it works / key points:**
- Examples: exception handling, HTTPS redirection, static files, routing, **CORS** (rules for which other websites may call your API), authentication, authorization, session, response caching, endpoints.
- **Order matters.** Middleware runs in the order you register it, and the response passes back in reverse.
- **Short-circuit:** a middleware can stop the pipeline and return a response immediately (for example static files returning a CSS file).
- It replaces **HTTP Modules and Handlers** from classic ASP.NET.
- `app.Use(...)` calls the next one. `app.Run(...)` is **terminal** (ends the pipeline). `app.Map(...)` **branches** the pipeline by path.

**Code example:**
```csharp
app.UseExceptionHandler("/Error"); // catch errors from everything below
app.UseHttpsRedirection();         // send http:// requests to https://
app.UseStaticFiles();              // serve wwwroot files and stop here if found
app.UseRouting();                  // find which endpoint matches the URL
app.UseCors();                     // apply cross-origin rules
app.UseAuthentication();           // who are you?
app.UseAuthorization();            // are you allowed?
app.UseSession();                  // load session data
app.MapControllers();              // run the matching controller action
```

**Say this in the interview:**
> "Middleware are components in the request pipeline. Each one can inspect or modify the request, call the next middleware or short-circuit, and then work on the response on the way back. Order matters, so for example authentication must come before authorization. It replaces HTTP modules and handlers from classic ASP.NET."

**Common mistake:** Putting `UseAuthorization()` before `UseAuthentication()`. The user is not known yet, so authorization fails.

### Q11. How to create a Middle ware ?

**In simple words:** Write a class that takes `RequestDelegate next` in its constructor and has an `InvokeAsync(HttpContext)` method. Register it with `app.UseMiddleware<T>()`. For tiny jobs, write an inline `app.Use(...)` lambda.

**Real-life example:** Adding a new checkpoint at the airport: you build the booth (class), decide what it checks (InvokeAsync), and place it in the line (UseMiddleware).

**How it works / key points:**
- `RequestDelegate next` = "the next middleware in the line". Calling `await next(context)` passes the request on.
- `HttpContext` = everything about the current request and response.
- Convention-based middleware is a **singleton** (one instance for the whole app). So inject **scoped** services as parameters of `InvokeAsync`, not in the constructor.
- The alternative is to implement **`IMiddleware`** (factory-activated). That class is registered in DI and can have a scoped lifetime.

**Code example:**
```csharp
// Convention-based middleware
public class RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> log)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var sw = Stopwatch.StartNew();               // start timer (request going in)
        await next(context);                         // call the next middleware
        sw.Stop();                                   // response coming back
        log.LogInformation("{Path} took {Ms} ms", context.Request.Path, sw.ElapsedMilliseconds);
    }
}

// Extension method for a clean registration
public static class RequestTimingExtensions
{
    public static IApplicationBuilder UseRequestTiming(this IApplicationBuilder app)
        => app.UseMiddleware<RequestTimingMiddleware>();   // add it to the pipeline
}

// Program.cs
app.UseRequestTiming();

// Inline
app.Use(async (ctx, next) =>
{
    ctx.Response.Headers["X-App"] = "Shop";   // add a response header
    await next(ctx);                          // continue the pipeline
});
```

**Say this in the interview:**
> "I create a class with a constructor that takes RequestDelegate next and an InvokeAsync method that receives HttpContext. Inside, I do my work, call await next, and optionally do more work on the response. I register it with UseMiddleware, usually wrapped in an extension method. Because this middleware is a singleton, I inject scoped services into InvokeAsync, or I implement IMiddleware instead."

**Common mistake:** Injecting a scoped service like `DbContext` into the middleware constructor. It becomes captured for the app's lifetime.

### Q12. What does startup.cs file do ?

**In simple words:** In ASP.NET Core 2.x to 5.0, `Startup.cs` was the class that set up the app. Its `ConfigureServices` method registered services in DI, and its `Configure` method built the middleware pipeline. Since **.NET 6**, the **minimal hosting model** puts both into `Program.cs`.

**Real-life example:** Opening a shop. First you hire staff and buy equipment (ConfigureServices). Then you decide the customer path: door, counter, cashier (Configure). Older versions kept this plan in a separate notebook (Startup.cs); now it is all on one page (Program.cs).

**How it works / key points:**
- `ConfigureServices(IServiceCollection services)`: register services.
- `Configure(IApplicationBuilder app, IWebHostEnvironment env)`: add middleware.
- In .NET 8, everything before `builder.Build()` is the old `ConfigureServices`; everything after is the old `Configure`.
- `Startup.cs` still works in .NET 8 if you use the generic host (`webBuilder.UseStartup<Startup>()`). New templates just do not generate it.

**Code example:**
```csharp
// Classic (.NET Core 3.1 / 5)
public class Startup
{
    public Startup(IConfiguration config) => Configuration = config;   // config injected
    public IConfiguration Configuration { get; }

    public void ConfigureServices(IServiceCollection services)         // 1. register services
    {
        services.AddControllersWithViews();
        services.AddScoped<IProductRepository, SqlProductRepository>();
    }

    public void Configure(IApplicationBuilder app, IWebHostEnvironment env) // 2. build pipeline
    {
        if (env.IsDevelopment()) app.UseDeveloperExceptionPage();
        app.UseRouting();
        app.UseAuthorization();
        app.UseEndpoints(e => e.MapDefaultControllerRoute());
    }
}
```

```csharp
// .NET 6/7/8 minimal hosting: Program.cs
var builder = WebApplication.CreateBuilder(args);
// == ConfigureServices ==
builder.Services.AddControllersWithViews();                          // MVC services
builder.Services.AddScoped<IProductRepository, SqlProductRepository>();

var app = builder.Build();                                           // container is built here
// == Configure ==
if (app.Environment.IsDevelopment()) app.UseDeveloperExceptionPage();
app.UseStaticFiles();
app.UseRouting();
app.UseAuthorization();
app.MapDefaultControllerRoute();                                     // {controller=Home}/{action=Index}/{id?}
app.Run();                                                           // start listening
```

**Say this in the interview:**
> "Startup.cs was the bootstrap class in ASP.NET Core 2 to 5. ConfigureServices registered services in the DI container, and Configure built the middleware pipeline. From .NET 6 the minimal hosting model merged both into Program.cs: builder.Services replaces ConfigureServices, and the app.Use calls after Build replace Configure. Startup still works if you opt in."

### Q13. ConfigureServices vs Configure method ?

**In simple words:** `ConfigureServices` decides **what** services the app has (DI registration). `Configure` decides **how** each request flows (the middleware pipeline). `ConfigureServices` always runs first.

**Real-life example:** For a wedding, first you book the caterer, decorator and band (ConfigureServices). Then you plan the order of the day: welcome, ceremony, dinner, dance (Configure).

| | ConfigureServices | Configure |
|---|---|---|
| Purpose | Register services (DI) | Build the middleware pipeline |
| Parameter | `IServiceCollection` | `IApplicationBuilder` (plus any injectable services) |
| Order | Called first | Called after the container is built |
| Required? | Optional | Required |
| .NET 8 equivalent | `builder.Services.Add...()` before `Build()` | `app.Use...()` / `app.Map...()` after `Build()` |

**Say this in the interview:**
> "ConfigureServices registers services into the DI container using IServiceCollection, and it runs first. Configure builds the HTTP pipeline using IApplicationBuilder after the container is ready. In .NET 8 these map to builder.Services calls before Build and app.Use or app.Map calls after Build."

### Q14. Explain the different Ways of doing DI?

**In simple words:** The main ways are: **constructor injection** (best), **method/action injection** with `[FromServices]`, injection into **Minimal API** parameters, `@inject` in **Razor views**, and the **service locator** style (`HttpContext.RequestServices`), which is an anti-pattern. **Property injection** is not supported by the built-in container.

**Real-life example:** Getting tools for a job. Constructor injection: tools are in your bag on day one. Method injection: someone hands you a tool only for one task. Service locator: you search the store room yourself every time, and nobody knows what you depend on.

**How it works / key points:**
- **Anti-pattern** = a common approach that looks fine but causes problems. Service locator hides dependencies, which makes testing hard.
- **Keyed services** (.NET 8): register several implementations of one interface under different keys and pick one by key.
- Property injection needs a third-party container such as **Autofac**.

**Code example:**
```csharp
// 1. Constructor injection (preferred)
public class OrdersController(IOrderService orders) : Controller { }

// 2. Action/method injection: only this action gets the service
public IActionResult Report([FromServices] IReportService rpt) => View(rpt.Build());

// 3. Minimal API parameter injection: services resolved from DI automatically
app.MapGet("/orders", (IOrderService svc) => svc.GetAll());

// 4. View injection (inside a .cshtml file)
// @inject IStringLocalizer<Home> Localizer

// 5. Middleware InvokeAsync parameters (for scoped services)
public async Task InvokeAsync(HttpContext ctx, IUnitOfWork uow) { /* ... */ }

// 6. Service locator (avoid: hides dependencies)
var svc = HttpContext.RequestServices.GetRequiredService<IOrderService>();

// 7. Keyed services (.NET 8)
builder.Services.AddKeyedScoped<IPayment, StripePayment>("stripe");   // register under key "stripe"
public class Checkout([FromKeyedServices("stripe")] IPayment pay) { } // ask for that key
```

**Say this in the interview:**
> "Constructor injection is the default and the one I prefer. I also use [FromServices] for action injection when only one action needs a service, parameter injection in Minimal APIs and middleware InvokeAsync, and @inject in Razor views. .NET 8 adds keyed services. I avoid the service locator pattern, and property injection needs a container like Autofac."

### Q15. Explain Scoped vs Transient vs Singleton ?

**In simple words:** These are **service lifetimes**, meaning how long one object lives. **Transient:** a new object every time someone asks. **Scoped:** one object per HTTP request. **Singleton:** one object for the whole app, shared by all users.

**Real-life example:** At a hotel. **Transient** = a paper napkin: you get a new one every time. **Scoped** = your room key card: one card for your whole stay (one request), then it is thrown away. **Singleton** = the hotel lobby: one lobby shared by every guest for the life of the hotel.

**How it works / key points:**

| Lifetime | Instance created | Shared across | Typical use |
|---|---|---|---|
| `AddTransient` | Every time it is resolved | Nothing | Light, stateless helpers |
| `AddScoped` | Once per request | Same request | `DbContext`, unit of work, per-request user context |
| `AddSingleton` | Once per app | All requests and users | Caches, config, `HttpClient` handlers, loggers |

- **Captive dependency pitfall:** never inject a Scoped or Transient service into a Singleton. The singleton "captures" it for the app's whole life (for example a stale `DbContext`). In Development, **scope validation** throws an error for this.
- Singletons must be **thread-safe** (safe when many requests use them at the same time).
- To use scoped services from a singleton or background service, create a scope: `using var scope = provider.CreateScope();`.

**Code example:**
```csharp
builder.Services.AddTransient<IEmailBuilder, EmailBuilder>();          // new object every time
builder.Services.AddScoped<AppDbContext>();                            // one per HTTP request
builder.Services.AddSingleton<ICacheService, MemoryCacheService>();    // one for the whole app

// Using a scoped service inside a singleton/background service:
using var scope = provider.CreateScope();                              // make a mini "request"
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();     // safe scoped instance
```

**Say this in the interview:**
> "Transient creates a new instance every time it is requested, Scoped creates one instance per HTTP request, and Singleton creates one instance for the entire application. I use Scoped for DbContext, Singleton for caches and configuration, and Transient for lightweight stateless helpers. I am careful never to inject a scoped service into a singleton, because that creates a captive dependency."

**Common mistake:** Registering `DbContext` as Singleton. It is not thread-safe and holds stale data.

### Q16. What is Razor ?

**In simple words:** **Razor** is the syntax ASP.NET uses to mix C# and HTML in `.cshtml` files. You write `@` before C# code. The server compiles the page into a C# class and turns it into plain HTML before sending it to the browser.

**Real-life example:** A greeting card template: "Dear @Name, happy birthday!" The printer fills in each name and prints a finished card. The receiver never sees the template.

**How it works / key points:**
- Output is **HTML-encoded by default**. This protects against **XSS** (cross-site scripting, where an attacker injects a script). `@Html.Raw` turns encoding off, so use it carefully.
- Features: **layouts** (`_Layout.cshtml`, the shared page frame), **partial views** (reusable pieces), sections, `_ViewImports`, `_ViewStart`, **Tag Helpers**, **View Components**.
- Related: **Razor Pages** (page-focused, use `@page`), and **Blazor** (Razor components that run C# interactively).

**Code example:**
```cshtml
@model List<Product>                         @* this view receives a list of products *@
<h2>Products (@Model.Count)</h2>             @* @ switches to C# *@
@foreach (var p in Model)                    @* normal C# loop *@
{
    <p>@p.Name - @p.Price.ToString("C")</p>  @* values are HTML-encoded automatically *@
}
<a asp-controller="Products" asp-action="Edit" asp-route-id="5">Edit</a>  @* Tag Helper builds /Products/Edit/5 *@
```

**Say this in the interview:**
> "Razor is the view engine and syntax in ASP.NET. It lets me mix C# and HTML in .cshtml files using the @ symbol, and the views are compiled into C# classes that render HTML on the server. Output is HTML-encoded by default, which protects against XSS, and it supports layouts, partial views, Tag Helpers and view components."

### Q17. How to pass Model data to a View ?

**In simple words:** In the controller, pass the object to `View(model)`. In the view, write `@model TypeName` at the top. Now you use the data through the `Model` property, with full type safety.

**Real-life example:** A delivery person (controller) hands a labeled box (model) to you (view). The label (`@model`) tells you exactly what is inside.

**How it works / key points:**
- Other ways exist: `ViewData`, `ViewBag` and `TempData` (see Parts 3 and 4). The **strongly typed model** is the recommended one.

**Code example:**
```csharp
public IActionResult Details(int id)
{
    var product = _repo.Get(id);       // load data
    return View(product);              // pass the model to Details.cshtml
}
```

```cshtml
@model Product                         @* declare the model type *@
<h1>@Model.Name</h1>                   @* typed access with IntelliSense *@
```

**Say this in the interview:**
> "I pass the model object to View(model) from the controller, and in the view I declare @model with the type at the top. Then I access the data through the Model property with IntelliSense and compile-time checks. ViewData, ViewBag and TempData also exist, but the strongly typed model is the recommended way."

### Q18. What is the use of Strongly typed views ?

**In simple words:** A **strongly typed view** says which class it uses with `@model`. Because of that, you get **compile-time checking**, IntelliSense, safe refactoring and Tag Helper binding (`asp-for`), instead of fragile string keys or `dynamic` lookups.

**Real-life example:** Filling a form with clearly labeled boxes ("Email", "Phone") versus writing on a blank sheet. With labels, mistakes are caught early.

**How it works / key points:**
- Typos become **compile errors**, not runtime errors.
- **Model binding** (turning form fields back into a C# object) and validation messages work automatically.

**Code example:**
```cshtml
@model RegisterViewModel                       @* the view knows its model type *@
<form asp-action="Register">                   @* posts to the Register action *@
    <input asp-for="Email" />                  @* builds name="Email", type, value, validation attrs *@
    <span asp-validation-for="Email"></span>   @* shows the validation error for Email *@
</form>
```

**Say this in the interview:**
> "Strongly typed views declare their model with @model, so I get IntelliSense, compile-time errors instead of runtime errors, and safe refactoring. Tag Helpers like asp-for bind directly to model properties, so model binding and validation messages work automatically."

### Q19. Explain the concept of ViewModel in MVC ?

**In simple words:** A **ViewModel** is a class made for **one specific view**. It holds exactly the data that the view needs, taken from one or more models plus UI-only fields. This way you do not expose your database (EF) entities directly.

**Real-life example:** A boarding pass. The airline database has hundreds of fields about you, but the boarding pass shows only what the gate agent needs: name, seat, gate, time.

**How it works / key points:**
- It combines several models into one strongly typed object.
- It prevents **over-posting** (also called mass assignment): an attacker adds extra form fields like `IsAdmin=true`. Only the fields in the ViewModel get bound.
- It holds view-specific validation attributes.
- **DTO** (data transfer object) = a simple class used only to carry data.

**Code example:**
```csharp
public class OrderDetailsViewModel
{
    public string CustomerName { get; set; } = "";                     // from Customer entity
    public List<OrderLineDto> Lines { get; set; } = [];                // from Order lines
    public decimal Total => Lines.Sum(l => l.Price * l.Qty);           // calculated for display
    public IEnumerable<SelectListItem> ShippingOptions { get; set; } = []; // UI-only dropdown data
}
```

**Say this in the interview:**
> "A ViewModel is a class shaped for a specific view. It combines data from several models plus UI-only fields like dropdown lists, so the view stays strongly typed. It also protects against over-posting, because only the fields I put in the ViewModel can be bound, and I never expose EF entities directly."

### Q20. What is Kestrel Web Server ?

**In simple words:** **Kestrel** is ASP.NET Core's built-in web server. It is fast, cross-platform, included by default, and runs **in-process** (inside the same process as your app).

**Real-life example:** A food truck's own kitchen. It comes with the truck, so it can cook anywhere without renting a restaurant kitchen (IIS).

**How it works / key points:**
- Uses **async I/O** (does not block threads while waiting), so it is very fast. Supports HTTP/1.1, HTTP/2, HTTP/3, HTTPS and WebSockets.
- Runs anywhere .NET runs: Windows, Linux, macOS, containers.
- Configured in `appsettings.json` (`"Kestrel": { "Endpoints": ... }`) or with `builder.WebHost.ConfigureKestrel(...)`.

**Code example:**
```csharp
builder.WebHost.ConfigureKestrel(options =>
{
    options.ListenAnyIP(5000);                          // plain HTTP on port 5000
    options.Limits.MaxRequestBodySize = 10_000_000;     // limit uploads to about 10 MB
});
```

**Say this in the interview:**
> "Kestrel is the default, cross-platform, high-performance web server built into ASP.NET Core. It runs in-process with the app, uses async I/O, and supports HTTP/1.1, HTTP/2, HTTP/3, HTTPS and WebSockets. I configure it through appsettings.json or ConfigureKestrel."

### Q21. Why Kestrel when we have IIS server ?

**In simple words:** **IIS** works only on Windows and was tied to `System.Web`. ASP.NET Core needed a light, cross-platform server that ships with the app. That is Kestrel. You can still put IIS, Nginx or Apache **in front** of Kestrel as a reverse proxy.

**Real-life example:** Kestrel is the chef who can cook anywhere. IIS is a full restaurant building with a receptionist, security and manager. You can use the chef alone, or put him inside the restaurant.

| | Kestrel | IIS |
|---|---|---|
| Platform | Cross-platform | Windows only |
| Weight | Lightweight, in-process | Full-featured server |
| Features | Fast HTTP serving | Process management, Windows auth, port sharing, rich management |
| Use | Edge server (since 2.0) or behind a proxy | As reverse proxy / host via ASP.NET Core Module |

**How it works / key points:**
- On IIS, the **ASP.NET Core Module (ANCM)** runs the app either **in-process** (inside `w3wp.exe`, the IIS worker process; this is the default and fastest) or **out-of-process** (IIS forwards requests to Kestrel).

**Say this in the interview:**
> "IIS is Windows-only and was tied to System.Web, but ASP.NET Core is cross-platform, so it needed its own lightweight server, which is Kestrel. Kestrel can face the internet directly since version 2.0, but in production we often put IIS or Nginx in front as a reverse proxy. On IIS, the ASP.NET Core Module hosts the app in-process by default, or out-of-process by forwarding to Kestrel."

### Q22. What is the concept of Reverse proxy ?

**In simple words:** A **reverse proxy** is a server that sits in front of your app. Clients talk to it, it forwards the request to your app (Kestrel), then sends back the response. Clients never talk to the app server directly. Examples: IIS, Nginx, Apache, YARP, Azure Front Door.

**Real-life example:** A hotel reception desk. Guests never walk into the kitchen or the laundry. They ask reception, and reception passes the request to the right team and brings back the answer.

**How it works / key points:**
- Benefits: **SSL/TLS termination** (the proxy handles HTTPS encryption), **load balancing** (spreading traffic over many servers), caching, compression, one public port for many apps, security filtering, and a smaller **attack surface**.
- Configure **Forwarded Headers** so the app sees the real client IP and the real scheme (http or https), not the proxy's.
- **Forward proxy vs reverse proxy:** a forward proxy acts for **clients** (for example an office proxy). A reverse proxy acts for **servers**.

**Code example:**
```csharp
app.UseForwardedHeaders(new ForwardedHeadersOptions
{
    // read X-Forwarded-For (real client IP) and X-Forwarded-Proto (real http/https) from the proxy
    ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto
});
```

**Say this in the interview:**
> "A reverse proxy like Nginx, IIS or YARP receives client requests and forwards them to the backend app, so clients never hit Kestrel directly. It gives SSL termination, load balancing, caching and security filtering. In the app I enable forwarded headers so I still see the real client IP and scheme. A forward proxy is the opposite: it acts on behalf of clients."

### Q23. What are cookies ?

**In simple words:** **Cookies** are small name-value pieces of text (about **4 KB** each). The server sends them in the **`Set-Cookie`** header. The browser saves them and sends them back automatically in the **`Cookie`** header on every later request to the same domain.

**Real-life example:** A coat-check token at a club. You get a small token when you arrive, and you show it each time you come back so they know which coat is yours.

**How it works / key points:**
- **Session cookie:** no expiry date. Deleted when the browser closes.
- **Persistent cookie:** has `Expires` / `Max-Age`, so it survives browser restarts.
- Security flags:
  - **`HttpOnly`**: JavaScript cannot read it (protects against XSS theft).
  - **`Secure`**: sent only over HTTPS.
  - **`SameSite`**: limits sending it from other sites (protects against **CSRF**, cross-site request forgery).

**Code example:**
```csharp
Response.Cookies.Append("theme", "dark", new CookieOptions   // send Set-Cookie: theme=dark
{
    Expires = DateTimeOffset.UtcNow.AddDays(30),  // persistent: lives 30 days
    HttpOnly = true,                              // no JavaScript access
    Secure = true,                                // HTTPS only
    SameSite = SameSiteMode.Lax                   // CSRF protection
});
var theme = Request.Cookies["theme"];             // read the cookie on a later request
Response.Cookies.Delete("theme");                 // tell the browser to remove it
```

**Say this in the interview:**
> "Cookies are small name-value strings, about 4 KB each, that the server sets with the Set-Cookie header and the browser sends back automatically with each request to that domain. Without an expiry they are session cookies; with Expires or Max-Age they are persistent. I always set HttpOnly, Secure and SameSite for security."

**Common mistake:** Storing sensitive data (like a password) in a plain cookie. Users can read and edit cookies.

### Q24. What is the need session management ?

**In simple words:** **HTTP is stateless**: the server forgets you after every request. **Session management** is how we remember user-specific things (who is logged in, cart items, preferences, wizard steps) across many requests.

**Real-life example:** A shopkeeper with no memory. Every time you return to the counter he asks "Who are you? What did you buy?" A loyalty card (session) lets him remember you.

**How it works / key points:**
- **Stateless** = each request is independent and carries no memory of earlier ones.
- Without session management, a user would have to log in on every page, and a shopping cart would empty on every click.

**Say this in the interview:**
> "HTTP is stateless, so the server does not remember a user between requests. Session management lets us keep user-specific state, like login identity, cart contents, preferences or wizard steps, across multiple requests."

### Q25. What are the various ways of doing Session management in ASP.NET ?

**In simple words:** You can store state on the **client** (cookies, query strings, hidden fields, and ViewState in classic Web Forms) or on the **server** (Session, TempData, cache, database). Core MVC also has **ViewData** and **ViewBag**, but those only pass data within a single request.

**Real-life example:** Remembering a customer's order. You can give the customer a written slip to carry (client-side), or write it in your own notebook and give them a token number (server-side).

| Technique | Where stored | Scope |
|---|---|---|
| Cookies | Browser | Across requests |
| Query string | URL | One navigation |
| Hidden fields | HTML form | One postback |
| Session | Server (memory, Redis, SQL) | Per user, across requests |
| TempData | Cookie (default) or session | Until read (next request) |
| ViewData / ViewBag | Server memory | Current request only |
| Cache (`IMemoryCache`, `IDistributedCache`) | Server | App-wide |
| Database | Server | Persistent |
| JWT / auth cookie | Client | Identity across requests |

**Say this in the interview:**
> "On the client side we have cookies, query strings, hidden fields and, in Web Forms, ViewState. On the server side we have Session, TempData, cache and the database. ViewData and ViewBag only live for the current request, TempData survives until it is read, and for identity we usually use an auth cookie or a JWT."

**Tip:** Client-side storage can be read and changed by the user, so never trust it without validation.

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
