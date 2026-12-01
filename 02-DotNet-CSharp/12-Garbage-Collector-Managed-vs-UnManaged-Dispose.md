# Part 12 - Garbage Collector, Managed vs UnManaged, Dispose Pattern, Memory Leaks, Weak vs Strong References

[<- Module 2 - .NET / C#](README.md)

### Q127. Explain Garbage collector (GC)?

The GC is the CLR's automatic memory manager. It allocates objects on the managed heap and **reclaims memory of objects that are no longer reachable** by the application, so developers do not free memory manually.

- Prevents classic bugs: memory leaks from forgetting `free`, dangling pointers, double free.
- Works in phases: **mark** (find live objects from roots), **sweep/plan** (find dead space), **compact** (move live objects together and update references; the LOH is not compacted by default).
- Generational (Gen0, Gen1, Gen2) for performance (Q133).
- Modes: Workstation vs Server GC, Concurrent/Background GC, and in .NET 8 the DATAS mode for Server GC (dynamic heap count). Configured in the project file or `runtimeconfig.json`.
- It only manages **managed memory**, not unmanaged resources (files, sockets, DB connections); those need `Dispose`.

### Q128. How does Garbage collector know when to clean the objects?

Two questions in one:

**When does a GC run?**
- When the Gen0 allocation budget is exceeded (most common trigger).
- When the OS signals low physical memory.
- When `GC.Collect()` is called explicitly.

**Which objects does it clean?**
- It starts from **roots**: static fields, local variables and parameters on each thread's stack, CPU registers, GC handles (including pinned handles), and the finalization queue.
- It walks the object graph from roots and marks every reachable object as live.
- Anything not marked is **unreachable** and its memory is reclaimed (objects with finalizers are first moved to the f-reachable queue, Q137).
- It does not use reference counting, so circular references are not a problem: two objects referencing each other but unreachable from any root are collected.

### Q129. Is there a way we can see this Heap memory?

Yes, with diagnostic tools:

- **Visual Studio Diagnostic Tools** (memory usage, take heap snapshots and compare them) and the Performance Profiler (.NET Object Allocation tool).
- **dotnet-counters** (live GC heap size, gen counts, allocation rate), **dotnet-gcdump** (heap snapshot), **dotnet-dump** with SOS commands (`dumpheap -stat`, `gcroot`).
- **PerfView**, **JetBrains dotMemory**, **ANTS Memory Profiler**, **WinDbg + SOS**.
- In code: `GC.GetTotalMemory()`, `GC.GetGCMemoryInfo()`, `GC.CollectionCount(gen)`.
- Windows Performance Monitor / Task Manager (process level only, not object level).

### Q130. Does Garbage collector clean primitive types?

Not directly. Primitives that are **locals on the stack** are removed automatically when the method returns; the GC has nothing to do with them. Primitives that live **on the heap** (fields of an object, boxed values, array elements) are reclaimed by the GC together with the object that contains them. The GC collects objects, not individual primitives.

### Q131. Managed vs UnManaged code/objects/resources?

**Managed code** runs under the CLR, which provides GC, type safety, JIT and exception handling. **Unmanaged code** runs directly on the OS outside the CLR's control (C/C++ DLLs, COM, Win32 API).

| | Managed | Unmanaged |
|---|---|---|
| Runs under | CLR | OS directly |
| Memory | Freed by GC | Must be freed manually |
| Compiled to | IL, then JIT/AOT to native | Native machine code |
| Type safety / bounds checks | Yes | No |
| Examples | C#, VB.NET, F# objects | C++ DLLs, COM objects, Win32 API |
| Example resources | `List<T>`, `string`, POCOs | File handles, DB connections, sockets, window handles (HWND), GDI objects, native memory from `Marshal.AllocHGlobal` |

A managed object can **wrap** an unmanaged resource (`FileStream`, `SqlConnection`); the wrapper is managed, but the OS handle inside it is not, which is why such classes implement `IDisposable`. Interop is done through P/Invoke (`DllImport`/`LibraryImport`) and COM interop.

### Q132. Can garbage collector clean unmanaged code?

No. The GC only reclaims **managed memory**. It does not know how to close a file handle, release a DB connection or free native memory. It can free the managed wrapper object, but the unmanaged resource must be released by your code: through `Dispose()` (deterministic, preferred) or a finalizer / `SafeHandle` (safety net when the GC eventually collects the wrapper).

### Q133. Explain Generations?

The managed heap is divided into **generations** based on object age. New objects go to Gen0; objects that survive a collection are promoted to the next generation. This rests on the **generational hypothesis**: most objects die young, and old objects tend to live long.

- **Gen0**: newly allocated, short-lived objects. Collected most often, very fast.
- **Gen1**: survived one GC. Acts as a buffer between short- and long-lived objects.
- **Gen2**: survived two or more GCs. Long-lived objects (caches, singletons, static data). Collected rarely; a Gen2 GC is a **full GC** (also collects Gen0 and Gen1 and the LOH).
- **LOH** (Large Object Heap, objects of 85,000 bytes or more): logically part of Gen2, not compacted by default (can be with `GCSettings.LargeObjectHeapCompactionMode`).
- **POH** (Pinned Object Heap, .NET 5+): for objects that will be pinned.

### Q134. What is GC0, GC1, and GC2?

See Q133. In short:

| Generation | Contains | Collection frequency | Cost |
|---|---|---|---|
| Gen0 (GC0) | New objects | Very frequent | Cheapest |
| Gen1 (GC1) | Survived one GC; buffer | Less frequent | Cheap |
| Gen2 (GC2) | Long-lived objects (+ LOH) | Rare | Most expensive (full GC) |

Collecting generation N also collects all younger generations.

### Q135. Why do we need Generations?

**Performance.** Scanning and compacting the whole heap on every collection would be slow. Since most objects die young, the GC can collect only Gen0 (a small region) most of the time, reclaim most garbage quickly, and leave long-lived objects in Gen2 untouched until a full GC is needed. This gives short pause times and good cache locality.

### Q136. Which is the best place to clean unmanaged objects?

The **`Dispose()` method** (implementing `IDisposable`), called deterministically by the consumer via `using`. Use a **finalizer (destructor) only as a safety net**, in case the consumer forgets to call `Dispose`, and preferably wrap raw handles in a `SafeHandle` so you do not need your own finalizer at all. The combination is the Dispose Pattern (Q139).

### Q137. How does GC behave when we have a destructor?

Objects with a destructor (finalizer) are **more expensive and live longer**:

1. On allocation, the object is registered in the **finalization queue**.
2. When it becomes unreachable, the GC cannot reclaim it immediately. It moves the reference to the **f-reachable (freachable) queue**, which makes the object (and everything it references) reachable again, so it is **promoted to the next generation**.
3. A dedicated **finalizer thread** later runs `Finalize()` for objects in that queue.
4. Only at a **later GC** of that (older) generation is the memory actually reclaimed.

So the object survives at least one extra collection, often ends up in Gen1/Gen2, and finalizers run on another thread in no guaranteed order or time. (In .NET Core / .NET 5+, finalizers are not run on process exit.) That is why `Dispose` calls `GC.SuppressFinalize(this)`: to take the object off the finalization queue.

### Q138. What do you think about empty destructor?

It is **harmful** and should be removed. An empty destructor gives no benefit but still puts every instance in the finalization queue, forces it to survive an extra GC and get promoted (Q137), and adds work for the finalizer thread. Code analysis rule CA1821 flags it. Write a finalizer only when the class directly owns an unmanaged resource.

### Q139. Explain the Dispose Pattern?

The Dispose Pattern is the standard way to release both managed and unmanaged resources **deterministically via `Dispose()`**, with a **finalizer as a fallback**, while avoiding double cleanup.

Key parts:
- `public void Dispose()` calls `Dispose(true)` then `GC.SuppressFinalize(this)`.
- `protected virtual void Dispose(bool disposing)` does the real work. When `disposing` is `true` (called from `Dispose`), clean managed and unmanaged resources. When `false` (called from the finalizer), clean **only unmanaged** ones, because other managed objects may already be finalized.
- A `_disposed` flag makes it idempotent; public methods throw `ObjectDisposedException` after disposal.
- A finalizer `~Class()` calls `Dispose(false)`; add it only if the class directly owns unmanaged resources.
- Derived classes override `Dispose(bool)` and call `base.Dispose(disposing)`.

```csharp
public class ReportWriter : IDisposable
{
    private FileStream? _stream = new("report.txt", FileMode.Create); // managed wrapper
    private IntPtr _nativeBuffer = Marshal.AllocHGlobal(1024);        // raw unmanaged
    private bool _disposed;

    public void Write(byte[] data)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);   // .NET 7+
        _stream!.Write(data);
    }

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);       // no need for the finalizer now
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;
        if (disposing)
        {
            _stream?.Dispose();          // managed resources: only when called from Dispose()
            _stream = null;
        }
        if (_nativeBuffer != IntPtr.Zero) // unmanaged resources: always
        {
            Marshal.FreeHGlobal(_nativeBuffer);
            _nativeBuffer = IntPtr.Zero;
        }
        _disposed = true;
    }

    ~ReportWriter() => Dispose(disposing: false);   // safety net
}
```

Modern notes:
- If the class only holds other `IDisposable` objects (no raw handles), a simple `sealed` class with `Dispose()` and no finalizer is enough.
- Prefer `SafeHandle` subclasses over raw `IntPtr` + finalizer.
- For async cleanup implement `IAsyncDisposable` (`DisposeAsync`) and use `await using`.

### Q140. Finalize vs Destructor?

In C# they are **the same thing**. You cannot override `Object.Finalize()` directly in C#; you write a destructor `~ClassName()`, and the compiler turns it into a `protected override void Finalize()` wrapped in `try { ... } finally { base.Finalize(); }`. So the destructor is C# syntax for the finalizer, which also guarantees the base finalizer is called.

| | Destructor `~Customer()` | `Finalize()` |
|---|---|---|
| What | C# syntax | The CLR method on `System.Object` |
| Can you write it in C#? | Yes | No (CS0249: use destructor syntax) |
| Called by | GC finalizer thread | GC finalizer thread |
| Relation | Compiled into `Finalize()` override with base call | Is the result |

Compared to `Dispose`: destructor/finalize is non-deterministic and called by the GC; `Dispose` is deterministic and called by your code.

### Q141. What is the use of using keyword?

`using` has several meanings in C#:

1. **using statement / declaration**: guarantees `Dispose()` is called when the scope ends, even if an exception is thrown. It compiles to `try/finally`.
2. **using directive**: imports a namespace (`using System.Text;`), plus `using static`, aliases (`using Json = System.Text.Json;`), `global using` (C# 10), and alias any type (C# 12: `using Point = (int X, int Y);`).

```csharp
// Classic using statement
using (var con = new SqlConnection(cs))
{
    con.Open();
}   // con.Dispose() called here

// C# 8 using declaration: disposed at end of enclosing scope
using var file = File.OpenRead("a.txt");

// Async disposal
await using var stream = new FileStream("a.txt", FileMode.Open);

// What the compiler generates for the classic form
var c = new SqlConnection(cs);
try { c.Open(); }
finally { c?.Dispose(); }
```

### Q142. Can you force Garbage collector?

Yes, with `GC.Collect()` (optionally `GC.Collect(generation, GCCollectionMode.Forced, blocking, compacting)`). Usually followed by `GC.WaitForPendingFinalizers()` and a second `GC.Collect()` if you need finalized objects reclaimed as well. `GC.Collect` is a request the runtime honors when called in forced mode; `GCCollectionMode.Optimized` lets the GC decide whether it is worth it.

```csharp
GC.Collect();
GC.WaitForPendingFinalizers();
GC.Collect();
```

### Q143. Is it a good practice to force GC?

**No, in general.** The GC self-tunes based on allocation patterns; forcing it:
- Causes a full, blocking, expensive Gen2 collection and pauses all threads.
- Promotes surviving objects to older generations so they live longer, which can increase memory use.
- Hides the real issue (a leak or too many allocations).

Acceptable rare cases: after a one-time large operation when the app goes idle (e.g. after loading a big file at startup), in tests and benchmarks to get a clean baseline, or memory-leak tests (to check that an object is collected via `WeakReference`).

### Q144. How can we detect a memory issues?

Watch the process over time and look for memory that keeps growing and never comes back down:

- **Task Manager / Resource Monitor**: private bytes / working set growing steadily.
- **Performance Monitor (perfmon)** or **dotnet-counters monitor**: GC heap size, Gen0/1/2 counts, `% time in GC`, LOH size, allocation rate. Managed heap growing means a managed leak; private bytes growing while the managed heap stays flat means a native/unmanaged leak.
- **Visual Studio Diagnostic Tools** during debugging: memory graph and snapshots.
- APM tools in production-like environments: Application Insights, Prometheus/Grafana via OpenTelemetry runtime metrics.
- Symptoms: `OutOfMemoryException`, slowing app, high GC time, frequent Gen2 collections.

### Q145. How can we know the exact source of memory issues?

Use a **memory profiler and compare heap snapshots**:

1. Take a snapshot (Visual Studio Diagnostic Tools, dotMemory, ANTS, PerfView, or `dotnet-gcdump collect`).
2. Run the suspicious scenario several times.
3. Take another snapshot and **diff**: look at which types grew in count/size.
4. Inspect the **retention path / GC roots** of those objects (`gcroot` in SOS, "Paths to root" in Visual Studio) to see who is holding them: a static list, an event handler, a cache, a timer.
5. For production-like issues, capture a dump with `dotnet-dump collect` and analyze with `dotnet-dump analyze` (`dumpheap -stat`, `gcroot <addr>`) or WinDbg + SOS.

### Q146. What is a memory leak?

A memory leak is memory that the application **no longer needs but which is never released**, so usage keeps growing until performance degrades or the app crashes with `OutOfMemoryException`. In .NET, it usually means objects are still **reachable** (something holds a reference), so the GC cannot collect them, or unmanaged memory is never freed.

### Q147. Can .NET Application have memory leak as we have GC?

Yes. The GC frees only **unreachable** objects; if your code accidentally keeps a reference, the object is "live" forever. Common causes:

- **Event handlers not unsubscribed**: the publisher (long-lived) holds the subscriber through the delegate.
- **Static fields / static collections and caches** that only grow (unbounded `Dictionary` cache; use `MemoryCache` with expiration).
- **Undisposed `IDisposable` / unmanaged resources**: handles, native memory, GDI objects, `HttpClient` created per call (socket exhaustion).
- **Timers** not stopped/disposed, which keep their callbacks' targets alive.
- **Closures / lambdas** capturing large objects; long-lived `Task`s.
- **Captive dependencies** in DI (scoped/transient disposables resolved from the root container live forever).
- **Large Object Heap fragmentation** (not a leak strictly, but similar symptoms).
- `ThreadLocal`, pinned objects, WPF bindings on non-`INotifyPropertyChanged` objects.

```csharp
public class Publisher { public static event EventHandler? Tick; }  // static = lives forever
public class Screen
{
    public Screen() => Publisher.Tick += OnTick;     // leak: Screen never collected
    void OnTick(object? s, EventArgs e) { }
    public void Close() => Publisher.Tick -= OnTick; // fix: unsubscribe
}
```

### Q148. How to detect memory leaks in .NET applications?

Combine Q144 and Q145:

1. **Confirm the leak**: run a repeated scenario and watch memory with dotnet-counters, perfmon or VS Diagnostic Tools; memory that grows after each iteration and survives forced GCs indicates a leak.
2. **Decide managed vs unmanaged**: compare GC heap size with private bytes.
3. **Find the type**: snapshot diff in a memory profiler (VS, dotMemory, PerfView) or `dotnet-gcdump`.
4. **Find who holds it**: paths to root / `gcroot`.
5. **Prevent regressions**: write a test that creates the object, drops references, forces GC and asserts it was collected via `WeakReference`, or use dotMemory Unit.

```csharp
[Fact]
public void Screen_IsCollected_AfterClose()
{
    var weak = Create();
    GC.Collect(); GC.WaitForPendingFinalizers(); GC.Collect();
    Assert.False(weak.IsAlive);

    static WeakReference Create()   // separate method so no local keeps it alive
    {
        var s = new Screen(); s.Close();
        return new WeakReference(s);
    }
}
```

### Q149. Explain weak and strong references?

- A **strong reference** is a normal reference (`var c = new Customer();`). As long as a strong reference is reachable from a root, the GC **cannot** collect the object.
- A **weak reference** (`WeakReference<T>`) lets you refer to an object **without preventing the GC from collecting it**. If memory is needed and no strong references remain, the object is collected and the weak reference returns nothing.

```csharp
var big = new byte[10_000_000];
var weak = new WeakReference<byte[]>(big);
big = null;                                   // only a weak reference remains

if (weak.TryGetTarget(out var data))          // get a strong reference before using it
    Console.WriteLine(data.Length);
else
    Console.WriteLine("Collected - reload it");
```

- Short weak reference (default): cleared before finalization. Long weak reference (`trackResurrection: true`): tracked until after finalization.
- Related: `ConditionalWeakTable<TKey,TValue>` attaches data to objects without keeping them alive.

### Q150. When will you use weak references?

When you want to refer to an object but are **fine with losing it** if memory runs low or nobody else uses it:

- **Caches of large, re-creatable objects** (images, parsed documents) where memory pressure should win. (For most caches, `MemoryCache` with size limits and expiration is a better choice.)
- **Weak event pattern** (WPF `WeakEventManager`, MVVM messengers like CommunityToolkit `WeakReferenceMessenger`) so a long-lived publisher does not keep subscribers alive (fixes the leak in Q147).
- Observers/listeners registries, object tracking tools, and leak tests (Q148).

Do not use them for normal object references: they add overhead and the object can disappear at any time, so always check `TryGetTarget`.

---

[<- Back to Module 2 - .NET / C#](README.md)
