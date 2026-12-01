# Part 9 - SOLID Principles, Dependency Injection (DI) and IOC

[<- Module 2 - .NET / C#](README.md)

### Q80. What is SOLID?

**In simple words:** SOLID is a set of **five design rules** for writing classes. They make code easier to change, extend and test. They were made popular by **Robert C. Martin (Uncle Bob)**.

**Real-life example:** Think of the rules of a well-run kitchen. Each cook has one job, new dishes are added without rebuilding the kitchen, and any trained cook can replace another. SOLID gives the same kind of order to code.

**Key points:**
- SOLID is about **object-oriented design** (classes, interfaces, inheritance).
- The goal is code that is **easy to maintain, extend and test**.
- Each letter is one principle (see Q81).

**Say this in the interview:**
> "SOLID is a set of five object-oriented design principles popularized by Robert C. Martin. They help me write classes that are easy to maintain, easy to extend and easy to unit test."

### Q81. What is the full form of SOLID?

**In simple words:** Each letter of SOLID stands for one principle.

| Letter | Principle | One-liner (simple words) |
|---|---|---|
| S | Single Responsibility Principle (SRP) | A class should have only **one reason to change**. |
| O | Open/Closed Principle (OCP) | **Open for extension, closed for modification** - add new code, do not edit old code. |
| L | Liskov Substitution Principle (LSP) | A child class must work **anywhere the parent is expected**, without breaking behavior. |
| I | Interface Segregation Principle (ISP) | Do not force a class to depend on **methods it does not use**. |
| D | Dependency Inversion Principle (DIP) | High-level and low-level code should **both depend on abstractions** (interfaces). |

**Real-life example:** A school timetable: one teacher per subject (S), new subjects added without changing old ones (O), any substitute teacher can take the class (L), a music teacher is not forced to teach maths (I), and the school depends on "a qualified teacher", not on one named person (D).

**Say this in the interview:**
> "SOLID stands for Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation and Dependency Inversion. Together they guide me to write small, focused, loosely coupled classes."

### Q82. What is the goal of SOLID?

**In simple words:** The goal is code that is **loosely coupled** and **highly cohesive**, so you can change it without breaking other features.
- **Loosely coupled** = classes do not depend tightly on each other.
- **Highly cohesive** = everything inside one class belongs to the same job.

**Real-life example:** In a good office, if the printer breaks, only the printer is replaced. Work does not stop in every department. Changes stay local.

**Key points:**
- Changes stay local (less ripple effect, fewer **regressions** - old features breaking).
- Code is easier to unit test (dependencies can be **mocked**, i.e. replaced with fake objects).
- Easier to extend with new features, easier to read and reuse.
- Overall: **reduce the cost of change** over the life of the project.

**Say this in the interview:**
> "The goal of SOLID is loosely coupled, highly cohesive code. Changes stay local, so there are fewer regressions, unit testing is easier because I can mock dependencies, and overall the cost of change goes down over the project's life."

### Q83. Explain SRP with an example?

**In simple words:** A class should do **one job only**. It should have **one reason to change** - meaning only one actor or stakeholder would ever ask for a change in it.

**Real-life example:** In a restaurant, the waiter takes orders, the chef cooks, and the cashier takes money. If the chef also handled billing, a change in tax rules would disturb the kitchen.

**Key points:**
- Bad sign: one class does validation, saving to the database and sending emails.
- Fix: split it into small classes, each with one job, and let one class coordinate them.

**Code example:**
```csharp
// Bad: three reasons to change (validation rules, database, email)
public class CustomerService
{
    public void Add(Customer c)
    {
        if (string.IsNullOrEmpty(c.Email)) throw new ArgumentException(); // validation
        // ADO.NET code to insert...                                       // persistence
        // SMTP code to send welcome mail...                               // emailing
    }
}

// Good: each class has one job
public class CustomerValidator  { public void Validate(Customer c) { /* only validation */ } }
public class CustomerRepository { public void Insert(Customer c)   { /* only database */ } }
public class EmailNotifier      { public void SendWelcome(Customer c) { /* only email */ } }

// The service only coordinates the three helpers (C# 12 primary constructor)
public class CustomerService(CustomerValidator v, CustomerRepository r, EmailNotifier n)
{
    public void Add(Customer c) { v.Validate(c); r.Insert(c); n.SendWelcome(c); }
}
```

**Say this in the interview:**
> "SRP means a class should have only one reason to change. For example, if a CustomerService validates, saves and sends email, I split it into a validator, a repository and an email notifier. Then a change in email logic touches only the notifier."

**Common mistake:** SRP does not mean "one method per class". It means one responsibility, one reason to change.

### Q84. What is the benefit of SRP?

**In simple words:** Small classes with one job are easier to change, test and reuse.

**Real-life example:** If the cashier's card machine changes, only the cashier needs training. The chef and waiter are not affected.

**Key points:**
- A change in one concern (e.g. switching from SMTP to SendGrid) touches **only one small class**.
- Smaller classes are easier to understand, test and reuse.
- Fewer **merge conflicts** (two developers editing the same file) and less risk of side effects.
- Better **cohesion**; each class name tells you what it does.

**Say this in the interview:**
> "With SRP, a change like moving from SMTP to SendGrid touches only one small class. Classes become easier to read, test and reuse, and we get fewer merge conflicts and side effects."

### Q85. Explain OCP with an example?

**In simple words:** You should add new behavior by **adding new code (extension)**, not by **editing old, tested code (modification)**.

**Real-life example:** A power strip. To use a new device, you plug it into a free socket. You do not open the wall and rewire the house.

**Key points:**
- Usually achieved with **abstraction** (an interface or base class) plus **polymorphism** (different classes giving their own behavior).
- Common ways: strategy pattern, inheritance, plugins.
- Warning sign: a big `switch` or `if-else` you must edit for every new type.

**Code example:**
```csharp
// Bad: every new customer type means editing this switch
public decimal Discount(string type, decimal amount) => type switch
{
    "Gold"   => amount * 0.10m,
    "Silver" => amount * 0.05m,
    _ => 0
};

// Good: new types are new classes; existing code is untouched
public interface IDiscountPolicy { decimal Apply(decimal amount); }         // the abstraction
public class GoldDiscount     : IDiscountPolicy { public decimal Apply(decimal a) => a * 0.10m; }
public class SilverDiscount   : IDiscountPolicy { public decimal Apply(decimal a) => a * 0.05m; }
public class PlatinumDiscount : IDiscountPolicy { public decimal Apply(decimal a) => a * 0.15m; } // added later, nothing else edited

// Billing works with any policy; it never changes when a new policy is added
public class Billing(IDiscountPolicy policy)
{
    public decimal Total(decimal amount) => amount - policy.Apply(amount);
}
```

**Say this in the interview:**
> "OCP means a class is open for extension but closed for modification. Instead of a switch on customer type, I create an IDiscountPolicy interface and one class per discount. Adding Platinum is a new class, and the tested Billing code stays untouched."

### Q86. What is the benefit of OCP?

**In simple words:** You add features without touching working code, so old features do not break.

**Real-life example:** Adding a new dish to a menu card by printing a new page, not by rewriting the whole menu.

**Key points:**
- Existing, tested code is not touched, so there is **no need to retest it** and less regression risk.
- New features are added as new classes, which supports **plugins** and **parallel team work**.
- Code becomes more modular and follows the **"add, don't edit"** rule.

**Say this in the interview:**
> "OCP lowers regression risk because tested code is not edited. New features come as new classes, which suits plugins and lets teams work in parallel."

### Q87. Can you explain Liskov Principle and its violation?

**In simple words:** LSP says **a child class must be usable anywhere the parent class is used**, and the program must still work correctly. The child must keep the parent's promise (its **contract**).

**Real-life example:** If a company says "any driver can drive the delivery van", then every driver it hires must actually be able to drive it. A "driver" who cannot drive breaks the promise.

**Key points:**
- The child must not have **stronger preconditions** (asking for more before it works), **weaker postconditions** (giving less than promised), or **surprise exceptions**.
- **Classic violation 1 - Rectangle/Square:** setting `Width` on a `Square` also changes `Height`, which breaks code that expects a rectangle.
- **Classic violation 2 (Questpond style):** an `Enquiry` class inherits from `Customer` but cannot be saved, so it throws.

**Code example:**
```csharp
public class Customer
{
    public virtual decimal Discount(decimal amt) => amt * 0.1m;
    public virtual void Add() { /* save to DB */ }
}

// Enquiry is NOT really a customer that can be saved
public class Enquiry : Customer
{
    public override decimal Discount(decimal amt) => amt * 0.05m;
    public override void Add() => throw new NotSupportedException("Enquiry cannot be saved"); // breaks the parent's promise
}

List<Customer> list = [new Customer(), new Enquiry()];
foreach (var c in list) c.Add();   // blows up on Enquiry -> LSP violated
```

**Signs of a violation:** `NotImplementedException` / `NotSupportedException` in overrides, `if (obj is SomeChild)` checks in client code, empty overrides.

**Say this in the interview:**
> "Liskov says a derived class must be substitutable for its base class without breaking correctness. A classic violation is an Enquiry class inheriting Customer and throwing in Add, so a loop over customers crashes. Throwing NotImplementedException in overrides or type checks in client code are warning signs."

### Q88. How can we fix LISKOV Problem?

**In simple words:** Fix the design of the parent. Split it so each child only inherits what it **really supports**. Or use **composition** (has-a) instead of **inheritance** (is-a).

**Real-life example:** Instead of one job title "Staff" that must both cook and drive, create two roles: "Cook" and "Driver". Each person takes only the roles they can do.

**Key points:**
- Split the base type into smaller interfaces (this is ISP applied to the hierarchy).
- The compiler then stops you from putting the wrong object in the wrong list.
- For Rectangle/Square: do **not** inherit Square from Rectangle. Make both implement `IShape { double Area(); }`, or make them **immutable** (values cannot change after creation).

**Code example:**
```csharp
public interface IDiscount { decimal Discount(decimal amt); } // anything that gives a discount
public interface IDatabase { void Add(); }                    // anything that can be saved

public class Enquiry : IDiscount                              // Enquiry only promises a discount
{
    public decimal Discount(decimal amt) => amt * 0.05m;
}
public class Customer : IDiscount, IDatabase                  // Customer promises both
{
    public decimal Discount(decimal amt) => amt * 0.1m;
    public void Add() { /* save */ }
}

List<IDatabase> savable = [new Customer()];   // Enquiry cannot be put here by mistake - compile error
```

**Say this in the interview:**
> "I fix an LSP problem by fixing the abstraction. I split the base into small interfaces like IDiscount and IDatabase, so Enquiry implements only IDiscount. Now the compiler stops anyone from saving an Enquiry. For Rectangle and Square, I make both implement IShape instead of inheriting."

### Q89. Explain Interface Segregation Principle?

**In simple words:** ISP says **do not force a class to use methods it does not need**. Prefer several **small, role-specific interfaces** over one big "**fat**" interface.

**Real-life example:** A TV remote with 80 buttons for a user who only needs power and volume. Better: a simple remote for basic users and a full remote for power users.

**Key points:**
- Fat interface = one interface with too many unrelated methods.
- Small interfaces let each class pick only what it can do.
- Another classic: old clients use `IDatabase { Add(); }` and new clients need `Read()`. Create `IDatabaseV1 : IDatabase { Read(); }` instead of changing the existing interface and breaking every implementer.

**Code example:**
```csharp
// Fat interface: a basic printer must implement Fax and Scan too
public interface IMachine { void Print(); void Scan(); void Fax(); }

// Segregated: one small interface per role
public interface IPrinter { void Print(); }
public interface IScanner { void Scan(); }
public interface IFax     { void Fax(); }

public class BasicPrinter : IPrinter { public void Print() { } }   // only what it can do
public class AllInOne : IPrinter, IScanner, IFax                     // picks all three roles
{
    public void Print() { } public void Scan() { } public void Fax() { }
}
```

**Say this in the interview:**
> "ISP says clients should not depend on methods they don't use. Instead of one fat IMachine, I create IPrinter, IScanner and IFax. A basic printer implements only IPrinter. And when new clients need a new method, I add a new interface like IDatabaseV1 instead of breaking existing implementers."

### Q90. Is there a connection between LISKOV and ISP?

**In simple words:** Yes. A fat interface forces classes to implement things they cannot do. They then throw `NotImplementedException`, which **breaks LSP**. Splitting the interface (ISP) usually **fixes** the LSP problem.

**Real-life example:** If a job description demands both cooking and driving, a cook who cannot drive will "fail" the job. Splitting the job description (ISP) means no one is forced to fake a skill (LSP).

**Key points:**
- **ISP** looks at the contract from the **client's side** (what callers need).
- **LSP** checks whether **implementations honor** that contract.

**Say this in the interview:**
> "Yes, they are connected. A fat interface forces implementers to throw NotImplementedException, which violates LSP. Applying ISP, splitting it into smaller interfaces, is usually how I fix the LSP issue. ISP views the contract from the client side, LSP checks that implementations honor it."

### Q91. Define dependency inversion?

**In simple words:** Business code should depend on an **interface**, not on a concrete technical class. The technical class then **implements** that interface.

**Real-life example:** A wall socket. Your laptop depends on the standard socket shape (the abstraction), not on which power plant makes the electricity (the detail).

**Key points:** DIP has two rules:
1. **High-level modules should not depend on low-level modules. Both should depend on abstractions.**
2. **Abstractions should not depend on details. Details should depend on abstractions.**

- In practice: business classes depend on interfaces (`ILogger`, `IOrderRepository`). Concrete classes (`FileLogger`, `SqlOrderRepository`) implement them.
- The "**inversion**": the low-level detail now depends on (implements) an abstraction owned by the high-level layer.

**Say this in the interview:**
> "DIP says high-level and low-level modules should both depend on abstractions, and details should depend on abstractions, not the other way round. So my OrderService depends on IOrderRepository, and SqlOrderRepository implements it. The dependency direction is inverted."

### Q92. What is higher level module and lower level module?

**In simple words:** A **high-level module** holds business rules - **"what"** the app does. A **low-level module** does technical work - **"how"** it is done.

**Real-life example:** In a hotel, the manager decides the policy (high-level). The plumber and electrician do the technical work (low-level). Changing the plumber should not change hotel policy.

**Key points:**
- **High-level module:** business rules and policy. Example: `OrderService`, a `Customer` business class.
- **Low-level module:** technical work. Example: `SqlRepository`, `FileLogger`, `SmtpEmailSender`, HTTP clients.
- High-level modules give the app its value, so they **should not change** when a technical detail (database, logger, mail provider) changes.

**Say this in the interview:**
> "High-level modules contain business rules, like OrderService. Low-level modules do technical work, like SqlRepository or FileLogger. Business logic is what gives the app value, so it should not change when we swap a database or logger."

### Q93. How does dependency inversion benefit, show with an example?

**In simple words:** DIP lets you **swap technical parts** without touching business code, and makes business code **easy to unit test**.

**Real-life example:** A phone charger with a standard USB-C port. You can use any brand of cable. The phone does not care.

**Code example:**
```csharp
// Without DIP: Customer is welded to FileLogger
public class Customer
{
    private readonly FileLogger _log = new FileLogger();   // hard-coded concrete class
    public void Add() { try { /* save */ } catch (Exception ex) { _log.Handle(ex); } }
}

// With DIP: Customer depends on an abstraction
public interface IErrorLogger { void Handle(Exception ex); }
public class FileLogger        : IErrorLogger { public void Handle(Exception ex) { /* write to file */ } }
public class EventViewerLogger : IErrorLogger { public void Handle(Exception ex) { /* write to event log */ } }

// Customer only knows the interface; the actual logger is passed in
public class Customer(IErrorLogger log)
{
    public void Add() { try { /* save */ } catch (Exception ex) { log.Handle(ex); } }
}
```

**Key points:**
- Switching to `EventViewerLogger` needs **no change** in `Customer`.
- In a unit test you can pass a **fake logger**.

**Say this in the interview:**
> "With DIP, Customer depends on IErrorLogger instead of FileLogger. I can switch to EventViewerLogger, or pass a fake logger in a unit test, without changing a single line of Customer."

### Q94. Will only Dependency inversion solve decoupling problem?

**In simple words:** No. Even if you use an interface, the class is still tied to the concrete class if it calls `new FileLogger()` itself.

**Real-life example:** You say "I accept any driver", but you still personally hire only your cousin. You are still stuck with one person.

**Code example:**
```csharp
// Depends on the interface AND still on FileLogger because of "new"
private IErrorLogger _log = new FileLogger();
```

**Key points:**
- You must also move **object creation** out of the class using **IOC** - for example a factory, a **DI container** (a tool that creates and supplies objects), or a service locator.
- **DIP + IOC/DI together** give real decoupling.

**Say this in the interview:**
> "No. If the class still writes new FileLogger, it is still coupled to the concrete type even though the field is an interface. I also need IOC, like a factory or a DI container, to move creation outside. DIP plus DI together give real decoupling."

### Q95. Why do developers move object creation outside high level module?

**In simple words:** Because `new` is the **strongest form of coupling**. Whoever writes `new` must know the concrete class, its constructor arguments and how long it lives.

**Real-life example:** A restaurant chef does not grow vegetables. A supplier delivers them. The chef just cooks, and the supplier can change without the chef changing.

**Key points:** Moving creation out:
- Makes the high-level module depend **only on the abstraction**.
- Allows **swapping implementations by configuration**, not by code change.
- Allows injecting **mocks/fakes** in unit tests.
- Centralizes **lifetime management** (singleton/scoped/transient) and **disposal** (cleanup).
- Follows SRP: **creating** objects is a separate job from **using** them.

**Say this in the interview:**
> "The new keyword is the strongest coupling because the caller must know the concrete class, its constructor and its lifetime. Moving creation outside lets me swap implementations by configuration, inject mocks in tests and manage lifetimes centrally. It also follows SRP, because creating and using are different jobs."

### Q96. Explain IOC (Inversion of Control)?

**In simple words:** IOC is a **principle**. A class gives away control of something it normally does itself - like creating its dependencies or controlling program flow - to an **outside entity** such as a framework or container.

**Real-life example:** The **Hollywood principle**: "Don't call us, we'll call you." An actor does not chase the studio; the studio calls the actor when needed.

**Key points:**
- Examples of IOC:
  - **DI** - dependency creation is inverted.
  - **Factories** and **service locator**.
  - **Events/callbacks** and the **template method** pattern.
  - **ASP.NET Core** calling your controllers and middleware - program flow is inverted.
- IOC is the **general idea**; DI is **one specific way** of implementing it.

**Say this in the interview:**
> "IOC is a principle where a class hands control of something, like creating dependencies or controlling flow, to an external entity. It's the Hollywood principle: don't call us, we'll call you. DI is one way to implement IOC; factories, events and frameworks like ASP.NET Core calling my controllers are others."

### Q97. Explain Dependency Injection with an example?

**In simple words:** DI means an object's dependencies are **given to it from outside** (injected). The object does not create them itself.

**Real-life example:** A hospital gives a surgeon the instruments on a tray. The surgeon does not make the scalpel. The hospital can change the brand without retraining the surgeon.

**Key points:** Types of injection:
- **Constructor injection** - preferred; dependencies are mandatory and visible.
- **Property/setter injection** - for optional dependencies.
- **Method injection** - dependency needed for one call only, e.g. `[FromServices]` on an action parameter.

**Lifetimes** (how long the container keeps an object):
- **Transient** - a new object each time it is asked for.
- **Scoped** - one object per request/scope.
- **Singleton** - one object for the whole app.

**Code example:**
```csharp
public interface IEmailSender { Task SendAsync(string to, string body); }
public class SmtpEmailSender : IEmailSender
{
    public Task SendAsync(string to, string body) => Task.CompletedTask; // real SMTP code would go here
}

public class OrderService(IEmailSender email)          // constructor injection: email is passed in
{
    public Task PlaceAsync(Order o) => email.SendAsync(o.CustomerEmail, "Order placed");
}

// Program.cs - built-in container in ASP.NET Core / .NET 8
builder.Services.AddScoped<IEmailSender, SmtpEmailSender>(); // "when someone asks for IEmailSender, give SmtpEmailSender"
builder.Services.AddScoped<OrderService>();                  // the container builds OrderService and injects IEmailSender

// .NET 8 keyed services: register several implementations by a key
builder.Services.AddKeyedScoped<IEmailSender, SmtpEmailSender>("smtp");
public class Notifier([FromKeyedServices("smtp")] IEmailSender sender) { } // ask for the "smtp" one
```

**Say this in the interview:**
> "Dependency Injection means a class receives its dependencies from outside instead of creating them. I prefer constructor injection. In .NET 8 I register services in Program.cs with AddTransient, AddScoped or AddSingleton, and the container injects them. .NET 8 also has keyed services when I need several implementations of one interface."

**Common mistake:** Do not inject a **scoped** service into a **singleton**. This is called a **captive dependency** - the scoped object gets stuck living forever.

### Q98. Is SOLID, IOC and DI design pattern or Principle?

**In simple words:** SOLID, IOC and DIP are **principles** (goals). DI is a **pattern** (a proven way to reach the goal). A DI container is a **tool**.

**Real-life example:** "Eat healthy" is a principle. "A salad recipe" is a pattern. A "blender" is a tool.

| Item | What it is |
|---|---|
| SOLID | Principles (guidelines, not code templates) |
| IOC | Principle |
| DIP (the "D" in SOLID) | Principle |
| DI | A design pattern / technique that implements IOC and supports DIP |
| DI container (MS.DI, Autofac) | A framework/tool |

**Key point:** Principle = **"what you should aim for"**. Pattern = **"a proven, reusable way to achieve it"**.

**Say this in the interview:**
> "SOLID, IOC and DIP are principles - they tell me what to aim for. DI is a design pattern that implements IOC and supports DIP. Containers like the Microsoft DI container or Autofac are tools that do the DI work for me."

### Q99. Is only SOLID Enough for good code/architecture?

**In simple words:** No. SOLID is a good **base for classes**, but good software needs much more.

**Real-life example:** Good bricks (SOLID) are needed for a house, but you also need a floor plan, plumbing, wiring and safety checks.

**Key points:** Good architecture also needs:
- **Other principles:** DRY (Don't Repeat Yourself), KISS (Keep It Simple), YAGNI (You Aren't Gonna Need It), Law of Demeter (talk only to close friends), composition over inheritance, separation of concerns.
- **Design patterns** (GoF) and **architectural styles** (layered, Clean/Onion, CQRS, microservices).
- **Non-functional concerns:** performance, security, scalability, observability, error handling.
- Good naming, tests, code reviews, and domain understanding (**DDD** - Domain-Driven Design).

**Say this in the interview:**
> "No. SOLID is a good class-level foundation, but architecture also needs principles like DRY, KISS and YAGNI, design patterns, an architectural style like Clean Architecture, and non-functional concerns like security and performance. Applied blindly, SOLID can also cause over-engineering, so I use judgment."

**Common mistake:** Applying SOLID blindly creates **over-engineering** - too many tiny interfaces. Use judgment.

---

[<- Back to Module 2 - .NET / C#](README.md)
