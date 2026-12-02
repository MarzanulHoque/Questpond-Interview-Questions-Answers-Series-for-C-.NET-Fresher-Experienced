# Part 1 - Stack, Heap, Boxing, Unboxing, Array, ArrayList, Generics, Threading

[<- Module 2 - .NET / C#](README.md)

### Q1. Explain difference between .NET and C#?

**Answer:** **.NET** is the development **platform** - the runtime (CLR), the Base Class Library (BCL), the SDK and tooling. **C#** is a **programming language** whose compiler produces IL that runs on .NET.

| Aspect | .NET | C# |
|---|---|---|
| What it is | Platform / framework | Programming language |
| Contains | CLR, BCL, SDK, compilers, CLI tools | Syntax, keywords, language rules |
| Languages supported | C#, F#, VB.NET | C# only |
| Versions | .NET Framework 4.8, .NET 8, .NET 9 | C# 7 ... C# 12, C# 13 |
| Output | Executes IL through the CLR | Compiled by Roslyn into IL |

**Key point:** The default C# version is tied to the target framework - **.NET 8 uses C# 12**.

**Common mistake:** Using the two terms interchangeably. .NET is the platform; C# is one of several languages that target it.

### Q2. .NET Framework vs .NET Core vs .NET 5.0

**Answer:** **.NET Framework** is the original Windows-only implementation, now in maintenance mode (4.8.1 is the last version). **.NET Core** was the cross-platform, open-source rewrite. From **.NET 5**, the two lines were unified into a single product simply called **.NET**.

| Feature | .NET Framework | .NET Core (1.0-3.1) | .NET 5 / 6 / 7 / 8+ |
|---|---|---|---|
| Platforms | Windows only | Windows, Linux, macOS | Windows, Linux, macOS, mobile (MAUI), WASM |
| Open source | Partially | Fully | Fully |
| Status | Maintenance only | End of life | Active; even versions are **LTS** (6, 8, 10) |
| Deployment | Machine-wide, GAC | Side-by-side, self-contained | Side-by-side, self-contained, single-file, **Native AOT** |
| Web | ASP.NET WebForms, MVC 5, Web API 2 | ASP.NET Core | ASP.NET Core, Minimal APIs, Blazor |
| Performance | Good | Much faster | Fastest (Span, Dynamic PGO, AOT) |
| Containers / microservices | Heavy (Windows containers) | Good | Excellent |
| Not supported | - | WebForms, WCF server, Remoting, AppDomains | Same (CoreWCF is a community port) |

**Key points:**
- Version 4 was skipped (.NET Core 3.1 -> .NET 5) to avoid confusion with .NET Framework 4.x.
- New projects should target the current **LTS** release (.NET 8 or later); .NET Framework is for legacy applications only.

**In practice:** "We migrated our Web API from .NET Framework 4.7 to .NET 8 to run in Linux containers and gained significant throughput improvements."

### Q3. What is IL (Intermediate Language) code?

**Answer:** IL (also called **MSIL** or **CIL**) is the **CPU-independent, partially compiled code** produced by .NET language compilers. At runtime, the **JIT compiler** converts IL into native machine code for the actual processor.

**Key points:**
- IL is stored in **assemblies** (`.dll` / `.exe`) together with **metadata** (type information) and a **manifest** (assembly identity, version, references).
- IL is **stack-based**: operands are pushed onto an evaluation stack and consumed by instructions.

```csharp
int Add(int a, int b) => a + b;

// Generated IL:
// ldarg.1   // push a
// ldarg.2   // push b
// add       // pop both, push a + b
// ret       // return top of stack
```

**Follow-up to expect:** What is the JIT? Can you view IL? What is the benefit of IL?

### Q4. What is the use of JIT (Just-in-time compiler)?

**Answer:** The JIT compiler converts IL into **native machine code at runtime**, method by method, the first time each method is called, and caches the result for subsequent calls.

**Why it matters:** It can generate code optimised for the actual CPU (for example, using AVX instructions where available).

**How modern .NET does it:**
- **Tiered compilation** - methods are first compiled quickly at **Tier 0** (minimal optimisation); frequently called ("hot") methods are recompiled at **Tier 1** with full optimisation.
- **Dynamic PGO** (Profile-Guided Optimisation) - enabled by default in .NET 8; optimises based on real runtime behavior.

**Alternatives to JIT:**
- **ReadyToRun** - precompiled code that the JIT can still re-optimise; improves startup.
- **Native AOT** - compiled entirely ahead of time; no JIT, faster startup and lower memory, with some limitations (e.g. restricted reflection).

**Classic answer:** Three JIT types - **Normal JIT**, **Econo JIT** (obsolete) and **Pre-JIT** (NGen). Mention these, then add tiered compilation to show current knowledge.

### Q5. Is it possible to view IL code?

**Answer:** Yes. IL can be inspected with disassembler and decompiler tools.

**Tools:**
- **ILDASM** - `ildasm MyApp.dll` (Visual Studio Developer Command Prompt).
- **ILSpy** and **JetBrains dotPeek** - also decompile IL back into readable C#.
- **SharpLab.io** - shows IL and JIT assembly for a code snippet in the browser.

**Key point:** Because IL decompiles easily, commercial products use **obfuscators** to protect intellectual property.

### Q6. What is the benefit of compiling into IL code?

**Answer:** IL allows code to be **compiled once and run on any platform** with a .NET runtime, and enables **language interoperability**.

**Benefits:**
- **Portability** - the same assembly runs on x64 or ARM64, Windows or Linux.
- **Language interoperability** - C#, VB.NET and F# compile to the same IL and can call each other.
- **Runtime optimisation** - the JIT targets the actual hardware.
- **Safety and verification** - metadata lets the CLR verify type safety and manage memory.
- **Reflection** - rich metadata enables reflection, serialization, dependency injection and ORMs.

### Q7. Does .NET support multiple programming languages?

**Answer:** Yes. Any language whose compiler emits IL and follows the **Common Language Specification (CLS)** can run on .NET. Microsoft supports **C#, F# and VB.NET**; others such as PowerShell and IronPython also exist.

**Key points:**
- All languages share the **CLR**, the **CTS** and the **BCL**, so a class written in VB.NET can be consumed or inherited in C#.
- A single project uses one language, but a solution can contain projects in different languages.

### Q8. What is CLR (Common Language Runtime)?

**Answer:** The CLR is the **execution engine of .NET**. It loads assemblies and provides the runtime services that managed code depends on.

**Responsibilities:**
- **JIT compilation** of IL to native code.
- **Memory management** through the garbage collector.
- **Type safety** and code verification.
- **Exception handling**.
- **Thread management**.
- **Assembly loading**, security and **interop** with unmanaged code.

**Note:** In .NET Core and .NET 5+, the runtime implementation is called **CoreCLR**.

### Q9. What is managed and unmanaged code?

**Answer:** **Managed code** runs under the control of the CLR, which provides garbage collection, type safety and exception handling. **Unmanaged code** runs directly on the operating system, and the developer is responsible for releasing its memory and resources.

| Managed | Unmanaged |
|---|---|
| C#, VB.NET, F# compiled to IL | C/C++, COM components, Win32 APIs |
| Memory released by the GC | Developer releases memory (`free`, `delete`, `CloseHandle`) |
| Type-safe and verified | No runtime safety net |
| Executed via CLR and JIT | Already native machine code |

**Interop mechanisms:** **P/Invoke** (`[DllImport]`, or source-generated `[LibraryImport]` in .NET 7+) and **COM interop**.

**Note:** C# code in an `unsafe` block is still managed code, but it is **not verifiable** by the CLR.

### Q10. Explain the importance of Garbage collector?

**Answer:** The garbage collector **automatically reclaims heap memory** used by objects that are no longer reachable. This removes manual memory management and prevents memory leaks from forgotten frees and crashes from dangling pointers.

**How it works:**
- **Mark** - starting from **roots** (static fields, local variables, CPU registers), the GC marks every reachable object.
- **Sweep / compact** - unreachable objects are reclaimed and surviving objects are compacted to reduce fragmentation.
- **Generations** - **Gen 0** (short-lived, collected most often), **Gen 1** (buffer), **Gen 2** (long-lived). Most objects die young, so Gen 0 collections are cheap.
- **Large Object Heap (LOH)** - objects of 85,000 bytes or more; collected with Gen 2. .NET 5+ also has a **Pinned Object Heap**.
- **Modes** - Workstation vs Server GC, and background (concurrent) GC.

**Best practice:** Avoid calling `GC.Collect()` manually; the GC is self-tuning and runs based on allocation pressure, not on a fixed schedule.

**Follow-up to expect:** Can the GC clean unmanaged resources? What are generations? What is the Dispose pattern?

### Q11. Can garbage collector claim unmanaged objects?

**Answer:** No. The GC only reclaims **managed memory**. Unmanaged resources - file handles, database connections, sockets, native memory - must be released explicitly by implementing **`IDisposable`** and calling `Dispose()`, ideally through a **`using`** statement. A **finalizer** acts only as a safety net.

**How:**

```csharp
using var conn = new SqlConnection(connectionString);   // Dispose() called at end of scope
conn.Open();

public sealed class NativeBuffer : IDisposable
{
    private IntPtr _ptr = Marshal.AllocHGlobal(1024);    // unmanaged memory

    public void Dispose()
    {
        if (_ptr != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_ptr);
            _ptr = IntPtr.Zero;
        }
        GC.SuppressFinalize(this);                       // finalizer no longer needed
    }

    ~NativeBuffer() => Dispose();                        // safety net if Dispose is not called
}
```

**Key points:**
- The GC collects the managed **wrapper** object, but the native resource is only freed if `Dispose` or a finalizer releases it.
- Prefer **`SafeHandle`** over writing finalizers manually.
- Finalizers delay collection (the object survives at least one extra GC), so call `GC.SuppressFinalize` in `Dispose`.

### Q12. What is the importance of CTS?

**Answer:** The **Common Type System (CTS)** defines how types are declared, used and managed in the runtime, so that types from different .NET languages are compatible. For example, C# `int` and VB.NET `Integer` both map to **`System.Int32`**.

**Key points:**
- Defines value types and reference types, classes, interfaces, structs, enums and delegates.
- Enables cross-language method calls and inheritance.

| C# | VB.NET | CTS type |
|---|---|---|
| `int` | `Integer` | `System.Int32` |
| `string` | `String` | `System.String` |
| `bool` | `Boolean` | `System.Boolean` |

### Q13. Explain CLS?

**Answer:** The **Common Language Specification (CLS)** is a **subset of the CTS** - a set of rules that a library's **public API** must follow so that it can be consumed by every .NET language.

**Example rules:**
- Do not expose **unsigned types** (such as `uint`) publicly.
- Do not have public members that differ only by case (`Name` and `name`), because VB.NET is case-insensitive.

```csharp
[assembly: CLSCompliant(true)]   // compiler warns on CLS violations

public class Calc
{
    public uint Add(uint a, uint b) => a + b;   // warning: uint is not CLS-compliant
}
```

**Common mistake:** Confusing the two - **CTS** is the full type system; **CLS** is the common subset for cross-language compatibility.

### Q14. Difference between Stack vs Heap?

**Answer:** The **stack** stores method execution data - local variables, parameters and return addresses - and is released automatically in **LIFO** order when a method returns. The **heap** stores objects (reference-type instances) and is managed by the **garbage collector**.

| Aspect | Stack | Heap |
|---|---|---|
| Stores | Value-type locals, parameters, references | Reference-type objects, boxed values, arrays, strings |
| Allocation | Very fast (move the stack pointer) | Slower (allocation plus GC tracking) |
| Deallocation | Automatic on method exit | Garbage collector |
| Lifetime | Duration of the method call | Until no longer referenced |
| Size | Small (about 1 MB per thread by default) | Large |
| Threads | One stack per thread | Shared across threads |

```csharp
void Demo()
{
    int x = 10;              // x on the stack
    var p = new Person();    // reference p on the stack, Person object on the heap
}                            // frame removed; Person becomes eligible for GC
```

**Important nuance:** "Value types always live on the stack" is a **myth**. A value type lives on the heap when it is a field of a class, an array element, a captured variable in a lambda, or a local in an async or iterator method. A **`ref struct`** such as `Span<T>` is guaranteed to stay on the stack.

**Follow-up to expect:** Value vs reference types; boxing; where structs are allocated.

### Q15. What are Value types & Reference types?

**Answer:** A **value type** contains its data directly; assignment copies the data. A **reference type** contains a reference to an object on the heap; assignment copies the reference, so both variables point to the **same object**.

| Value types | Reference types |
|---|---|
| `int`, `double`, `bool`, `char`, `decimal`, `DateTime`, `enum`, `struct`, `ValueTuple` | `class`, `string`, `object`, arrays, `interface`, `delegate`, `record` (class) |
| Derive from `System.ValueType` | Derive from `System.Object` |
| Not nullable unless `Nullable<T>` (`int?`) | Nullable |
| Copy duplicates the data | Copy duplicates the reference |

```csharp
int a = 5;
int b = a;       // independent copy
b = 10;          // a is still 5

var p1 = new Person { Name = "A" };
var p2 = p1;     // same object
p2.Name = "B";   // p1.Name is also "B"
```

**Key point:** `string` is a reference type but **immutable**, so it behaves like a value type in practice.

### Q16. Explain boxing and unboxing?

**Answer:** **Boxing** converts a value type to `object` (or to an interface it implements) by **copying the value into a new object on the heap**. **Unboxing** extracts the value back with an **explicit cast**.

```csharp
int i = 42;
object o = i;        // boxing - implicit, allocates on the heap
int j = (int)o;      // unboxing - explicit cast

long l = (long)o;    // InvalidCastException: must unbox to the exact type (int)
```

**Key points:**
- Boxing is **implicit**; unboxing is **explicit** and must target the **exact** original type.
- Common hidden boxing: `ArrayList.Add(int)`, passing a value type to an `object` parameter, and calling interface methods on a struct through the interface.

### Q17. What is consequence of boxing and unboxing?

**Answer:** Boxing and unboxing **degrade performance and reduce type safety**. Boxing allocates a heap object and copies data, increasing GC pressure; unboxing performs a type check and a copy, and can throw `InvalidCastException` at runtime.

**Consequences:**
- Extra heap allocations and more frequent **Gen 0** collections.
- Measurable slowdown in tight loops compared with direct value access.
- Type errors surface at **runtime** rather than compile time.

**How to avoid it:**
- Use **generic collections** (`List<int>` instead of `ArrayList`).
- Use generic interfaces such as `IEquatable<T>` and `IComparable<T>` on structs.
- C# 10+ interpolated string handlers avoid boxing during string formatting.

### Q18. Explain casting, implicit casting and explicit casting?

**Answer:** **Casting** converts a value from one type to another. **Implicit casting** is performed automatically when the conversion is safe and no data can be lost. **Explicit casting** requires a cast operator because data may be lost or the conversion may fail.

- **Widening** (smaller to larger type, derived to base) - implicit.
- **Narrowing** (larger to smaller type, base to derived) - explicit.

```csharp
// Implicit
int i = 100;
long l = i;
double d = i;
Animal a = new Dog();          // derived -> base

// Explicit
double price = 9.99;
int n = (int)price;            // 9 - fraction truncated
Dog dog = (Dog)a;              // throws InvalidCastException if a is not a Dog

// Safer alternatives
if (a is Dog d2) { /* d2 assigned only if a is a Dog */ }
Dog? maybe = a as Dog;         // null instead of an exception
int parsed = int.Parse("42");
```

**Best practice:** For reference types, prefer `is` pattern matching or `as` over a direct cast; for strings, use `TryParse`.

### Q19. What can happen during explicit casting?

**Answer:** Explicit casting can cause **data loss** (truncation or loss of precision), **silent overflow**, or **exceptions** (`InvalidCastException`, `OverflowException`).

```csharp
double d = 3.99;    int a = (int)d;        // 3 - fraction lost
int big = 300;      byte b = (byte)big;    // 44 - silent overflow (wraps around)
checked { byte c = (byte)big; }            // OverflowException
object o = "hello"; int x = (int)o;        // InvalidCastException
long l = long.MaxValue; float f = l;       // precision loss
```

**Mitigation:**
- Use a **`checked`** context (or the `<CheckForOverflowUnderflow>` project setting) to detect overflow.
- Use **`is` / `as`** for reference conversions.
- Use **`TryParse`** for string conversions.

### Q20. Differentiate between Array and ArrayList?

**Answer:** An **array** is fixed in size and strongly typed. An **`ArrayList`** grows dynamically but stores elements as `object`, so it is not type-safe and boxes value types.

| Aspect | Array | ArrayList |
|---|---|---|
| Size | Fixed at creation | Grows automatically |
| Type safety | Strongly typed (`int[]`) | Stores `object` |
| Boxing | None for value types | Boxes value types |
| Namespace | `System.Array` | `System.Collections` |
| Performance | Faster | Slower (boxing and casting) |
| Dimensions | Multi-dimensional supported | Single dimension only |

```csharp
int[] arr = { 1, 2, 3 };                            // fixed size, ints only
ArrayList list = new ArrayList { 1, "two", 3.0 };   // mixed types
int first = (int)list[0];                           // cast (unbox) required
```

**Modern practice:** `ArrayList` is legacy. Use **`List<T>`**, which grows dynamically and is strongly typed.

### Q21. Whose performance is better array or arraylist?

**Answer:** The **array** performs better. It is strongly typed, stores values contiguously, and requires no boxing, unboxing or casting. `ArrayList` incurs boxing for value types and a cast on every read.

**Key points:**
- **`List<T>`** gives near-array performance with automatic resizing (it wraps an internal array).
- For performance-critical code: arrays, **`Span<T>`** (a view over contiguous memory without copying) and **`ArrayPool<T>`** (array reuse to reduce allocations).

### Q22. What are generic collections?

**Answer:** Generic collections (`System.Collections.Generic`) are collections parameterised by element type, such as `List<int>`. They provide **compile-time type safety** and **avoid boxing**.

| Non-generic (legacy) | Generic |
|---|---|
| `ArrayList` | `List<T>` |
| `Hashtable` | `Dictionary<TKey, TValue>` |
| `Queue` / `Stack` | `Queue<T>` / `Stack<T>` |
| `SortedList` | `SortedList<TKey, TValue>` / `SortedDictionary<TKey, TValue>` |
| - | `HashSet<T>`, `LinkedList<T>` |

```csharp
var ages = new Dictionary<string, int> { ["Shiv"] = 40 };
List<int> numbers = [1, 2, 3];     // C# 12 collection expression
numbers.Add("four");               // compile-time error
```

**Related namespaces:**
- `System.Collections.Concurrent` - thread-safe collections (`ConcurrentDictionary`, `ConcurrentQueue`).
- `System.Collections.Immutable` - immutable collections.
- `System.Collections.Frozen` - `FrozenDictionary` / `FrozenSet` (.NET 8) for read-heavy lookups.

### Q23. What are threads (Multithreading)?

**Answer:** A **thread** is the smallest unit of execution within a **process**. **Multithreading** runs multiple threads concurrently so that work can proceed in parallel and the application remains responsive during long-running operations.

```csharp
var t1 = new Thread(() => Console.WriteLine("Work 1"));
var t2 = new Thread(() => Console.WriteLine("Work 2"));
t1.Start(); t2.Start();
t1.Join();  t2.Join();       // wait for both threads to complete
```

**Key points:**
- **Foreground vs background threads** - the process waits for foreground threads; background threads (`IsBackground = true`) are terminated when the process exits.
- **Synchronisation** is required for shared data: `lock`, `Monitor`, `SemaphoreSlim`, `Interlocked`, and `System.Threading.Lock` (.NET 9).

**Risks:**
- **Race condition** - concurrent access to shared state produces incorrect results.
- **Deadlock** - threads wait on each other indefinitely.
- **Thread-pool starvation** - blocking calls exhaust available threads.

**Follow-up to expect:** Thread vs Task (TPL); async/await.

### Q24. How are threads different from TPL?

**Answer:** A **`Thread`** is a low-level wrapper over an OS thread that you create and manage yourself. The **Task Parallel Library (TPL)** provides a higher-level abstraction - **`Task`** and **`Parallel`** - that runs work on the **thread pool** and adds return values, continuations, cancellation, exception propagation and async/await support.

| Aspect | Thread | TPL (Task) |
|---|---|---|
| Abstraction | Low-level, one OS thread each | High-level unit of work |
| Thread pool | No - creates a new thread | Yes - reuses pool threads |
| Return value | Not directly | `Task<T>` |
| Exceptions | Unhandled exception terminates the process | Captured; rethrown on `await` or as `AggregateException` |
| Cancellation | Manual | `CancellationToken` |
| Continuations | Manual | `await`, `ContinueWith`, `WhenAll` |
| Multi-core | Manual partitioning | `Parallel.For`, PLINQ |

```csharp
int result = await Task.Run(() => Compute());       // run on a pool thread
Parallel.For(0, 100, i => Process(i));              // CPU-bound work across cores
await Task.WhenAll(DownloadA(), DownloadB());       // concurrent I/O
```

**In practice:** "In modern code I use `Task` and async/await rather than creating threads directly; I only use a dedicated `Thread` for long-running work that must not occupy a pool thread."

### Q25. How do we handle exceptions in C# (try/catch)?

**Answer:** Place code that may fail in a **`try`** block, handle specific exceptions in one or more **`catch`** blocks ordered from most specific to most general, and put cleanup code in **`finally`**.

```csharp
try
{
    int r = 10 / divisor;
    File.ReadAllText(path);
}
catch (DivideByZeroException ex)                    // most specific first
{
    logger.LogWarning(ex, "Divisor was zero");
}
catch (IOException ex) when (ex.HResult == 32)      // exception filter (C# 6)
{
    // file locked by another process
}
catch (Exception ex)                                // most general last
{
    logger.LogError(ex, "Unexpected error");
    throw;                                          // rethrow, preserving the stack trace
}
finally
{
    // always executes - cleanup
}
```

**Best practices:**
- Catch only exceptions you can handle; never swallow exceptions silently.
- Use **`throw;`**, not `throw ex;` - the latter resets the stack trace.
- Use exception filters (`when`) for conditional handling.
- In ASP.NET Core, use centralised handling: `UseExceptionHandler` or `IExceptionHandler` (.NET 8) returning `ProblemDetails`.

### Q26. What is the need of finally?

**Answer:** The **`finally`** block **always executes** - whether the `try` block completes normally, throws an exception, or returns early - so it is used to release resources such as files, connections and locks.

```csharp
var file = File.OpenRead(path);
try
{
    return ReadData(file);   // even with an early return...
}
finally
{
    file.Dispose();          // ...this still runs
}
```

**Key points:**
- The **`using`** statement and **`lock`** keyword are compiled into `try/finally`.
- `finally` does **not** run if the process is terminated, `Environment.FailFast` is called, or a `StackOverflowException` occurs.

### Q27. Why do we need the out keyword?

**Answer:** The **`out`** keyword lets a method **return additional values through parameters**. The method **must assign** every `out` parameter before returning; the caller does not need to initialise it.

```csharp
if (int.TryParse("123", out int number))   // inline out variable (C# 7)
    Console.WriteLine(number);

void GetMinMax(int[] values, out int min, out int max)
{
    min = values.Min();
    max = values.Max();
}
```

| `ref` | `out` | `in` |
|---|---|---|
| Caller must initialise | Caller need not initialise | Caller must initialise |
| Method may read and modify | Method **must** assign | Read-only, passed by reference for performance |

**Modern alternative:** For multiple return values, **tuples** are often clearer: `(int Min, int Max) GetMinMax(int[] values)`.

### Q28. What is the need of Delegates?

**Answer:** A **delegate** is a **type-safe reference to a method**. It allows methods to be passed as parameters and invoked later, which enables **callbacks**, **events** and pluggable behavior.

```csharp
public delegate void Notify(string message);

void Process(Notify callback)
{
    // ... work ...
    callback("Done");
}

Process(msg => Console.WriteLine(msg));
```

**Uses:**
- Callbacks on completion of work.
- The foundation of **events**.
- **LINQ and lambdas** - `Func<T, TResult>`, `Action<T>`, `Predicate<T>`.
- **Decoupling** the code that performs work from the code that reacts to it.

**Follow-up to expect:** Multicast delegates; delegate vs event (Part 2).

### Q29. What are events?

**Answer:** An **event** is an **encapsulated delegate** that implements the **publisher-subscriber** pattern. The publisher raises the event; subscribers can only **attach (`+=`)** or **detach (`-=`)** handlers - they cannot invoke the event or replace other subscribers.

```csharp
public class Button
{
    public event EventHandler? Clicked;
    public void Click() => Clicked?.Invoke(this, EventArgs.Empty);   // only the owner can raise it
}

button.Clicked += (sender, e) => Console.WriteLine("Clicked!");
```

**Key point:** Events are safer than public delegate fields because external code cannot reset the invocation list or raise the event. See Q34-Q36 for details.

### Q30. What's the difference between Abstract class and interface?

**Answer:** An **abstract class** is a partially implemented base class that can share code and state with derived classes; a class can inherit only **one**. An **interface** is a **contract** of capabilities; a class can implement **many**.

| Aspect | Abstract class | Interface |
|---|---|---|
| Inheritance | Single | Multiple |
| Instance fields / state | Yes | No (static members allowed since C# 8) |
| Constructors | Yes | No |
| Implementation | Abstract and concrete members | Classic: none; C# 8+: default, private and static members |
| Access modifiers | Any | Public by default; C# 8+ allows others |
| Purpose | Shared code for a family of related classes ("is-a") | Contract across unrelated classes ("can-do") |
| Adding a member later | Add a concrete method - non-breaking | Breaking unless a default implementation is provided |

**When to use:** An abstract class when related classes share state and behavior; an interface when unrelated classes need a common capability, or when multiple inheritance of type is required. See Q63 for the full comparison.

---

[<- Back to Module 2 - .NET / C#](README.md)
