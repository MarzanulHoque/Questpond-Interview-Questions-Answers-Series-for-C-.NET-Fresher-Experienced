# Part 4 - Polymorphism, Static vs Dynamic polymorphism and operator overloading

[<- Module 2 - .NET / C#](README.md)

### Q46. What is polymorphism?

Polymorphism means **"many forms"**. It is the ability of the **same method call to behave differently** depending on the context - either the **arguments** we pass (overloading) or the **actual object** behind a reference (overriding).

Let us see a simple example. We have a list of shapes, and we call `Area()` on each one. We write one line of code, but each shape calculates its area in its own way.

```csharp
public abstract class Shape { public abstract double Area(); }

public class Circle : Shape
{
    public double Radius { get; init; }
    public override double Area() => Math.PI * Radius * Radius;
}

public class Square : Shape
{
    public double Side { get; init; }
    public override double Area() => Side * Side;
}

List<Shape> shapes = [new Circle { Radius = 1 }, new Square { Side = 2 }];
foreach (var shape in shapes)
    Console.WriteLine(shape.Area());     // 3.14..., then 4 - same call, different behavior
```

**Why it is useful:** The loop is written against `Shape`. Tomorrow we can add a `Triangle` class and the loop does not change at all - that is the Open/Closed Principle in action.

**Note:** There are two types of polymorphism - **static (compile-time)** and **dynamic (runtime)**. See Q48.

**In one line for the interview:** "Polymorphism means the same call behaves differently based on the arguments or the actual object type."

### Q47. Can polymorphism work without inheritance?

**Yes, partially.** The classic answer is:

- **Static (compile-time) polymorphism works without inheritance** - method overloading and operator overloading happen inside a single class.
- **Dynamic (runtime) polymorphism needs inheritance** - overriding requires a base class with `virtual`/`abstract` members, or an interface.

**Other forms that do not need class inheritance:**
- **Generics** (parametric polymorphism) - `List<T>` works with any `T`.
- **Interfaces** - unrelated classes implementing `IComparable<T>` can be used polymorphically. Strictly this is interface implementation, not class inheritance.
- **Duck typing** - `foreach` only needs a `GetEnumerator()` method, and `dynamic` resolves members at runtime.

**In one line for the interview:** "Static polymorphism like overloading works without inheritance; dynamic polymorphism through overriding needs inheritance or an interface."

### Q48. Explain static vs dynamic polymorphism?

- **Static polymorphism** is resolved by the **compiler** at **compile time**. It is achieved through **method overloading** and **operator overloading**. Also called **early binding**.
- **Dynamic polymorphism** is resolved at **runtime** based on the **actual object type**. It is achieved through **method overriding** (`virtual` / `override`, `abstract`) and interfaces. Also called **late binding**.

Let us see both:

```csharp
// STATIC - the compiler picks the method from the argument type
void Print(int x)    => Console.WriteLine($"int {x}");
void Print(string s) => Console.WriteLine($"string {s}");

Print(5);        // int 5       - decided at compile time
Print("hi");     // string hi   - decided at compile time

// DYNAMIC - the runtime picks the method from the object type
Animal animal = GetAnimalFromConfig();   // could be Dog or Cat
animal.Speak();                          // decided at runtime
```

In the second case the compiler cannot know which `Speak()` will run, because the object is only known when the program runs.

| Aspect | Static / Compile-time | Dynamic / Runtime |
|---|---|---|
| Achieved by | Method overloading, operator overloading | Method overriding, abstract methods, interfaces |
| Binding | Early binding | Late binding (via the virtual method table) |
| Inheritance needed | No | Yes (or interface implementation) |
| Decided by | Compiler, from the argument types | Runtime, from the actual object type |
| Performance | Slightly faster | Small virtual-dispatch overhead |
| Flexibility | Less | More - behavior can be chosen at runtime |

**Real project example:** "Our report service has overloads `Export(Report)` and `Export(Report, ExportOptions)` - static polymorphism. The actual export format is dynamic: `IReportExporter` is implemented by `PdfExporter` and `ExcelExporter`, and the right one is injected at runtime based on the user's choice."

**Cross-questions:**
- *What is a virtual method table (v-table)?* - A per-type table of method addresses; a virtual call looks up the correct method for the actual object at runtime.
- *Is method hiding (`new`) runtime polymorphism?* - No; with hiding, the reference type decides at compile time.
- *Which is better?* - Neither; overloading is for convenience on different inputs, overriding is for extensible behavior.

**In one line for the interview:** "Static polymorphism is overloading, decided at compile time; dynamic polymorphism is overriding, decided at runtime based on the actual object."

### Q49. Explain operator overloading?

Operator overloading lets us **define how operators like `+`, `-`, `==` or `>` behave for our own types**, so a custom type can be used as naturally as a built-in type.

Let us take a `Money` type. Without operator overloading we would write `Money.Add(a, b)`. With it, we can simply write `a + b`.

```csharp
public readonly record struct Money(decimal Amount, string Currency)
{
    public static Money operator +(Money a, Money b)
    {
        if (a.Currency != b.Currency)
            throw new InvalidOperationException("Currency mismatch");
        return new Money(a.Amount + b.Amount, a.Currency);
    }

    public static bool operator >(Money a, Money b) => a.Amount > b.Amount;
    public static bool operator <(Money a, Money b) => a.Amount < b.Amount;
}

var total = new Money(10, "USD") + new Money(5, "USD");   // Money { Amount = 15, Currency = USD }
```

**Note - rules interviewers check:**
1. An operator method must be **`public static`**, and at least one parameter must be the containing type.
2. Some operators must be overloaded **in pairs**: `==` / `!=`, `<` / `>`, `<=` / `>=`. When you overload `==`, also override `Equals` and `GetHashCode`.
3. Some operators **cannot** be overloaded: `=`, `&&` and `||` (directly), `?:`, `new`, `is`, `as`, `typeof`, `.`.
4. Compound assignments such as `+=` are derived automatically from `+`.
5. We can also define **`implicit` / `explicit` conversion operators**.
6. Operator overloading is a form of **static (compile-time) polymorphism**.

**In one line for the interview:** "Operator overloading lets us define the behavior of operators like + or == for our own types using public static operator methods."

---

[<- Back to Module 2 - .NET / C#](README.md)
