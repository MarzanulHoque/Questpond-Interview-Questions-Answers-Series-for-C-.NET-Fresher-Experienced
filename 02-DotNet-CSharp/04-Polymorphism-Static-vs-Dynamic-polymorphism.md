# Part 4 - Polymorphism, Static vs Dynamic polymorphism and operator overloading

[<- Module 2 - .NET / C#](README.md)

### Q46. What is polymorphism?

**Polymorphism ("many forms") is the ability of the same method call or object reference to behave differently depending on context - either the arguments passed (overloading) or the actual runtime type of the object (overriding).**

```csharp
List<Shape> shapes = [new Circle { R = 1 }, new Square { Side = 2 }];
foreach (var s in shapes)
    Console.WriteLine(s.Area());     // each shape computes its own area
```

- Benefit: write code against a base type/interface and plug in new implementations without changing that code (Open/Closed principle).
- Types: compile-time (static) and runtime (dynamic) - see Q48.

### Q47. Can polymorphism work without inheritance?

**Yes, partially. Compile-time polymorphism (method and operator overloading) and generics need no inheritance; runtime polymorphism via overriding does require inheritance (or interface implementation).**

- Method overloading - same class, no inheritance.
- Operator overloading.
- Generics (parametric polymorphism): `List<T>` works for any `T`.
- Interfaces: unrelated classes implementing `IComparable` behave polymorphically (technically interface implementation, not class inheritance).
- Duck typing / patterns: `foreach` only needs a `GetEnumerator()` method; `dynamic`.

Expected classic answer: *"Static polymorphism (overloading) works without inheritance; dynamic polymorphism (overriding) needs inheritance."*

### Q48. Explain static vs dynamic polymorphism?

**Static (compile-time) polymorphism is resolved by the compiler via method or operator overloading; dynamic (runtime) polymorphism is resolved at runtime based on the actual object type via virtual method overriding.**

| | Static / Compile-time | Dynamic / Runtime |
|---|---|---|
| Achieved by | Method overloading, operator overloading | Method overriding (`virtual`/`override`, `abstract`), interfaces |
| Binding | Early binding | Late binding (virtual method table) |
| Inheritance needed | No | Yes (or interface implementation) |
| Performance | Slightly faster | Small virtual dispatch overhead |
| Flexibility | Less | More - behavior chosen at runtime |

```csharp
// Static
void Print(int x)    => Console.WriteLine($"int {x}");
void Print(string s) => Console.WriteLine($"string {s}");
Print(5); Print("hi");           // decided at compile time

// Dynamic
Animal a = GetAnimal();          // could return Dog or Cat
a.Speak();                       // decided at runtime
```

### Q49. Explain operator overloading?

**Operator overloading lets you redefine how operators (`+`, `-`, `==`, `<`, etc.) work for your own types by writing `public static` operator methods, so custom types can be used naturally like built-in types.**

```csharp
public readonly record struct Money(decimal Amount, string Currency)
{
    public static Money operator +(Money a, Money b)
    {
        if (a.Currency != b.Currency) throw new InvalidOperationException("Currency mismatch");
        return new Money(a.Amount + b.Amount, a.Currency);
    }
    public static bool operator >(Money a, Money b) => a.Amount > b.Amount;
    public static bool operator <(Money a, Money b) => a.Amount < b.Amount;
}

var total = new Money(10, "USD") + new Money(5, "USD");   // Money { Amount = 15, Currency = USD }
```

- Must be `public static`; at least one parameter must be the containing type.
- Some must be overloaded in pairs: `==`/`!=`, `<`/`>`, `<=`/`>=` (also override `Equals`/`GetHashCode` when overloading `==`).
- Cannot overload: `=`, `&&`, `||` (directly), `?:`, `new`, `is`, `as`, `typeof`, `.`. Compound assignments like `+=` are derived automatically from `+`.
- Also: `implicit`/`explicit` conversion operators. Since C# 11, generic math uses `static abstract` interface operators (`INumber<T>`).
- It is a form of compile-time polymorphism.

---

[<- Back to Module 2 - .NET / C#](README.md)
