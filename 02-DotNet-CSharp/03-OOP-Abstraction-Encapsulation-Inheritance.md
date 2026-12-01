# Part 3 - OOP, Abstraction, Encapsulation, Inheritance, Overriding & overloading

[<- Module 2 - .NET / C#](README.md)

### Q37. Why do we need OOP?

**In simple words:** **OOP** (Object-Oriented Programming) builds software out of **objects**. Each object keeps its own data and the actions on that data together, just like things in the real world. This makes big systems easier to understand, reuse, extend and maintain.

**Real-life example:** A company is split into departments - HR, Sales, Accounts. Each department has its own files (data) and its own work (behaviour). You do not need to know how Accounts works inside; you just send them a request.

**How it works / key points:**
- **Manage complexity**: break the system into small, self-contained classes (Customer, Order, Invoice).
- **Reusability**: inheritance and composition avoid writing the same code twice.
- **Maintainability**: encapsulation limits how far one change spreads.
- **Extensibility**: polymorphism lets you add new behaviour without changing old code (the **Open/Closed principle**: open for extension, closed for modification).
- **Data protection**: hide internal state behind controlled access.
- Better **team collaboration** and **testability** (you can replace real classes with fake "mock" interfaces in tests).

**Say this in the interview:**
> "OOP models software as objects that combine data and behaviour, like real-world entities. It helps manage complexity in large systems, improves reuse through inheritance and composition, protects data through encapsulation, and lets us extend behaviour through polymorphism without touching existing code."

### Q38. What are the important pillars of OOPs?

**In simple words:** There are **four pillars**: **Abstraction, Encapsulation, Inheritance and Polymorphism.**

**Real-life example:** Think of a car:
- Abstraction: you only see the steering wheel and pedals.
- Encapsulation: the engine is sealed under the hood.
- Inheritance: an electric car is still a car.
- Polymorphism: "press the accelerator" works differently in a petrol car and an electric car.

**How it works / key points:**

| Pillar | Meaning | C# way to do it |
|---|---|---|
| Abstraction | Show only what is needed, hide the complex parts | Abstract classes, interfaces, public API |
| Encapsulation | Keep data and behaviour together; hide internal state | Access modifiers, properties |
| Inheritance | Reuse/extend a parent class ("is-a") | `class Dog : Animal` |
| Polymorphism | One interface, many forms | Overloading, overriding (`virtual`/`override`), interfaces |

**Say this in the interview:**
> "The four pillars are abstraction, encapsulation, inheritance and polymorphism. Abstraction shows only what matters, encapsulation hides internal data, inheritance reuses a parent class, and polymorphism lets one call behave differently depending on the object."

**Common mistake / tip:** A short memory trick: **A PIE** - Abstraction, Polymorphism, Inheritance, Encapsulation.

### Q39. What is a class and object?

**In simple words:** A **class** is a **blueprint**. It describes the data (fields, properties) and the actions (methods). An **object** is a real thing built from that blueprint at runtime with `new`. It takes up memory on the heap.

**Real-life example:** A class is the house blueprint. Objects are the actual houses built from it - same design, but each house has its own owner and paint colour.

**How it works / key points:**
- One class, many objects - each object has its own data.
- Related C# types:
  - **`struct`**: a value type.
  - **`record`** (C# 9): equality based on values, not on the reference.
  - **`static class`**: cannot create objects from it.

**Code example:**
```csharp
public class Car                              // class = blueprint
{
    public string Model { get; set; } = "";   // data
    public void Drive() => Console.WriteLine($"{Model} is driving");   // behaviour
}

var car1 = new Car { Model = "Tesla" };       // object 1 = one real car
var car2 = new Car { Model = "BMW" };         // object 2 = another real car
car1.Drive();                                 // "Tesla is driving"
```

**Say this in the interview:**
> "A class is a blueprint that defines data and behaviour. An object is a concrete instance of that class created with new at runtime, living on the heap. One class can produce many objects, each with its own data."

### Q40. Abstraction vs Encapsulation?

**In simple words:** **Abstraction** shows only the important features - **what** an object does. It is a **design** idea. **Encapsulation** hides the inside data and details - **how** it does it - using access modifiers. It is an **implementation** idea. Encapsulation helps you achieve abstraction.

**Real-life example:** In a car, the steering wheel and pedals are the **abstraction** (simple controls). The engine sealed under the hood is **encapsulation** (hidden and protected).

**How it works / key points:**

| | Abstraction | Encapsulation |
|---|---|---|
| Focus | What the object does | How it does it / protecting data |
| Phase | Design level | Implementation (coding) level |
| Goal | Reduce complexity | Protect data, hide details |
| Achieved by | Abstract classes, interfaces | Access modifiers (`private`, `protected`), properties |
| Example | `IPaymentGateway.Pay()` | `private decimal _balance;` with a checked `Deposit()` |

**Code example:**
```csharp
public class BankAccount
{
    private decimal _balance;                       // encapsulation: hidden, outsiders cannot touch it
    public decimal Balance => _balance;             // read-only view for outsiders

    public void Deposit(decimal amount)             // abstraction: one simple public action
    {
        if (amount <= 0) throw new ArgumentException("Invalid amount");   // protect the data
        _balance += amount;
        AuditLog(amount);                           // complex detail hidden from the caller
    }

    private void AuditLog(decimal amt) { /* ... */ }   // internal detail
}
```

**Say this in the interview:**
> "Abstraction is about showing only what an object does - a design-level idea using interfaces and abstract classes. Encapsulation is about hiding how it does it and protecting data with private fields and properties - an implementation-level idea. Encapsulation is one of the tools we use to achieve abstraction."

### Q41. Explain Inheritance?

**In simple words:** **Inheritance** lets a **child** (derived) class get the members of a **parent** (base) class. It models an **"is-a"** relationship (a Manager **is an** Employee). It gives you code reuse and polymorphism.

**Real-life example:** A child inherits the family surname and house from the parents, and can also add new things of their own.

**How it works / key points:**
- Types of inheritance:
  - **Single**: B from A.
  - **Multilevel**: A -> B -> C.
  - **Hierarchical**: B and C both from A.
- **Multiple class inheritance is NOT supported** in C# (one class cannot have two parent classes). Use **interfaces** instead.
- **`base`** calls the parent's constructor or members. **`sealed`** stops further inheritance.
- **Constructors are not inherited**; the base constructor runs first.
- Prefer **composition over inheritance** when the relationship is **"has-a"** (a Car has an Engine).

**Code example:**
```csharp
public class Employee
{
    public string Name { get; set; } = "";
    public virtual decimal CalculateSalary() => 30000;   // virtual = children may change it
}

public class Manager : Employee                // Manager IS-A Employee
{
    // reuse the parent's salary and add a bonus
    public override decimal CalculateSalary() => base.CalculateSalary() + 20000;
}
```

**Say this in the interview:**
> "Inheritance lets a derived class reuse and extend a base class, modelling an is-a relationship. C# supports single, multilevel and hierarchical inheritance, but not multiple class inheritance - we use interfaces for that. When the relationship is has-a, I prefer composition."

### Q42. Explain virtual keyword?

**In simple words:** **`virtual`** marks a base-class method, property, indexer or event as **"allowed to be changed"**. A child class can then give its own version using **`override`**. Which version runs is decided **at runtime**, based on the real object.

**Real-life example:** A company policy says, "Default lunch break is 30 minutes, but each branch **may** set its own." `virtual` is the word "may".

**How it works / key points:**
- In C#, methods are **non-virtual by default** (unlike Java).
- Cannot be combined with `static`, `private`, or `abstract` (abstract members are already virtual automatically).
- Without `virtual`, a child method with the same name **hides** the base one (with the `new` keyword) instead of overriding it.

**Code example:**
```csharp
public class Shape
{
    public virtual double Area() => 0;               // children may override this
}

public class Circle : Shape
{
    public double R { get; init; }
    public override double Area() => Math.PI * R * R; // Circle's own version
}

Shape s = new Circle { R = 2 };   // variable type is Shape, real object is Circle
Console.WriteLine(s.Area());      // 12.56 - Circle's version is chosen at runtime
```

**Say this in the interview:**
> "virtual marks a base member as overridable. A derived class can then override it, and the call is resolved at runtime based on the actual object type. C# methods are non-virtual by default, and without virtual a same-named method in the child only hides the base one."

### Q43. What is overriding?

**In simple words:** **Overriding** means a child class gives a **new version** of a parent's `virtual` or `abstract` member, with the **same signature**, using **`override`**. It is **runtime (dynamic) polymorphism**.

**Real-life example:** The head office has a general way to process payments. The card team overrides it with its own card process. When a card payment comes, the card team's method is used.

**How it works / key points:**
- Rules:
  - Same name, parameters and return type (**covariant return types** - returning a more specific type - allowed since C# 9).
  - Cannot change accessibility (public stays public).
  - The base member must be `virtual`, `abstract` or `override`.
- **`sealed override`** stops further overriding down the chain.
- **Override vs `new` (method hiding)**: with `new`, the method that runs depends on the **variable (reference) type**, not the real object type.

**Code example:**
```csharp
public class Payment
{
    public virtual void Process() => Console.WriteLine("Generic payment");
}

public class CardPayment : Payment
{
    public override void Process() => Console.WriteLine("Card payment");   // new version
}

Payment p = new CardPayment();
p.Process();    // "Card payment" - the real object decides
```

```csharp
// Hiding with 'new' - NOT overriding
class A { public void Show() => Console.WriteLine("A"); }
class B : A { public new void Show() => Console.WriteLine("B"); }   // hides A.Show

A obj = new B();
obj.Show();     // "A" - the variable type (A) decides, because this is hiding
```

**Say this in the interview:**
> "Overriding is when a derived class redefines a virtual or abstract base member with the same signature using override. It is runtime polymorphism - the actual object decides which version runs. It is different from hiding with 'new', where the reference type decides."

### Q44. Explain overloading?

**In simple words:** **Overloading** means several methods in the same class have the **same name** but **different parameters** (different number, type or order). The compiler picks the right one **at compile time**.

**Real-life example:** A coffee machine has one "Make coffee" button, but it behaves differently if you add milk, sugar, or both - same name, different inputs.

**How it works / key points:**
- The **return type alone cannot** tell overloads apart.
- `ref` / `out` / `in` can tell overloads apart, but **not** `ref` vs `out` alone.
- **Constructors** can be overloaded too.
- **Optional parameters** and **`params`** (a variable number of arguments) reduce the need for some overloads.

**Code example:**
```csharp
public class Calculator
{
    public int    Add(int a, int b)            => a + b;       // two ints
    public int    Add(int a, int b, int c)     => a + b + c;   // three ints
    public double Add(double a, double b)      => a + b;       // two doubles
}
// calc.Add(1, 2)     -> first version
// calc.Add(1, 2, 3)  -> second version
// calc.Add(1.5, 2.5) -> third version
```

**Say this in the interview:**
> "Overloading is having multiple methods with the same name but different parameter lists in the same class. The compiler picks the right one at compile time. The return type alone cannot distinguish overloads, and constructors can be overloaded too."

### Q45. Overloading vs Overriding?

**In simple words:** **Overloading** = same method name, **different parameters**, decided at **compile time**. **Overriding** = same signature **redefined in a child class** using `virtual`/`override`, decided at **runtime**.

**Real-life example:** Overloading is one shop counter that accepts cash, card or UPI (different inputs). Overriding is a branch office replacing the head office's procedure with its own.

**How it works / key points:**

| | Overloading | Overriding |
|---|---|---|
| Polymorphism type | Compile-time (static / early binding) | Runtime (dynamic / late binding) |
| Signature | Same name, **different** parameters | Same name **and** same parameters |
| Where | Same class (or across base/child) | Base and child class (needs inheritance) |
| Keywords | None needed | `virtual` / `abstract` + `override` |
| Return type | Can differ (but not used to tell them apart) | Must match (covariant allowed C# 9+) |
| Purpose | Same action on different inputs | Change/specialize inherited behaviour |
| Static methods | Can be overloaded | Cannot be overridden |

**Say this in the interview:**
> "Overloading is the same method name with different parameters, resolved at compile time, and it needs no inheritance. Overriding redefines a virtual base method with the same signature in a derived class, resolved at runtime. Static methods can be overloaded but not overridden."

---

[<- Back to Module 2 - .NET / C#](README.md)
