# Part 8 - Shadowing, Sealed, Nested Classes and Partial Classes

[<- Module 2 - .NET / C#](README.md)

### Q69. What is Shadowing?

Shadowing means a child class declares a member with the same name as a parent member and **hides** the parent's version, using the `new` keyword in C# (`Shadows` in VB.NET).

- The parent member does not need to be `virtual`.
- Which version runs is decided by the **compile-time (reference) type**, not the runtime object type.
- Without `new`, the compiler gives warning CS0108; the hiding still happens. `new` just says "I mean it".
- In VB.NET, `Shadows` hides by name (all overloads, even a method can hide a property); C# `new` hides by signature.

### Q70. Explain method hiding?

Method hiding is shadowing applied to methods: the child defines a method with the same signature and marks it `new`, so calls through a child reference use the child version and calls through a parent reference use the parent version.

```csharp
class Parent { public void Show() => Console.WriteLine("Parent"); }
class Child : Parent { public new void Show() => Console.WriteLine("Child"); }

Child c = new Child();
Parent p = c;
c.Show(); // Child
p.Show(); // Parent  -> no polymorphism
```

### Q71. Shadowing vs Overriding?

Overriding replaces the parent's behavior polymorphically (runtime type decides); shadowing hides it (reference type decides).

| | Overriding | Shadowing / Hiding |
|---|---|---|
| Keywords | parent `virtual`/`abstract`, child `override` | child `new` (parent needs nothing) |
| Binding | Runtime (late binding, v-table) | Compile time (reference type) |
| `Parent p = new Child(); p.M()` | Calls Child.M | Calls Parent.M |
| Signature | Must match exactly, including return type (covariant returns allowed since C# 9) | Can differ in return type, access, even member kind |
| Parent permission | Parent must allow it | Parent cannot prevent it |
| Intent | Extend/specialize behavior | Break the link with parent member |

### Q72. When do we need Shadowing?

Rarely. Use it when you cannot or should not override, mostly to protect your class from changes in a base class you do not control.

- A third-party base class adds a member in a new version that clashes with a member you already have; `new` keeps your code working and makes the intent explicit.
- The base member is not `virtual` and you need a different implementation when callers use your derived type.
- Changing the return type to something more specific (before C# 9 covariant returns), e.g. a `new` property returning a derived type.
- It breaks polymorphism (can violate Liskov), so prefer `override` or composition when possible.

### Q73. Explain Sealed Classes?

A `sealed` class cannot be inherited. It is the end of the inheritance chain.

- Used for security and correctness (e.g. `System.String` is sealed so no one can change string behavior), for classes not designed for extension, and for performance: the JIT can de-virtualize calls on sealed types. .NET 8 analyzers (CA1852) suggest sealing internal types that have no subclasses.
- `sealed` can also be used on an `override` method to stop further overriding: `public sealed override void Run()`.
- Static classes are implicitly `abstract sealed`. Structs are implicitly sealed.

```csharp
public sealed class TaxCalculator { }
// class MyTax : TaxCalculator { }  // CS0509: cannot derive from sealed type
```

### Q74. Can we create instance of sealed classes?

Yes. Sealed only blocks inheritance, not instantiation: `var t = new TaxCalculator();` is fine. (A **static** class, which is sealed and abstract, cannot be instantiated.)

### Q75. What are nested classes and when to use them?

A nested class is a class declared inside another class. Use it when a type is only meaningful to, or a helper of, its outer class.

- Default accessibility is `private` (unlike top-level types, which default to `internal`).
- Typical uses: builder classes (`Order.Builder`), private enumerators/iterators, private node types (`LinkedList.Node`), DTOs used only inside one class, the nested-holder lazy Singleton (Q161).
- Improves encapsulation and keeps the namespace clean. Avoid public nested types for general use (CA1034), since callers must write `Outer.Inner`.

```csharp
public class LinkedStack<T>
{
    private Node? _top;
    private class Node(T value, Node? next)
    {
        public T Value { get; } = value;
        public Node? Next { get; } = next;
    }
    public void Push(T v) => _top = new Node(v, _top);
}
```

### Q76. Can Nested class access outer class variables?

Yes, including **private** members, because the nested class is part of the outer class's scope. But it needs an **instance** of the outer class to reach instance members; there is no hidden reference to the outer instance like Java inner classes have. Static members of the outer class are accessible directly.

```csharp
class Outer
{
    private int _secret = 42;
    private static int _count = 1;
    public class Inner
    {
        public int Read(Outer o) => o._secret + _count; // allowed
    }
}
```

The reverse is not true: the outer class cannot access the nested class's private members.

### Q77. Can we have public, protected access modifiers in nested class?

Yes. A nested type can use all access modifiers: `public`, `private` (default), `protected`, `internal`, `protected internal`, `private protected`. Top-level types can only be `public` or `internal` (or `file` in C# 11+). A `protected` nested class is visible to classes that derive from the outer class.

### Q78. Explain Partial classes?

The `partial` keyword lets one class (or struct, interface, record) be split across multiple files. The compiler merges all parts into a single type at compile time.

- All parts must use `partial`, be in the same assembly and namespace, and have compatible modifiers. If any part is `sealed`/`abstract` or names a base class, it applies to the whole type.
- **Partial methods**: a signature in one part, optional implementation in another. Classic partial methods (void, private, no `out`) are removed if not implemented. Since C# 9 partial methods can have access modifiers and return values but then must be implemented. C# 13 adds partial properties.

```csharp
// Customer.cs
public partial class Customer { public string Name { get; set; } = ""; }
// Customer.Validation.cs
public partial class Customer { public bool IsValid() => Name.Length > 0; }
```

### Q79. In what scenarios do we use partial classes?

Mainly to separate generated code from hand-written code so regeneration does not overwrite your changes.

- WinForms/WPF designer files (`Form1.Designer.cs`), EF scaffolded entities and `DbContext`, gRPC/WCF proxies.
- **Source generators** in modern .NET: `[GeneratedRegex]`, `[LoggerMessage]`, `System.Text.Json` contexts, CommunityToolkit MVVM `[ObservableProperty]` all require `partial`.
- Splitting a very large class across files or team members (often a code smell; consider refactoring instead).
- Keeping platform-specific code apart (e.g. MAUI `Platforms/Android/MyService.cs`).

---

[<- Back to Module 2 - .NET / C#](README.md)
