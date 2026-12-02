# Part 3 - OOP, Abstraction, Encapsulation, Inheritance, Overriding & overloading

[<- Module 2 - .NET / C#](README.md)

### Q37. Why do we need OOP?

OOP (Object-Oriented Programming) is a way of building software by thinking in terms of **real-world objects**. Every object keeps its **data** (properties) and the **behavior** that works on that data (methods) together in one unit - the class.

Why does this matter? Take an invoicing system written in a procedural way: hundreds of functions, all reading and changing shared data. As the system grows, nobody knows which function changes what, and every change breaks something else. OOP solves this by dividing the system into self-contained objects - `Customer`, `Order`, `Invoice` - each responsible for its own data.

**What OOP gives us:**
- **Manageable complexity** - a large system is broken into small, understandable classes.
- **Reusability** - common code is reused through inheritance and composition.
- **Maintainability** - encapsulation keeps the effect of a change inside one class.
- **Extensibility** - polymorphism lets us add new behavior without changing existing code (Open/Closed Principle).
- **Data protection** - internal state is hidden and changed only through controlled methods.
- **Testability** - classes can be replaced with mocks through interfaces.

**In one line for the interview:** "OOP models software as objects that combine data and behavior, which makes large systems easier to manage, reuse, extend and protect."

### Q38. What are the important pillars of OOPs?

There are **four pillars** of OOP: **Abstraction, Encapsulation, Inheritance and Polymorphism.**

| Pillar | Meaning | How we do it in C# |
|---|---|---|
| **Abstraction** | Show only what is necessary; hide complexity | Interfaces, abstract classes, a clean public API |
| **Encapsulation** | Wrap data and behavior together and hide the internal state | Access modifiers (`private`, `protected`), properties |
| **Inheritance** | Reuse and extend an existing class ("is-a") | `class Manager : Employee` |
| **Polymorphism** | One name, many forms - the same call behaves differently | Overloading (compile time), overriding (runtime), interfaces |

**Real project example:** "In our payment module, `IPaymentGateway` is the **abstraction**; each gateway class keeps its API keys **encapsulated** in private fields; `CardPayment` and `UpiPayment` **inherit** common validation from `PaymentBase`; and the checkout calls `gateway.Pay()` **polymorphically** without knowing which gateway it is."

**Cross-questions:**
- *Which pillar is most important?* - They work together; abstraction and polymorphism give the most design flexibility, while encapsulation protects correctness.
- *Is encapsulation the same as data hiding?* - Data hiding is one part of encapsulation; encapsulation is bundling data with the methods that operate on it.
- *Can we have polymorphism without inheritance?* - Yes, through interfaces and overloading (Q47).

**In one line for the interview:** "The four pillars are abstraction, encapsulation, inheritance and polymorphism."

### Q39. What is a class and object?

A **class is a blueprint or template**. It defines what data an object will hold and what actions it can perform. An **object is an instance of the class** - the real thing created from the blueprint at runtime using `new`, which occupies memory on the heap.

```csharp
public class Car                                   // class = blueprint
{
    public string Model { get; set; } = "";        // data
    public void Drive() => Console.WriteLine($"{Model} is driving");   // behavior
}

var car1 = new Car { Model = "Tesla" };            // object 1
var car2 = new Car { Model = "BMW" };              // object 2
car1.Drive();                                      // Tesla is driving
```

One class can create many objects, and each object has its **own copy of the data**.

**Note:**
- `struct` - a value type; its instances are copied on assignment.
- `record` (C# 9) - a type with value-based equality (two records with the same data are equal).
- `static class` - cannot be instantiated at all.

**In one line for the interview:** "A class is a blueprint; an object is an instance of that blueprint created at runtime with its own data."

### Q40. Abstraction vs Encapsulation?

This is one of the most confusing questions because both talk about "hiding". The simple way to remember:

- **Abstraction** is about **what** to show - show only the necessary features. It is a **design-level** concept.
- **Encapsulation** is about **how** to hide - protect the internal data and implementation. It is an **implementation-level** concept.

Let us see both in one class:

```csharp
public class BankAccount
{
    private decimal _balance;                      // ENCAPSULATION: data is hidden
    public decimal Balance => _balance;            // read-only access from outside

    public void Deposit(decimal amount)            // ABSTRACTION: caller sees one simple method
    {
        if (amount <= 0)
            throw new ArgumentException("Invalid amount");   // data is protected by rules
        _balance += amount;
        WriteAuditLog(amount);                     // complexity is hidden from the caller
    }

    private void WriteAuditLog(decimal amount) { /* ... */ }
}
```

The caller sees only `Deposit()` and `Balance` - that is abstraction. The caller cannot set `_balance` directly or call `WriteAuditLog` - that is encapsulation.

| Aspect | Abstraction | Encapsulation |
|---|---|---|
| Focus | What the object does | How it does it; protecting the data |
| Level | Design | Implementation |
| Goal | Reduce complexity | Protect data and hide details |
| Achieved by | Interfaces, abstract classes | Access modifiers, properties |
| Example | `IPaymentGateway.Pay()` | `private decimal _balance` with a validated `Deposit()` |

**Real project example:** "Our services depend on `IEmailSender` (abstraction) and never know whether SMTP or SendGrid is used. Inside `SmtpEmailSender`, the credentials and retry logic are private (encapsulation)."

**Cross-questions:**
- *Can we achieve abstraction without encapsulation?* - Not cleanly; encapsulation is the mechanism that hides the details, so it supports abstraction.
- *Why use a property instead of a public field?* - A property lets us add validation, make it read-only, or change the implementation later without breaking callers.

**In one line for the interview:** "Abstraction shows what is necessary at the design level; encapsulation hides and protects how it is done at the implementation level."

### Q41. Explain Inheritance?

Inheritance is a mechanism where a **child (derived) class acquires the members of a parent (base) class**. It represents an **"is-a"** relationship - a `Manager` **is an** `Employee`. The main benefits are **code reuse** and enabling **polymorphism**.

```csharp
public class Employee
{
    public string Name { get; set; } = "";
    public virtual decimal CalculateSalary() => 30000;
}

public class Manager : Employee                  // Manager inherits Employee
{
    public override decimal CalculateSalary() => base.CalculateSalary() + 20000;
}
```

`Manager` gets `Name` for free and changes only the salary calculation.

**Types of inheritance in C#:**
- **Single** - B inherits from A.
- **Multilevel** - C inherits from B, which inherits from A.
- **Hierarchical** - B and C both inherit from A.
- **Multiple** - **not supported for classes** in C#; a class can have only one base class. We achieve it with **interfaces**.

**Note:**
- `base` calls the parent's constructor or members.
- `sealed` stops a class from being inherited further.
- Constructors are **not inherited**; the parent constructor runs first (Part 7).
- Prefer **composition over inheritance** for "has-a" relationships - a `Car` **has an** `Engine`, it is not an engine.

**In one line for the interview:** "Inheritance lets a child class reuse and extend a parent class, modelling an is-a relationship; C# supports single, multilevel and hierarchical inheritance, and multiple inheritance only through interfaces."

### Q42. Explain virtual keyword?

The `virtual` keyword marks a base-class member - method, property, indexer or event - as **overridable**. A derived class can then provide its own implementation using `override`, and the version that runs is decided **at runtime** based on the actual object.

```csharp
public class Shape
{
    public virtual double Area() => 0;                  // can be overridden
}

public class Circle : Shape
{
    public double Radius { get; init; }
    public override double Area() => Math.PI * Radius * Radius;
}

Shape s = new Circle { Radius = 2 };   // reference type Shape, object type Circle
Console.WriteLine(s.Area());           // 12.566... - Circle's version runs
```

**Note:**
- In C#, methods are **non-virtual by default** (in Java they are virtual by default).
- `virtual` cannot be combined with `static`, `private` or `abstract` (abstract members are implicitly virtual).
- If the base method is not virtual and the child declares a method with the same name, the child **hides** it (method hiding with `new`), it does not override it (Q70).

**In one line for the interview:** "virtual allows a derived class to override a base member, and the call is resolved at runtime based on the actual object."

### Q43. What is overriding?

Overriding is when a **derived class provides a new implementation of a base-class `virtual` or `abstract` member** with the **same signature**, using the `override` keyword. It is **runtime (dynamic) polymorphism**.

```csharp
public class Payment
{
    public virtual void Process() => Console.WriteLine("Generic payment");
}

public class CardPayment : Payment
{
    public override void Process() => Console.WriteLine("Card payment");
}

Payment p = new CardPayment();
p.Process();      // Card payment - the actual object decides
```

**Rules of overriding:**
1. Same name, same parameters, same return type (a more specific **covariant return type** is allowed from C# 9).
2. Accessibility cannot be changed.
3. The base member must be `virtual`, `abstract` or already `override`.
4. Use `sealed override` to stop further overriding down the hierarchy.

**Note - overriding vs hiding:** With `new` (method hiding), the **reference type** decides which method runs, not the object type.

```csharp
class A { public void Show() => Console.WriteLine("A"); }
class B : A { public new void Show() => Console.WriteLine("B"); }

A obj = new B();
obj.Show();       // A - hiding, not overriding
```

**In one line for the interview:** "Overriding redefines a virtual or abstract base method in the child class with the same signature, and the actual object decides at runtime which version runs."

### Q44. Explain overloading?

Overloading means having **multiple methods with the same name but different parameters** - a different number, type or order of parameters. The compiler decides which one to call **at compile time** based on the arguments.

```csharp
public class Calculator
{
    public int    Add(int a, int b)          => a + b;
    public int    Add(int a, int b, int c)   => a + b + c;
    public double Add(double a, double b)    => a + b;
}

calc.Add(1, 2);        // first method
calc.Add(1, 2, 3);     // second method
calc.Add(1.5, 2.5);    // third method
```

**Note - points interviewers check:**
1. **Return type alone cannot** differentiate overloads - this will not compile.
2. `ref`, `out` and `in` can differentiate overloads, but not `ref` vs `out` alone.
3. **Constructors** can be overloaded.
4. **Optional parameters** and **`params`** can reduce the number of overloads you need.

**In one line for the interview:** "Overloading is same method name with different parameters in the same class, resolved by the compiler at compile time."

### Q45. Overloading vs Overriding?

Both are forms of **polymorphism**, but they work at different times:

- **Overloading** - same name, **different parameters**, decided at **compile time**. No inheritance needed.
- **Overriding** - same name **and same parameters**, redefined in a **child class**, decided at **runtime**.

| Aspect | Overloading | Overriding |
|---|---|---|
| Polymorphism type | Compile-time (static, early binding) | Runtime (dynamic, late binding) |
| Signature | Same name, different parameters | Same name and same parameters |
| Where | Same class (or base and child) | Base and child class - needs inheritance |
| Keywords | None | `virtual` / `abstract` and `override` |
| Return type | Can differ, but cannot be the only difference | Must match (covariant allowed from C# 9) |
| Purpose | Same operation on different inputs | Change or specialise inherited behavior |
| Static methods | Can be overloaded | Cannot be overridden |

**Real project example:** "Our logger has overloads - `Log(string)`, `Log(string, Exception)`, `Log(string, params object[])` - for convenience. Our notification classes override a virtual `Send()` method - `EmailNotification` and `SmsNotification` each send differently, and the service calls `Send()` without knowing the type."

**Cross-questions:**
- *Can we overload by return type only?* - No, the compiler cannot decide which one to call.
- *Can we override a static method?* - No; static members belong to the type, not to an object, so there is no runtime dispatch.
- *Can we override a private method?* - No; private members are not visible to the child class.
- *What is the difference between override and new?* - `override` uses the object type at runtime; `new` hides the method and uses the reference type (Q71).

**In one line for the interview:** "Overloading is same name with different parameters, resolved at compile time; overriding is same signature redefined in a child class, resolved at runtime."

---

[<- Back to Module 2 - .NET / C#](README.md)
