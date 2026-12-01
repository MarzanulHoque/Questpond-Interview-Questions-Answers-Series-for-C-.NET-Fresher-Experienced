# Part 1 - Stack, Heap, Boxing, Unboxing, Array, ArrayList, Generics, Threading

[<- Module 2 - .NET / C#](README.md)

### Q1. Explain difference between .NET and C#?

**In simple words:** **.NET** is the platform. It gives you the runtime, ready-made libraries and tools. **C#** is one of the languages you use to write programs that run on .NET.

**Real-life example:** .NET is the engine and the road system. C# is one make of car that drives on those roads. Other cars (F#, VB.NET) use the same roads.

**How it works / key points:**

| | .NET | C# |
|---|---|---|
| What it is | A platform / framework to build and run apps | A programming language |
| Contains | **CLR** (the runtime that runs code), **BCL** (Base Class Library - ready-made classes), SDK, compilers, CLI tools | Syntax, keywords, type system rules |
| Languages | C#, F#, VB.NET | Just C# |
| Versioning | .NET Framework 4.8, .NET 8, .NET 9... | C# 7, 8 ... 12, 13 |
| Output | Runs **IL** code (half-compiled code) through the CLR | Compiled by **Roslyn** (`csc`, the C# compiler) into IL |

- The C# version is tied to the SDK: **.NET 8 uses C# 12 by default**.

**Say this in the interview:**
> ".NET is the platform. It has the runtime (CLR), the base class libraries and the SDK tools. C# is a language that compiles into IL, and that IL runs on .NET. So .NET is the engine and C# is one of the cars that uses it - F# and VB.NET also run on the same platform."

**Common mistake / tip:** Do not say "C# and .NET are the same thing." Make clear one is a platform and one is a language.

### Q2. .NET Framework vs .NET Core vs .NET 5.0

**In simple words:** **.NET Framework** is the old, Windows-only version (now only getting fixes, last is 4.8.x). **.NET Core** was a fresh rewrite that runs everywhere and is open source. From **.NET 5** onward, Microsoft merged everything into one product just called ".NET" (the word "Core" was dropped).

**Real-life example:** Think of a phone company. The old model (.NET Framework) only works in one country. They build a new model (.NET Core) that works worldwide. Later they stop selling two lines and sell only one modern phone (.NET 5, 6, 8...).

**How it works / key points:**

| Feature | .NET Framework | .NET Core (1.0-3.1) | .NET 5 / 6 / 7 / 8+ |
|---|---|---|---|
| Platform | Windows only | Windows, Linux, macOS | Windows, Linux, macOS (+ mobile via MAUI, WASM) |
| Open source | Partly (reference source) | Fully | Fully |
| Status | Maintenance only (4.8.1 is last) | End of life | Actively developed; even versions are **LTS** - Long Term Support (6, 8, 10) |
| Deployment | Installed once for the whole machine, in the **GAC** (Global Assembly Cache) | Side-by-side, self-contained | Side-by-side, self-contained, single-file, **Native AOT** |
| Web | ASP.NET (WebForms, MVC 5, Web API 2) | ASP.NET Core | ASP.NET Core, Minimal APIs, Blazor |
| Performance | Good | Much faster | Fastest (Span, PGO, AOT) |
| Containers / microservices | Heavy (Windows containers) | Good | Excellent |
| Desktop | WinForms, WPF | WinForms/WPF (3.0+, Windows only) | WinForms, WPF, MAUI |
| Not supported | - | WebForms, WCF server, Remoting, AppDomains | Same (CoreWCF is a community project) |

- Why ".NET 5" and not ".NET Core 4"? To avoid confusion with .NET Framework 4.x.
- New projects: use **.NET 8 (LTS)** or later. Use .NET Framework only for old (legacy) apps.

**Say this in the interview:**
> ".NET Framework is the original Windows-only framework and is now in maintenance mode. .NET Core was the cross-platform, open-source rewrite. From .NET 5 they were unified into one '.NET', so today I would start new projects on .NET 8 LTS and keep .NET Framework only for legacy apps."

**Common mistake / tip:** Remember the naming jump: Core 3.1 went straight to .NET 5, skipping 4.

### Q3. What is IL (Intermediate Language) code?

**In simple words:** **IL** is "half-cooked" code. The C# compiler does not create machine code directly. It creates IL, which does not depend on any CPU. Later, the **JIT** (Just-In-Time compiler) turns IL into real machine code. IL is also called **MSIL** or **CIL**.

**Real-life example:** A chef prepares a sauce base in the central kitchen (IL). Each branch restaurant finishes the dish with its local oven (JIT for each CPU).

**How it works / key points:**
- IL is stored inside **assemblies** (`.dll` / `.exe` files) together with **metadata** (information about types) and a **manifest** (information about the assembly itself).
- IL is **stack-based**: values are pushed on a stack and then used, e.g. `ldarg`, `add`, `call`, `ret`.

**Code example:**
```csharp
int Add(int a, int b) => a + b;   // simple C# method

// IL the compiler produces for it:
// ldarg.1   -> push argument 'a' on the evaluation stack
// ldarg.2   -> push argument 'b'
// add       -> pop both, push a + b
// ret       -> return the value on top of the stack
```

**Say this in the interview:**
> "IL is the CPU-independent, partly compiled code that the C# compiler produces. It lives inside the DLL or EXE with metadata. At runtime the JIT compiler converts the IL into native machine code for the actual CPU."

### Q4. What is the use of JIT (Just-in-time compiler)?

**In simple words:** The **JIT** turns IL into native machine code **while the program runs**. It does this one method at a time, the first time that method is called, and then reuses the result.

**Real-life example:** A translator at a meeting translates each sentence only when someone actually says it, and remembers it so the next time is instant.

**How it works / key points:**
- It creates code tuned for the **real CPU** on that machine (for example, it can use AVX instructions if the CPU has them).
- Modern .NET uses **tiered compilation**: first **Tier 0** (fast to produce, not optimized). Methods that run a lot ("hot" methods) are recompiled at **Tier 1** with full optimization.
- **Dynamic PGO** (Profile-Guided Optimization - optimizing based on how the code really runs) is on by default in .NET 8.
- Alternatives:
  - **ReadyToRun**: code is pre-compiled ahead of time, but JIT can still improve it.
  - **Native AOT** (Ahead-Of-Time): no JIT at all - faster startup, less memory.
- The classic answer also lists JIT types: **Normal JIT**, **Econo JIT** (obsolete), **Pre-JIT** (NGen).

**Say this in the interview:**
> "The JIT compiles IL into native machine code at runtime, method by method, on first call, and caches it. Modern .NET uses tiered compilation and Dynamic PGO, so hot methods get re-optimized. If I need fast startup with no JIT, I can use ReadyToRun or Native AOT."

**Common mistake / tip:** If asked about "types of JIT," give the classic three (Normal, Econo, Pre-JIT) and then mention tiered compilation to show you know modern .NET.

### Q5. Is it possible to view IL code?

**In simple words:** **Yes.** Tools can open a DLL/EXE and show the IL inside it.

**Real-life example:** Like opening a sealed box with the right tool to see what is inside.

**How it works / key points:**
- **ILDASM**: `ildasm MyApp.dll` (comes with the Visual Studio Developer Command Prompt / .NET Framework SDK).
- **ILSpy** and JetBrains **dotPeek**: also **decompile** IL back into readable C#.
- **SharpLab.io**: shows the IL / JIT assembly for a code snippet live in your browser.
- Because IL is easy to decompile, companies use **obfuscators** (tools that scramble names and code) to protect their intellectual property.

**Say this in the interview:**
> "Yes. I can use ILDASM, ILSpy, dotPeek or SharpLab to view IL. Since IL is easy to decompile back into C#, we use obfuscators when we need to protect our code."

### Q6. What is the benefit of compiling into IL code?

**In simple words:** IL lets you **compile once and run anywhere** a .NET runtime exists. It also lets different .NET languages work together.

**Real-life example:** A document written in English can be read in many countries because each country has an English reader. IL is the common language; each machine's JIT is the local reader.

**How it works / key points:**
- **Portability**: the same DLL runs on x64, ARM64, Windows and Linux.
- **Language interoperability**: C#, VB.NET and F# all compile to the same IL, so they can call each other.
- **Runtime optimization**: the JIT optimizes for the actual machine.
- **Safety and verification**: metadata lets the CLR check type safety, enforce security and do garbage collection.
- **Reflection**: rich metadata makes reflection, serialization, DI and ORMs possible.

**Say this in the interview:**
> "Compiling to IL makes code CPU- and OS-independent and language-neutral. The same DLL runs on Windows or Linux, x64 or ARM, and C#, VB.NET and F# can call each other. The metadata with IL also enables type safety checks, GC and reflection."

### Q7. Does .NET support multiple programming languages?

**In simple words:** **Yes.** Any language whose compiler produces IL and follows the **CLS** (Common Language Specification - shared rules) can run on .NET. Microsoft supports **C#, F# and VB.NET**. Others exist too, like PowerShell and IronPython.

**Real-life example:** Different people speak different languages, but in one office they all fill the same standard form. The form is IL.

**How it works / key points:**
- All languages share the **CLR**, **CTS** (Common Type System) and **BCL**, so a class written in VB.NET can be inherited in C#.
- One project uses one language, but one **solution** can contain projects in different languages.

**Say this in the interview:**
> "Yes. C#, F# and VB.NET all compile to IL and share the same CLR, CTS and base libraries. So a class written in VB.NET can be used or even inherited in C#. Within a project we use one language, but a solution can mix languages."

### Q8. What is CLR (Common Language Runtime)?

**In simple words:** The **CLR** is the engine that runs .NET programs. It loads your code and takes care of memory, safety, errors and threads for you.

**Real-life example:** The CLR is like a building manager. You just live in your flat (write code). The manager handles electricity, cleaning, security and repairs.

**How it works / key points:**
- **JIT compilation** of IL to native code.
- **Garbage collection** / memory management.
- **Type safety** and code verification.
- **Exception handling**.
- **Thread management**.
- Assembly loading, security, and **interop** (talking to unmanaged code).
- In .NET Core/.NET 5+ the runtime is often called **CoreCLR**.

**Say this in the interview:**
> "The CLR is the .NET execution engine. It loads assemblies, JIT-compiles IL to native code, manages memory with the garbage collector, checks type safety, handles exceptions and threads, and lets us call unmanaged code. In modern .NET it is called CoreCLR."

### Q9. What is managed and unmanaged code?

**In simple words:** **Managed code** runs under the CLR's control, so the CLR cleans memory and checks safety for you. **Unmanaged code** runs directly on the OS, and you must clean up its memory and resources yourself.

**Real-life example:** Managed code is a hotel - housekeeping cleans your room. Unmanaged code is your own house - you must clean it yourself.

**How it works / key points:**

| Managed | Unmanaged |
|---|---|
| C#, VB.NET, F# compiled to IL | C/C++, COM components, Win32 APIs |
| Memory freed by the GC | Developer frees memory (`free`, `delete`, `CloseHandle`) |
| Type-safe, checked | No runtime safety net |
| Runs through CLR + JIT | Already native machine code |

- **Interop** (calling between the two): **P/Invoke** (`[DllImport]`, or `[LibraryImport]` in .NET 7+) and **COM interop**.
- `unsafe` C# code with pointers is still managed code, but it is **not verifiable** (the CLR cannot prove it is safe).

**Say this in the interview:**
> "Managed code runs inside the CLR, so it gets garbage collection and type safety. Unmanaged code, like C++ or Win32 APIs, runs directly on the OS and we must free its resources ourselves. We call unmanaged code through P/Invoke or COM interop."

### Q10. Explain the importance of Garbage collector?

**In simple words:** The **GC** (Garbage Collector) automatically frees memory used by objects that nobody uses anymore. This prevents **memory leaks** (memory never freed) and **dangling pointers** (pointers to freed memory), and you do not need to free memory by hand.

**Real-life example:** A restaurant waiter clears tables as soon as the guests leave, so new guests always find a free table.

**How it works / key points:**
- **Generational**: objects are grouped by age.
  - **Gen 0**: short-lived, collected often.
  - **Gen 1**: a buffer between young and old.
  - **Gen 2**: long-lived.
  - Most objects die young, so Gen 0 collections are cheap.
- **Large Object Heap (LOH)**: objects of 85,000 bytes or more; collected with Gen 2. There is also the **Pinned Object Heap** (.NET 5+).
- **Mark, sweep (relocate), compact**: the GC starts from **roots** (static fields, local variables on the stack, CPU registers), marks every object it can reach, removes the rest and then packs memory together.
- Modes: **Workstation** vs **Server** GC, and **background (concurrent)** GC.
- `GC.Collect()` exists but you should almost never call it yourself.

**Say this in the interview:**
> "The garbage collector automatically frees heap memory of objects that are no longer reachable, so we avoid leaks and manual memory bugs. It is generational - Gen 0, 1 and 2 - because most objects die young, which makes collections cheap. Large objects go to the LOH. I almost never call GC.Collect manually."

**Common mistake / tip:** Do not say "GC runs at fixed times." It runs when memory pressure needs it.

### Q11. Can garbage collector claim unmanaged objects?

**In simple words:** **No.** The GC only frees managed memory. Unmanaged resources - file handles, database connections, sockets, native memory - must be released by you, using **`IDisposable` / `Dispose()`**, ideally through **`using`**. A **finalizer** is only a backup.

**Real-life example:** The hotel cleaner (GC) cleans your room, but will not return your rented car. You must return the car yourself (Dispose).

**How it works / key points:**
- `using` calls `Dispose()` automatically at the end of the scope.
- A **finalizer** (`~ClassName()`) is a method the GC calls before removing an object - a safety net if `Dispose` was forgotten.
- Prefer **`SafeHandle`** instead of writing finalizers yourself.
- The GC **does** collect the managed *wrapper* object, but it will not free the native resource unless a finalizer does it.

**Code example:**
```csharp
using var conn = new SqlConnection(cs);   // Dispose() is called automatically at end of scope
conn.Open();

public sealed class NativeBuffer : IDisposable
{
    private IntPtr _ptr = Marshal.AllocHGlobal(1024);   // unmanaged memory - GC cannot free it

    public void Dispose()
    {
        if (_ptr != IntPtr.Zero)
        {
            Marshal.FreeHGlobal(_ptr);   // free the native memory ourselves
            _ptr = IntPtr.Zero;          // avoid freeing it twice
        }
        GC.SuppressFinalize(this);       // already cleaned - finalizer not needed
    }

    ~NativeBuffer() => Dispose();        // finalizer: backup if Dispose was forgotten
}
```

**Say this in the interview:**
> "No. The GC only handles managed memory. For unmanaged resources like file handles or DB connections, I implement IDisposable and call Dispose, usually with a using statement. A finalizer or SafeHandle acts as a safety net if someone forgets."

### Q12. What is the importance of CTS?

**In simple words:** The **CTS** (Common Type System) is the set of rules for how types are defined in .NET. It makes types from different languages match. For example, C# `int` and VB.NET `Integer` are both really **`System.Int32`**.

**Real-life example:** Different countries call it "metre", "mètre" or "metro", but it is the same standard length. CTS is the shared measuring standard.

**How it works / key points:**
- Defines **value types vs reference types**, classes, interfaces, delegates, enums and structs.
- Makes cross-language inheritance and method calls possible.

| C# | VB.NET | CTS type |
|---|---|---|
| `int` | `Integer` | `System.Int32` |
| `string` | `String` | `System.String` |
| `bool` | `Boolean` | `System.Boolean` |

**Say this in the interview:**
> "CTS defines how types are declared and used in the runtime, so every .NET language shares the same types. C# int and VB.NET Integer both map to System.Int32, which is why the languages can call and inherit from each other."

### Q13. Explain CLS?

**In simple words:** The **CLS** (Common Language Specification) is a smaller set of rules inside the CTS. If the **public** part of your library follows these rules, **every** .NET language can use it.

**Real-life example:** An international airport puts signs in simple English that all travellers can understand. CLS is that "simple common subset."

**How it works / key points:**
- Examples of rules:
  - Do not expose **unsigned types** (like `uint`) publicly.
  - Do not have public members that differ only by case (`Name` and `name`), because VB.NET ignores case.
- Add `[assembly: CLSCompliant(true)]` to get compiler warnings when you break the rules.

**Code example:**
```csharp
[assembly: CLSCompliant(true)]   // ask the compiler to check CLS rules

public class Calc
{
    // warning CS3001/CS3002: uint is not CLS-compliant in a public API
    public uint Add(uint a, uint b) => a + b;
}
```

**Say this in the interview:**
> "CLS is a subset of CTS - rules that a library's public surface must follow so every .NET language can consume it. For example, no public unsigned types and no members that differ only by case. I can mark the assembly CLSCompliant(true) to get warnings."

**Common mistake / tip:** CTS is the full type system; CLS is the smaller, common subset. Do not mix them up.

### Q14. Difference between Stack vs Heap?

**In simple words:** The **stack** stores method data - local variables, parameters and return addresses. It is freed automatically when the method ends, in **LIFO** order (Last In, First Out). The **heap** stores objects (instances of reference types) and is cleaned up by the GC.

**Real-life example:** The stack is a pile of plates - you add and remove from the top, very fast. The heap is a big warehouse - you can store large things anywhere, but someone (the GC) must clean it from time to time.

**How it works / key points:**

| | Stack | Heap |
|---|---|---|
| Stores | Local value-type variables, parameters, references (addresses) | Reference-type objects, boxed values, arrays, strings |
| Allocation | Very fast (just move the stack pointer) | Slower (allocation + GC tracking) |
| Freeing | Automatic when the method exits | Garbage collector |
| Lifetime | While the method runs | Until nothing points to it |
| Size | Small (about 1 MB per thread by default) | Large |
| Threads | One stack per thread | Shared by all threads |

**Code example:**
```csharp
void Demo()
{
    int x = 10;                 // x lives on the stack
    var p = new Person();       // reference 'p' on the stack, the Person object on the heap
}                               // stack frame removed here; Person waits for the GC
```

- **Nuance:** "Value types always go on the stack" is a **myth**. A value type lives on the heap when it is a field of a class, an array element, captured in a lambda, or a local in an async/iterator method. A **`ref struct`** (for example `Span<T>`) is guaranteed to stay on the stack.

**Say this in the interview:**
> "The stack holds method frames - locals, parameters and references - and is freed automatically when the method returns. The heap holds objects and is cleaned by the GC. Stack is small and very fast; heap is large and shared by threads. One nuance: value types are not always on the stack - if they are a field of a class, for example, they live on the heap."

### Q15. What are Value types & Reference types?

**In simple words:** A **value type** holds the data itself; copying it makes a full, separate copy. A **reference type** holds an address that points to an object on the heap; copying it copies only the address, so both variables point to the **same** object.

**Real-life example:** A value type is a photocopy of a document - change your copy and the original stays the same. A reference type is a shared Google Doc link - anyone with the link edits the same document.

**How it works / key points:**

| Value types | Reference types |
|---|---|
| `int`, `double`, `bool`, `char`, `decimal`, `DateTime`, `enum`, `struct`, tuples (`ValueTuple`) | `class`, `string`, `object`, arrays, `interface`, `delegate`, `record` (class) |
| Derive from `System.ValueType` | Derive from `System.Object` |
| Cannot be null (unless `Nullable<T>` / `int?`) | Can be null |
| Copy = full copy of the data | Copy = copy of the reference |

- `string` is a reference type but **immutable** (it cannot be changed), so in practice it behaves like a value.

**Code example:**
```csharp
int a = 5;
int b = a;      // full copy of the value
b = 10;         // a is still 5

var p1 = new Person { Name = "A" };
var p2 = p1;    // copies the reference - both point to the same object
p2.Name = "B";  // p1.Name is now "B" too
```

**Say this in the interview:**
> "Value types like int or struct hold their data directly, so assignment copies the data. Reference types like classes hold a reference to a heap object, so assignment copies the reference and both variables see the same object. String is a reference type but immutable, so it behaves like a value."

### Q16. Explain boxing and unboxing?

**In simple words:** **Boxing** wraps a value type inside an `object` (or an interface) by copying it into a new object on the heap. **Unboxing** takes the value back out, using an explicit cast.

**Real-life example:** Boxing is putting a small item into a parcel box so it can travel through the courier system (which only handles boxes). Unboxing is opening the parcel to get the item back.

**How it works / key points:**
- Boxing is **implicit** (automatic). Unboxing is **explicit** (you must cast).
- You must unbox to the **exact** original type.
- Common hidden boxing: `ArrayList.Add(int)`, `string.Format("{0}", 5)` on older APIs, calling interface methods on a struct through the interface, `object` parameters.

**Code example:**
```csharp
int i = 42;
object o = i;        // boxing (implicit): a new object is created on the heap
int j = (int)o;      // unboxing (explicit): copy the value back out

long l = (long)o;    // InvalidCastException - must unbox to the exact type (int)
```

**Say this in the interview:**
> "Boxing converts a value type into an object by copying it into a new heap object. Unboxing is the explicit cast back to the value type. The unbox must use the exact original type, otherwise we get an InvalidCastException."

### Q17. What is consequence of boxing and unboxing?

**In simple words:** It **slows things down**. Boxing creates a new heap object and copies data, which gives the GC more work. Unboxing must check the type and copy, and it can throw `InvalidCastException`.

**Real-life example:** If you pack and unpack every single item in a parcel box just to move it across the room, you waste a lot of time and cardboard.

**How it works / key points:**
- Can be about **10-20x slower** than direct value access in tight loops.
- More heap objects means more frequent **Gen 0** GC collections.
- You lose **type safety** until runtime (errors appear only when the program runs).
- How to avoid it:
  - Use **generics** (`List<int>` instead of `ArrayList`).
  - Use generic interfaces like `IEquatable<T>`.
  - String interpolation handlers in C# 10+ avoid boxing.

**Say this in the interview:**
> "Boxing allocates a heap object and copies data, which adds GC pressure; unboxing adds a type check and a copy and can throw at runtime. In hot loops this can be 10 to 20 times slower. I avoid it by using generics, like List of int instead of ArrayList."

### Q18. Explain casting, implicit casting and explicit casting?

**In simple words:** **Casting** means converting a value from one type to another. **Implicit casting** happens automatically when it is safe (no data lost). **Explicit casting** needs you to write a cast, because data might be lost or the conversion might fail.

**Real-life example:** Pouring water from a small glass into a big jug is safe (implicit). Pouring from a big jug into a small glass may spill - so you must do it on purpose (explicit).

**How it works / key points:**
- **Widening** (small to big, derived to base) = implicit.
- **Narrowing** (big to small, base to derived) = explicit.
- Safer options: `is` pattern matching, `as`, and `Convert` / `TryParse`.

**Code example:**
```csharp
// Implicit (widening, safe)
int i = 100;
long l = i;                    // int fits in long
double d = i;                  // int fits in double
Animal a = new Dog();          // derived -> base, always safe

// Explicit (narrowing, may lose data or fail)
double price = 9.99;
int n = (int)price;            // 9 - the fraction is cut off
Dog dog = (Dog)a;              // base -> derived, fails at runtime if 'a' is not a Dog

// Safer alternatives
if (a is Dog d2) { /* pattern matching: d2 is set only if 'a' is a Dog */ }
Dog? maybe = a as Dog;         // null instead of an exception if not a Dog
int parsed = Convert.ToInt32("42");   // converts a string to int
```

**Say this in the interview:**
> "Casting converts one type into another. Implicit casting is automatic and safe, like int to long or Dog to Animal. Explicit casting needs a cast operator because we may lose data or it may fail, like double to int. For reference types I prefer 'is' or 'as' to avoid exceptions."

### Q19. What can happen during explicit casting?

**In simple words:** Three bad things can happen: you can **lose data** (fraction cut off or less precision), the number can **overflow silently** (wrap around), or you can get an **exception** (`InvalidCastException`, `OverflowException`).

**Real-life example:** Fitting a 3.99 kg parcel on a scale that shows only whole kg shows "3". Fitting 300 people in a bus with 256 seats makes the counter roll over.

**Code example:**
```csharp
double d = 3.99;    int a = (int)d;        // 3 - fraction lost
int big = 300;      byte b = (byte)big;    // 44 - silent overflow (byte max is 255, so it wraps)
checked { byte c = (byte)big; }            // OverflowException - 'checked' turns on overflow checks
object o = "hello"; int x = (int)o;        // InvalidCastException - a string is not an int
long l = long.MaxValue; float f = l;       // precision loss (float cannot hold every long exactly)
```

- Use **`checked`** to catch overflow, **`is` / `as`** for safe reference casts, **`TryParse`** for strings.

**Say this in the interview:**
> "Explicit casting can truncate data, lose precision, overflow silently, or throw InvalidCastException or OverflowException. I use a checked block to catch overflow, 'is' or 'as' for reference types, and TryParse for strings."

### Q20. Differentiate between Array and ArrayList?

**In simple words:** An **array** has a fixed size and holds one type only. An **`ArrayList`** can grow, but it stores everything as `object`, so it is not type-safe and it boxes value types.

**Real-life example:** An array is an egg tray - fixed number of slots, only eggs. An ArrayList is a big bag - you can keep adding anything, but you must check what you pull out.

**How it works / key points:**

| | Array | ArrayList |
|---|---|---|
| Size | Fixed when created | Grows automatically |
| Type safety | Strongly typed (`int[]`) | Stores `object` - any type |
| Boxing | No boxing for value types | Boxes value types |
| Namespace | `System.Array` | `System.Collections` |
| Performance | Faster | Slower (boxing + casting) |
| Dimensions | Multi-dimensional supported | Single dimension only |

**Code example:**
```csharp
int[] arr = new int[3] { 1, 2, 3 };                  // fixed size 3, only ints
ArrayList list = new ArrayList { 1, "two", 3.0 };   // mixed types allowed (everything is object)
int first = (int)list[0];                           // must cast (unbox) to get an int back
```

- **Modern answer:** use neither for dynamic lists today - use **`List<T>`**. `ArrayList` is legacy.

**Say this in the interview:**
> "An array is fixed-size and strongly typed. ArrayList grows dynamically but stores everything as object, so it is not type-safe and boxes value types. In modern code I use List of T, which grows like ArrayList but is type-safe."

### Q21. Whose performance is better array or arraylist?

**In simple words:** The **array is faster.** It is strongly typed, needs no boxing, unboxing or casting, and stores the actual values side by side in memory. `ArrayList` pays extra for boxing and casts.

**Real-life example:** Picking eggs from an egg tray is quick. Picking items from a bag where every item is wrapped means you unwrap each one first.

**How it works / key points:**
- **`List<T>`** gives near-array speed with automatic resizing (it uses an array inside).
- For maximum performance: arrays, **`Span<T>`** (a fast view over memory), **`ArrayPool<T>`** (reuse arrays instead of creating new ones).

**Say this in the interview:**
> "Array performs better because it is strongly typed and has no boxing or casting. ArrayList boxes value types and needs casts. If I need a growing list, I use List of T, which is almost as fast as an array."

### Q22. What are generic collections?

**In simple words:** **Generic collections** (in `System.Collections.Generic`) are collections where you say the item type in angle brackets, like `List<int>`. You get **type safety at compile time** and **no boxing**.

**Real-life example:** A labelled storage box marked "Only books" - nobody can put shoes in it, and you know exactly what you will take out.

**How it works / key points:**

| Non-generic (legacy) | Generic |
|---|---|
| `ArrayList` | `List<T>` |
| `Hashtable` | `Dictionary<TKey,TValue>` |
| `Queue` / `Stack` | `Queue<T>` / `Stack<T>` |
| `SortedList` | `SortedList<TKey,TValue>` / `SortedDictionary` |
| - | `HashSet<T>`, `LinkedList<T>` |

- Also: `System.Collections.Concurrent` (`ConcurrentDictionary`) for thread safety, `System.Collections.Immutable`, and **`FrozenDictionary`** (.NET 8) for read-heavy lookups.

**Code example:**
```csharp
var ages = new Dictionary<string, int> { ["Shiv"] = 40 };   // key = string, value = int
List<int> nums = [1, 2, 3];       // C# 12 collection expression
nums.Add("four");                 // compile-time error - only ints allowed (type safe)
```

**Say this in the interview:**
> "Generic collections like List of T and Dictionary of TKey, TValue are strongly typed, so mistakes are caught at compile time and value types are not boxed. They replaced ArrayList and Hashtable. For multithreading I use the concurrent collections, and for read-heavy lookups FrozenDictionary in .NET 8."

### Q23. What are threads (Multithreading)?

**In simple words:** A **thread** is the smallest unit of work that runs inside a **process** (a running program). **Multithreading** means running several threads at the same time, so work can happen in parallel, or the UI/server stays responsive while long tasks run.

**Real-life example:** A restaurant (process) has many waiters (threads). One waiter takes orders while another serves food, so customers do not wait.

**How it works / key points:**
- **Foreground** vs **background** threads (`IsBackground`). The app waits for foreground threads to finish; background threads stop when the app ends.
- Shared data needs **synchronization** (making threads take turns): `lock`, `Monitor`, `SemaphoreSlim`, `Interlocked`, `System.Threading.Lock` (.NET 9).
- Risks:
  - **Race condition**: two threads change the same data at the same time and the result is wrong.
  - **Deadlock**: two threads wait for each other forever.
  - **Thread starvation**: no free threads left to do work.

**Code example:**
```csharp
var t1 = new Thread(() => Console.WriteLine("Work 1"));   // create thread 1
var t2 = new Thread(() => Console.WriteLine("Work 2"));   // create thread 2
t1.Start(); t2.Start();      // both start running at the same time
t1.Join();  t2.Join();       // wait for both to finish
```

**Say this in the interview:**
> "A thread is the smallest unit of execution in a process. Multithreading lets several pieces of work run at once, so the app stays responsive. Shared data must be protected with lock or similar tools, otherwise we get race conditions or deadlocks."

### Q24. How are threads different from TPL?

**In simple words:** A **`Thread`** is a low-level OS thread that you create and manage yourself. **TPL** (Task Parallel Library) gives you a higher-level tool - **`Task`** and **`Parallel`** - that uses the **thread pool** (a set of ready, reusable threads) and adds return values, chaining, cancellation, error handling and async/await support.

**Real-life example:** Using `Thread` is hiring a new worker for every small job. Using TPL is calling a staffing agency - it reuses its pool of workers and handles the paperwork for you.

**How it works / key points:**

| | Thread | TPL (Task) |
|---|---|---|
| Level | Low-level, one OS thread per `Thread` | High-level unit of work |
| Thread pool | No (creates a new thread) | Yes, reuses pool threads |
| Return value | Not directly | `Task<T>` |
| Exceptions | Unhandled - crashes the process | Captured, rethrown on `await` / as `AggregateException` |
| Cancellation | Manual | `CancellationToken` |
| Chaining work | Manual | `ContinueWith`, `await`, `WhenAll` |
| Multi-core usage | Manual | Automatic (`Parallel.For`, PLINQ) |

**Code example:**
```csharp
Task<int> t = Task.Run(() => Compute());     // runs Compute() on a thread-pool thread
int result = await t;                         // wait without blocking and get the result

Parallel.For(0, 100, i => Process(i));        // spread 100 items across CPU cores
await Task.WhenAll(DownloadA(), DownloadB()); // run both downloads together, wait for both
```

**Say this in the interview:**
> "Thread is a low-level OS thread I manage myself. TPL works with Tasks on the thread pool and gives me return values, continuations, cancellation tokens and proper exception propagation, plus async/await. In modern code I almost always use Task instead of creating raw threads."

### Q25. How do we handle exceptions in C# (try/catch)?

**In simple words:** Put risky code in a **`try`** block. Handle specific errors in one or more **`catch`** blocks (most specific first). Put clean-up code in **`finally`**.

**Real-life example:** A trapeze artist (try) performs with a safety net (catch). After the show, the crew always packs up the stage (finally), whether the act went well or not.

**How it works / key points:**
- Catch **specific** exceptions first, general `Exception` last.
- An **exception filter** (`when`, C# 6) catches only if a condition is true.
- Use **`throw;`** to rethrow and keep the original stack trace - not `throw ex;`.
- Do not swallow errors silently.
- In ASP.NET Core, use global handlers: `UseExceptionHandler`, `IExceptionHandler` in .NET 8.

**Code example:**
```csharp
try
{
    int r = 10 / divisor;          // may throw DivideByZeroException
    File.ReadAllText(path);        // may throw IOException
}
catch (DivideByZeroException ex)   // most specific first
{
    logger.LogWarning(ex, "Divisor was zero");
}
catch (IOException ex) when (ex.HResult == 32)   // exception filter (C# 6): only this case
{
    // file is locked by another process
}
catch (Exception ex)               // general catch last
{
    logger.LogError(ex, "Unexpected");
    throw;                         // rethrow and keep the stack trace (NOT 'throw ex;')
}
finally
{
    // always runs - put clean-up code here
}
```

**Say this in the interview:**
> "I wrap risky code in try, catch specific exceptions first and general ones last, and put cleanup in finally. I use exception filters with 'when' for special cases and 'throw;' to rethrow without losing the stack trace. In ASP.NET Core I add a global exception handler."

**Common mistake / tip:** `throw ex;` resets the stack trace and hides where the error really happened.

### Q26. What is the need of finally?

**In simple words:** Code in **`finally`** **always runs** - whether an exception happens or not, and even if `try` returns early. So we use it to release resources like files, connections and locks.

**Real-life example:** Whatever happens at the office - good day or bad day - the last person always locks the door when leaving.

**How it works / key points:**
- The **`using`** statement and the **`lock`** keyword are turned into `try/finally` by the compiler.
- `finally` will **not** run if the process is killed, `Environment.FailFast` is called, or on a `StackOverflowException`.

**Code example:**
```csharp
var file = File.OpenRead(path);
try
{
    /* read */
    return data;            // even with an early return...
}
finally
{
    file.Dispose();         // ...this still runs, and also after an exception
}
```

**Say this in the interview:**
> "finally holds code that must always run, even after an exception or an early return, so I use it to release files, connections and locks. using and lock are compiled into try/finally. The only cases where it does not run are things like the process being killed or a stack overflow."

### Q27. Why do we need the out keyword?

**In simple words:** **`out`** lets a method send back **extra values** through its parameters. The method **must** set the `out` parameter before it returns. The caller does not need to set it first.

**Real-life example:** You give a form to the bank. The bank must fill in your new account number on it before giving it back (`out`).

**How it works / key points:**

| `ref` | `out` | `in` |
|---|---|---|
| Caller must set it first | Caller need not set it | Caller must set it first |
| Method may read and change it | Method **must** assign it | Read-only (passed by reference for speed) |

- Modern alternative for returning many values: **tuples** - `(int min, int max) GetMinMax(...)`.

**Code example:**
```csharp
if (int.TryParse("123", out int number))   // inline out variable (C# 7)
    Console.WriteLine(number);             // number = 123 if parsing worked

void GetMinMax(int[] a, out int min, out int max)
{
    min = a.Min();   // must assign every out parameter
    max = a.Max();
}
```

**Say this in the interview:**
> "out lets a method return extra values through parameters. The method must assign it, and the caller does not need to initialize it - TryParse is the classic example. ref needs the caller to initialize first, and in is read-only. Today I often use tuples instead for multiple return values."

### Q28. What is the need of Delegates?

**In simple words:** A **delegate** is a **type-safe pointer to a method**. It lets you pass a method as a parameter and call it later. This makes **callbacks**, **events** and pluggable behaviour possible.

**Real-life example:** You leave your phone number at a shop: "Call me when my order is ready." The phone number is the delegate - the shop calls you back later.

**How it works / key points:**
- **Callbacks**: tell the caller when work is finished.
- The **foundation of events**.
- Used everywhere in **LINQ and lambdas** (`Func<T,TResult>`, `Predicate<T>`).
- **Decouples** (separates) the caller from the method that actually runs.

**Code example:**
```csharp
public delegate void Notify(string msg);        // delegate type: any method taking a string, returning void

void Process(Notify callback)
{
    /* work */
    callback("Done");                           // call back whoever was passed in
}

Process(msg => Console.WriteLine(msg));          // pass a lambda as the callback
```

**Say this in the interview:**
> "A delegate is a type-safe function pointer. It lets me pass methods as parameters for callbacks, and it is the base of events and LINQ lambdas. It decouples the code doing the work from the code that reacts to it."

### Q29. What are events?

**In simple words:** An **event** is a delegate with a protective wrapper. It follows the **publisher-subscriber** pattern: the publisher raises the event, and subscribers can only **add (`+=`)** or **remove (`-=`)** their handlers. They cannot fire it or wipe out other subscribers.

**Real-life example:** A YouTube channel (publisher) uploads a video and all subscribers get notified. Subscribers can subscribe or unsubscribe, but they cannot post videos on the channel.

**Code example:**
```csharp
public class Button
{
    public event EventHandler? Clicked;                               // the event (wrapped delegate)
    public void Click() => Clicked?.Invoke(this, EventArgs.Empty);    // only the owner can raise it
}

button.Clicked += (s, e) => Console.WriteLine("Clicked!");            // subscriber adds a handler
```

(Covered in more depth in Q34-Q36.)

**Say this in the interview:**
> "An event is an encapsulated delegate used for publisher-subscriber. The publisher raises it, and subscribers can only attach or detach handlers with += and -=. They cannot invoke it or overwrite the list, which makes it safer than a public delegate."

### Q30. What's the difference between Abstract class and interface?

**In simple words:** An **abstract class** is a half-built base class. It can share code and data with its children, but a class can inherit only **one**. An **interface** is a **contract** - a list of things a class "can do" - and a class can implement **many**.

**Real-life example:** An abstract class is a family recipe passed down to children - some steps are done, some they must finish. An interface is a job description - "must be able to drive" - that many unrelated people can meet.

**How it works / key points:**

| | Abstract class | Interface |
|---|---|---|
| Inheritance | Single | Multiple |
| Fields / state | Yes (instance fields) | No instance fields (static fields allowed since C# 8) |
| Constructors | Yes | No |
| Implementation | Abstract + normal (concrete) members | Classic: none; C# 8+: default, private, static members |
| Access modifiers | Any | Public by default; C# 8+ allows private/protected/internal members |
| Purpose | Share common code in a family of related classes ("is-a") | Define a contract across unrelated classes ("can-do") |
| Adding a member later | Add a concrete method - does not break children | Breaking, unless a default implementation is given |

See Q63 for the full comparison.

**Say this in the interview:**
> "An abstract class is a partly implemented base for an 'is-a' family - it can have fields, constructors and shared code, but only single inheritance. An interface is a 'can-do' contract and a class can implement many. Since C# 8 interfaces can have default methods, but they still cannot hold instance state."

---

[<- Back to Module 2 - .NET / C#](README.md)
