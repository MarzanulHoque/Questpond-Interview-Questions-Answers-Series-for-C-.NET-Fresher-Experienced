# Part 7 - Constructors & Parent Child Constructor

[<- Module 2 - .NET / C#](README.md)

### Q64. Why do we need constructors?

A constructor is a special method that runs when an object is created, so the object starts in a valid, fully initialized state.

- Same name as the class, no return type; can be overloaded and chained (`this(...)`, `base(...)`).
- Used to set required fields, validate arguments and receive dependencies (constructor injection).
- If you write none, the compiler adds a public parameterless one. Once you write any constructor, that default is no longer generated.
- Kinds: default, parameterized, copy (user-written), static, private (Singleton / static-only classes), and C# 12 **primary constructors**.

```csharp
public class Customer
{
    public string Name { get; }
    public Customer(string name)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(name);
        Name = name;
    }
}

// C# 12 primary constructor - parameters are in scope for the whole class
public class OrderService(IOrderRepository repo)
{
    public Order? Get(int id) => repo.Find(id);
}
```

### Q65. In parent child which constructor fires first?

The **parent (base) constructor body runs first**, then the child constructor body. Construction goes top-down from `System.Object` to the most derived class.

- The child constructor is called first, but its first act is to call `base(...)` (implicitly the parameterless one if you do not write it).
- Destruction (finalizers) goes the other way: child first, then parent.
- If the base has no parameterless constructor, the child must call `base(args)` explicitly or it will not compile.

```csharp
class Parent { public Parent() => Console.WriteLine("Parent ctor"); }
class Child : Parent { public Child() => Console.WriteLine("Child ctor"); }

new Child();
// Parent ctor
// Child ctor
```

### Q66. How are initializers executed?

Field initializers run **before** the constructor body, and in a parent/child hierarchy the **child's field initializers run before the parent's**. This is the subtle C# point interviewers look for.

Order for `new Child()`:

1. Child field initializers
2. Parent field initializers
3. Parent constructor body
4. Child constructor body

Why: the compiler puts field initializers at the top of each constructor, *before* the call to `base(...)`. So the child's initializers run, then control goes to the parent constructor (its initializers, then its body), then back to the child body.

```csharp
class Parent
{
    int p = Log("Parent initializer");
    public Parent() => Log("Parent ctor");
    protected static int Log(string s) { Console.WriteLine(s); return 0; }
}
class Child : Parent
{
    int c = Log("Child initializer");
    public Child() => Log("Child ctor");
}
// new Child():
// Child initializer
// Parent initializer
// Parent ctor
// Child ctor
```

- Within one class, initializers run in textual order.
- This is the opposite of Java, where parent initializers run first. Because of this, it is safe in C# for a virtual method called from the base constructor to read child fields set by initializers (but not fields set in the child constructor body). Calling virtual methods from constructors is still best avoided.
- Constructors that chain with `this(...)` do not repeat the initializers; they run once, in the constructor that calls `base`.

### Q67. How are static constructors executed in parent child?

Static constructors run **child first, then parent** when you create a child instance, which is the reverse of instance constructors.

Full order for the first `new Child()`:

1. Child static field initializers, then child static constructor
2. Parent static field initializers, then parent static constructor
3. Child instance initializers, then parent instance initializers
4. Parent constructor body, then child constructor body

Why: creating `Child` triggers its static constructor first. The parent's static constructor is triggered only when the parent type is first touched, which happens when the child's instance constructor calls `base()`.

```csharp
class Parent
{
    static Parent() => Console.WriteLine("Parent static");
    public Parent() => Console.WriteLine("Parent instance");
}
class Child : Parent
{
    static Child() => Console.WriteLine("Child static");
    public Child() => Console.WriteLine("Child instance");
}
// new Child();  -> Child static, Parent static, Parent instance, Child instance
// new Child();  -> Parent instance, Child instance  (statics run only once)
```

Note: if the child's static constructor itself touches a static member of the parent, the parent static constructor runs at that point, nested inside the child's.

### Q68. When does static constructor fire?

A static constructor runs **once per type per AppDomain/process**, automatically, just before the first instance is created or the first static member is accessed, whichever happens first.

- No access modifier, no parameters, cannot be called directly, cannot be overloaded.
- Thread-safe: the CLR guarantees it runs only once even with many threads.
- If it throws, the type is unusable for the life of the process (`TypeInitializationException` every time).
- Without an explicit static constructor, the class is marked `beforefieldinit` and the runtime may run static field initializers earlier (lazily or eagerly). Adding an explicit static constructor makes the timing precise. This matters for lazy Singleton (see Q155).

---

[<- Back to Module 2 - .NET / C#](README.md)
