# Part 2 - Questions on Delegates, Event and Delegates vs Events

[<- Module 2 - .NET / C#](README.md)

### Q31. What is a delegate and How to create a delegate?

A delegate is a **pointer to a function**, and it is **type-safe**. Type-safe means a delegate can only point to methods whose signature matches it - the same input parameters and the same return type.

Creating and using a delegate is a three-step process:

**Step 1 - Declare the delegate.** The declaration describes the "shape" of the method it can point to.

```csharp
public delegate int MathOp(int a, int b);   // points to any method: (int, int) -> int
```

**Step 2 - Point the delegate to a method.** The method must match the signature.

```csharp
public class Calc
{
    public static int Add(int a, int b) => a + b;
}

MathOp op = Calc.Add;          // or: MathOp op = new MathOp(Calc.Add);
```

**Step 3 - Invoke the delegate.**

```csharp
int result = op(2, 3);         // 5  (same as op.Invoke(2, 3))
```

**Note:**
- In modern C# we rarely declare custom delegates. .NET gives us ready-made generic delegates:
  - `Action<...>` - for methods that return `void`.
  - `Func<..., TResult>` - for methods that return a value; the **last** type is the return type.
  - `Predicate<T>` - for methods that return `bool`.

```csharp
Func<int, int, int> multiply = (a, b) => a * b;
Action<string> log = Console.WriteLine;
Predicate<int> isEven = n => n % 2 == 0;
```

**In one line for the interview:** "A delegate is a type-safe function pointer - we declare it, point it to a method with a matching signature, and invoke it."

### Q32. Where have you used delegates?

The real use of a delegate is **callbacks** - when a method finishes its work, it calls back the caller through the delegate. The caller decides *what* should happen; the method only decides *when*.

Let us take a simple example. We have a long-running file-processing method and the caller wants to show progress. The method does not know whether progress goes to the console, a progress bar or a log file - so the caller passes that logic in as a delegate.

```csharp
void ProcessFile(string path, Action<int> onProgress)
{
    for (int i = 0; i <= 100; i += 10)
    {
        // ... process part of the file ...
        onProgress(i);                       // call back the caller
    }
}

// Caller 1: show on console
ProcessFile("orders.csv", p => Console.WriteLine($"{p}% done"));

// Caller 2: update a progress bar
ProcessFile("orders.csv", p => progressBar.Value = p);
```

**Other places where we use delegates every day:**
- **LINQ** - `orders.Where(o => o.Total > 100)`; `Where` takes a `Func<Order, bool>`.
- **Events** - every event in .NET (button click, `PropertyChanged`) is built on delegates.
- **ASP.NET Core** - inline middleware `app.Use(async (ctx, next) => ...)`, Minimal API handlers `app.MapGet("/", () => "Hello")`, and factory registrations `services.AddScoped(sp => ...)`.
- **Threading** - `Task.Run(() => DoWork())`.
- **Strategy without classes** - passing a `Func<decimal, decimal>` as a discount rule into a pricing method.

**In one line for the interview:** "I have used delegates mainly for callbacks - progress reporting, LINQ predicates, event handlers and middleware in ASP.NET Core."

### Q33. What is a Multicast delegates?

A normal delegate points to one method. A **multicast delegate points to more than one method**. When we invoke it, **all the methods are called one after another**, in the order in which they were added.

We add methods using `+=` and remove them using `-=`.

```csharp
Action<string> notify = SendEmail;
notify += SendSms;          // add second method
notify += WriteLog;         // add third method

notify("Order placed");     // calls SendEmail -> SendSms -> WriteLog

notify -= SendSms;          // remove SendSms
```

Internally, the delegate keeps these methods in an **invocation list**.

**Note - points interviewers check:**
1. If the delegate **returns a value**, you get only the **last** method's return value.
2. If one method **throws an exception**, the remaining methods are **not** called. If you want each method to run independently, loop through `GetInvocationList()` and call each one inside its own `try/catch`.
3. Every delegate in C# derives from `System.MulticastDelegate`.

**In one line for the interview:** "A multicast delegate holds references to multiple methods and calls all of them, in sequence, when invoked."

### Q34. What is a Event?

Events are used for **publisher-subscriber** communication. One class **publishes** (raises) a notification, and many other classes **subscribe** to it and react.

An event is built on top of a delegate - you can think of it as a **delegate with a protective cover**:
- Only the class that **declares** the event can **raise** it.
- Outside classes can only **subscribe (`+=`)** or **unsubscribe (`-=`)**.

Take a button on a screen. The button is the publisher and raises `Click`. Different parts of the application subscribe to `Click` and do their own work - but none of them can raise `Click` themselves, and none of them can remove another subscriber.

**Note:**
- The standard .NET event signature is `void Handler(object? sender, TEventArgs e)`:
  - `sender` - the object that raised the event.
  - `e` - the data that comes with the event.
- So we normally declare events with the built-in delegates `EventHandler` or `EventHandler<T>`.
- Examples: `Button.Click`, `FileSystemWatcher.Changed`, `INotifyPropertyChanged.PropertyChanged`.

**In one line for the interview:** "An event is an encapsulated delegate used for publisher-subscriber - only the owner raises it, others can only subscribe and unsubscribe."

### Q35. How to create a event?

Let us create an event step by step. The scenario: whenever an order is placed, other parts of the system (email, warehouse) should get notified.

**Step 1 - Create a class for the event data.** It inherits from `EventArgs`.

```csharp
public class OrderEventArgs : EventArgs
{
    public int OrderId { get; init; }
}
```

**Step 2 - Declare the event in the publisher and raise it.**

```csharp
public class OrderService
{
    public event EventHandler<OrderEventArgs>? OrderPlaced;   // the event

    public void PlaceOrder(int id)
    {
        // ... save the order ...
        OnOrderPlaced(new OrderEventArgs { OrderId = id });
    }

    protected virtual void OnOrderPlaced(OrderEventArgs e)
        => OrderPlaced?.Invoke(this, e);   // raise only if someone has subscribed
}
```

**Step 3 - Subscribe from the subscriber.**

```csharp
var service = new OrderService();

service.OrderPlaced += (sender, e) => Console.WriteLine($"Email sent for order {e.OrderId}");
service.OrderPlaced += (sender, e) => Console.WriteLine($"Warehouse notified for order {e.OrderId}");

service.PlaceOrder(101);
// Email sent for order 101
// Warehouse notified for order 101
```

**Note:**
- We raise the event from a `protected virtual OnXxx` method so that child classes can override how it is raised.
- `?.Invoke` ensures we do not get a `NullReferenceException` when nobody has subscribed.
- **Always unsubscribe (`-=`)** when the subscriber is done. The publisher holds a reference to the subscriber, so if you forget to unsubscribe, the garbage collector cannot clean up the subscriber. This is one of the most common causes of **memory leaks** in .NET applications.

### Q36. Delegate vs Events.

This is one of the most asked questions, and the answer is very simple: **an event is an encapsulated delegate.**

To see why we need that encapsulation, let us see what goes wrong if we expose a plain delegate.

```csharp
public class Publisher
{
    public Action? OnChangeDelegate;      // plain public delegate
    public event Action? OnChangeEvent;   // event
}

var p = new Publisher();

// With a plain delegate, outsiders can do dangerous things:
p.OnChangeDelegate = null;        // wipes out ALL subscribers
p.OnChangeDelegate?.Invoke();     // raises it from outside the publisher

// With an event, the compiler stops both:
p.OnChangeEvent = null;           // compile error - only += and -= allowed
p.OnChangeEvent();                // compile error - only Publisher can raise it
```

So the `event` keyword puts a protective wrapper over the delegate.

| Aspect | Delegate | Event |
|---|---|---|
| What it is | A type - a function pointer | A class member that wraps a delegate |
| Invoke from outside the class | Yes | No - only the declaring class |
| Assign with `=` from outside | Yes - can remove all subscribers | No - only `+=` and `-=` |
| Use as a parameter or local variable | Yes | No |
| Typical use | Callbacks, LINQ, passing methods | Publisher-subscriber notifications |
| Relationship | Independent | Built on top of a delegate |

**When to use what:**
- Use a **delegate** (`Func` / `Action`) when you want to **pass a method** to another method - callbacks, LINQ, strategies.
- Use an **event** when an object needs to **notify many subscribers** that something has happened.

**In one line for the interview:** "Delegate is a function pointer; event is an encapsulated delegate - subscribers can only add or remove handlers, and only the publisher can raise it."

---

[<- Back to Module 2 - .NET / C#](README.md)
