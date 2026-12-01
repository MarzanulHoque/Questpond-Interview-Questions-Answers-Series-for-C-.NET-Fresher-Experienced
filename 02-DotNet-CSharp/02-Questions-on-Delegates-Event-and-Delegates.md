# Part 2 - Questions on Delegates, Event and Delegates vs Events

[<- Module 2 - .NET / C#](README.md)

### Q31. What is a delegate and How to create a delegate?

**In simple words:** A **delegate** is a type-safe reference to a method. "Type-safe" means it can only point to methods with a matching **signature** (same parameters and same return type). You use it in three steps: **declare** the delegate type, **point** it at a method, and **invoke** (call) it.

**Real-life example:** A TV remote button is a delegate. You "program" the button to a channel (point it to a method), and when you press it (invoke), that channel plays.

**How it works / key points:**
- Step 1 - **Declare**: describe the method shape.
- Step 2 - **Create**: assign a matching method to it.
- Step 3 - **Invoke**: call it like a method.
- **Built-in delegates** (preferred today, so custom delegates are rarely needed):
  - **`Action<...>`**: returns `void`.
  - **`Func<..., TResult>`**: returns a value (the last type is the return type).
  - **`Predicate<T>`**: returns `bool`.

**Code example:**
```csharp
// 1. Declare: any method that takes two ints and returns an int
public delegate int MathOp(int a, int b);

public class Calc
{
    public static int Add(int a, int b) => a + b;   // matches the MathOp shape
}

// 2. Create / point to a method
MathOp op = Calc.Add;            // or: new MathOp(Calc.Add)

// 3. Invoke
int result = op(2, 3);           // 5  (same as op.Invoke(2, 3))

// Lambdas + built-in generic delegates (preferred today)
Func<int, int, int> mul = (a, b) => a * b;      // two ints in, int out
Action<string> log = Console.WriteLine;         // string in, nothing out
Predicate<int> isEven = n => n % 2 == 0;        // int in, bool out
```

**Say this in the interview:**
> "A delegate is a type-safe reference to a method with a specific signature. I declare the delegate type, assign a matching method or lambda, and invoke it. In modern C# I mostly use the built-in Func, Action and Predicate instead of declaring custom delegates."

### Q32. Where have you used delegates?

**In simple words:** Delegates are everywhere in real projects: **callbacks**, **events**, **LINQ**, and passing **behaviour** (a "strategy") into a method.

**Real-life example:** A pizza shop asks, "How should we tell you the order is ready - SMS or call?" You hand them the method. That is a delegate in daily life.

**How it works / key points:**
- **LINQ**: `orders.Where(o => o.Total > 100)` - `Where` takes a `Func<T,bool>`.
- **Events / UI**: button click handlers, `INotifyPropertyChanged`.
- **Callbacks**: progress reporting from a long-running process (`IProgress<T>`, `Action<int> onProgress`).
- **ASP.NET Core**:
  - Middleware: `app.Use(async (ctx, next) => ...)`.
  - Minimal API handlers.
  - Factory registrations: `services.AddScoped(sp => new Foo(...))`.
  - Options configuration via `Action<TOptions>`.
- **Threading**: `Task.Run(() => ...)`, `Thread` start methods.
- **Strategy pattern without classes**: pass a `Func<decimal, decimal>` as a discount rule.

**Code example:**
```csharp
// The caller decides what to do with progress - the method just reports it
void ProcessFile(string path, Action<int> onProgress)
{
    for (int i = 0; i <= 100; i += 10)
        onProgress(i);                          // call back with the current percent
}

ProcessFile("a.csv", p => Console.WriteLine($"{p}%"));   // print progress to the console
```

**Say this in the interview:**
> "I use delegates daily - in LINQ predicates, event handlers, progress callbacks, and in ASP.NET Core for middleware, Minimal API handlers and factory registrations. I also use Func parameters as a lightweight strategy pattern, for example passing a discount rule into a pricing method."

### Q33. What is a Multicast delegates?

**In simple words:** A **multicast delegate** points to **more than one method**. These methods are kept in an **invocation list**. When you call the delegate, all methods run, one after another, in order. Add methods with `+=` and remove them with `-=`.

**Real-life example:** A school sends one announcement, and it goes by email, SMS and the notice board at once. One trigger, many actions.

**How it works / key points:**
- If the delegate **returns a value**, only the **last** method's return value is kept.
- If one method **throws**, the rest are **not** called. To be safe, use **`GetInvocationList()`** and call each method in its own try/catch.
- Every delegate type in C# derives from **`System.MulticastDelegate`**.

**Code example:**
```csharp
Action<string> notify = SendEmail;   // first method
notify += SendSms;                   // add a second method
notify += WriteLog;                  // add a third method
notify("Order placed");              // calls SendEmail, SendSms, WriteLog in order
notify -= SendSms;                   // remove SendSms from the list
```

**Say this in the interview:**
> "A multicast delegate holds an invocation list of several methods and calls them all in order. I add with += and remove with -=. If it returns a value, only the last result is kept, and if one handler throws, the rest are skipped unless I loop through GetInvocationList myself."

### Q34. What is a Event?

**In simple words:** An **event** is a wrapper around a (multicast) delegate. It follows the **publisher-subscriber** model: only the class that declares the event can **raise** it; outside code can only **subscribe (`+=`)** or **unsubscribe (`-=`)**.

**Real-life example:** A fire alarm in a building. Only the alarm system can ring it. People can choose to listen (subscribe), but they cannot ring it themselves or remove other people from hearing it.

**How it works / key points:**
- It **encapsulates** (protects) the delegate, so subscribers cannot overwrite others with `=` or raise the event themselves.
- Standard signature: `void Handler(object? sender, TEventArgs e)`, using **`EventHandler`** / **`EventHandler<T>`**.
  - `sender` = who raised the event; `e` = the event data.
- Examples: button `Click`, `FileSystemWatcher.Changed`, `INotifyPropertyChanged.PropertyChanged`.

**Say this in the interview:**
> "An event is a wrapper over a multicast delegate for publisher-subscriber. Only the declaring class can raise it; outside code can only subscribe or unsubscribe. The standard pattern uses EventHandler of T with a sender and event args, like a button's Click event."

### Q35. How to create a event?

**In simple words:** Declare an **`event`** using a delegate type (best is **`EventHandler<T>`**). Raise it inside the class with **`?.Invoke`**. Subscribe from outside with **`+=`**.

**Real-life example:** An online shop (publisher) announces "Order placed!". The email team and the warehouse team (subscribers) each react in their own way.

**How it works / key points:**
- Step 1: create an **event data** class (inherits `EventArgs`).
- Step 2: the **publisher** declares the event and raises it.
- Step 3: the **subscriber** attaches a handler.
- Always **unsubscribe (`-=`)** from long-lived publishers to avoid **memory leaks** - the publisher keeps a reference to the subscriber, so the GC cannot free it.

**Code example:**
```csharp
// 1. Event data: what information is sent with the event
public class OrderEventArgs : EventArgs
{
    public int OrderId { get; init; }
}

// 2. Publisher: owns and raises the event
public class OrderService
{
    public event EventHandler<OrderEventArgs>? OrderPlaced;   // the event

    public void PlaceOrder(int id)
    {
        // ... save order
        OnOrderPlaced(new OrderEventArgs { OrderId = id });   // tell everyone
    }

    protected virtual void OnOrderPlaced(OrderEventArgs e)
        => OrderPlaced?.Invoke(this, e);     // ?. = only raise if someone subscribed (thread-safe null check)
}

// 3. Subscriber: reacts to the event
var svc = new OrderService();
svc.OrderPlaced += (s, e) => Console.WriteLine($"Email for order {e.OrderId}");
svc.PlaceOrder(101);                         // prints "Email for order 101"
```

**Say this in the interview:**
> "I create an EventArgs class for the data, declare 'public event EventHandler of T' in the publisher, and raise it with ?.Invoke from a protected virtual OnXxx method. Subscribers attach with +=. I always unsubscribe from long-lived publishers to avoid memory leaks."

**Common mistake / tip:** Forgetting `-=` is a classic memory-leak cause in .NET apps.

### Q36. Delegate vs Events.

**In simple words:** A **delegate** is a method pointer that **anyone** holding it can call or replace. An **event** is a **protected** delegate: outsiders can only subscribe/unsubscribe, and only the owning class can raise it.

**Real-life example:** A delegate is a phone number written on a public wall - anyone can call it or erase it. An event is a WhatsApp group where only the admin can post; members can only join or leave.

**How it works / key points:**

| | Delegate | Event |
|---|---|---|
| What it is | A type (method pointer) | A class member that wraps a delegate (`event` keyword) |
| Call it from outside the class | Yes | No - only the declaring class |
| Assign with `=` from outside | Yes (can wipe out other subscribers) | No - only `+=` / `-=` |
| Use case | Callbacks, passing methods as parameters, LINQ | Publisher-subscriber notifications |
| Use as a parameter / local variable | Yes | No (it is a class member) |
| Dependency | Stands alone | Built on top of delegates |

**Code example:**
```csharp
public class Publisher
{
    public Action? OnChangeDelegate;          // public delegate field - no protection
    public event Action? OnChangeEvent;       // event - protected
}

var p = new Publisher();
p.OnChangeDelegate = null;     // allowed - destroys all subscribers!
p.OnChangeDelegate?.Invoke();  // allowed - outsiders can raise it
p.OnChangeEvent = null;        // compile error - only += / -= allowed outside
p.OnChangeEvent();             // compile error - only Publisher can raise it
```

**Say this in the interview:**
> "A delegate is a type-safe function pointer that anyone holding it can invoke or reassign. An event is a restricted delegate member - outsiders can only subscribe and unsubscribe, and only the owning class can raise it. In one line: an event is an encapsulated delegate."

One-liner for interviews: **"An event is an encapsulated delegate."**

---

[<- Back to Module 2 - .NET / C#](README.md)
