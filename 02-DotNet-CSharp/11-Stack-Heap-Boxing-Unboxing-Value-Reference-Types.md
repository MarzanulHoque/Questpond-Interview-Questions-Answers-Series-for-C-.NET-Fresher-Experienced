# Part 11 - Stack, Heap, Boxing, Unboxing, Value & Reference Types

[<- Module 2 - .NET / C#](README.md)

### Q106. Explain stack and Heap?

**In simple words:** Both are areas of your program's memory (RAM).
- The **stack** holds method **call frames** - local variables, parameters and return addresses. It works **LIFO** (Last In, First Out).
- The **heap** (managed heap) holds **objects** whose life is not tied to one method call. The **Garbage Collector (GC)** cleans it.

**Real-life example:** The stack is like a pile of plates: you add and remove only from the top, very fast. The heap is like a big warehouse: you can store things anywhere, but someone (the GC) must walk around and clear unused items.

| | Stack | Heap (managed) |
|---|---|---|
| Holds | Call frames: locals, parameters, return addresses | Reference-type objects (class instances, arrays, strings, boxed values, delegates) |
| Allocation | Move the stack pointer, extremely fast | Pointer bump in Gen0, fast, but GC cost later |
| Deallocation | Automatic when the method returns | Garbage Collector |
| Order | LIFO | Any order, compacted by GC |
| Size | Small, per thread (1 MB default on Windows x64 main thread) | Large, grows as needed |
| Scope | Per thread | Shared by all threads in the process |
| Error when full | `StackOverflowException` (kills the process) | `OutOfMemoryException` |

**Say this in the interview:**
> "Stack and heap are both regions of process memory. The stack holds method call frames - locals, parameters, return addresses - is per thread, LIFO, and freed automatically when the method returns. The heap holds objects, is shared by all threads, and is cleaned by the Garbage Collector."

### Q107. Where are stack and heap stored?

**In simple words:** Both live in the process's **virtual memory, backed by RAM** (and the page file when RAM is short). They are **not** inside the CPU and **not** on disk.

**Real-life example:** Two separate shelves in the same storeroom (RAM). The OS gives each worker (thread) a small personal shelf (stack), and the CLR manages one large shared shelf (heap).

**Key points:**
- The **OS** reserves a stack region for **each thread**.
- The **CLR** (Common Language Runtime - the engine that runs .NET code) reserves segments/regions of virtual memory for the managed heap.
- CPU caches and registers may hold "hot" stack data, but conceptually both live in RAM.

**Say this in the interview:**
> "Both are in the process's virtual memory backed by RAM, not in the CPU or on disk. The OS reserves a stack for each thread, and the CLR reserves virtual memory regions for the managed heap."

### Q108. What goes on stack and what goes on heap?

**In simple words:** Classic answer: **value types go on the stack, reference types go on the heap**. Accurate answer: **it depends on where the variable is declared, not just on its type.**

**Real-life example:** A pen (value type) on your desk is "on the stack". The same pen put inside a locker box (an object) is now "in the warehouse", inside that box.

**Key points:**
- **Stack:** local variables and parameters of value types (`int`, `double`, `bool`, `struct`, `enum`), and the **reference (pointer)** of local reference-type variables.
- **Heap:**
  - Every reference-type object (`new Customer()`, arrays, strings).
  - Every value type that lives **inside** one of those objects (an `int` field of a class lives on the heap inside that object).
  - **Boxed** values and **static fields**.
  - Locals **captured by lambdas** or used in `async`/iterator methods - they are **hoisted** (moved) into a compiler-generated class.

**Code example:**
```csharp
void Demo()
{
    int x = 10;                 // stack
    var c = new Customer();     // reference 'c' on stack, Customer object on heap
    c.Age = 30;                 // Age (int) lives on the heap, inside the object
    object o = x;               // boxed copy of x on heap
}
```

**Say this in the interview:**
> "The simple answer is value types on the stack and reference types on the heap, but really it depends on where the variable is declared. A local int is on the stack, but an int field of a class is on the heap inside the object. Boxed values, statics and captured locals in lambdas or async methods also go to the heap."

**Tip:** The JIT may keep locals in **CPU registers**, and with **escape analysis (.NET 9+)** some small objects can even be stack-allocated. "Value types on stack" is a simplification.

### Q109. How is the stack memory address arranged?

**In simple words:** The stack is one **continuous block**. Frames are pushed and popped on top of each other (LIFO).

**Real-life example:** A stack of trays in a canteen, but hanging from the ceiling: each new tray goes **below** the previous one.

**Key points:**
- On x86/x64 (Windows and Linux) the stack **grows downward**, from higher addresses to lower addresses.
- Each new call frame gets a lower address, and the **stack pointer (RSP)** decreases on push.
- Memory is allocated and released in **strict nesting order**, so it is **contiguous and fragmentation-free** (no gaps).

**Say this in the interview:**
> "The stack is a contiguous block where frames are pushed and popped LIFO. On x86 and x64 it grows downward, so each new frame has a lower address and the stack pointer decreases. Because allocation follows strict nesting, there is no fragmentation."

### Q110. How is stack memory deallocated LIFO or FIFO?

**In simple words:** **LIFO (Last In, First Out).** The last method called is the first to return, so its frame is removed first.

**Real-life example:** Plates in a pile - the last plate you put on top is the first one you take off.

**Key point:** Deallocation is just **moving the stack pointer back**. No cleanup work is needed.

**Say this in the interview:**
> "LIFO. The last method called returns first, so its frame is popped first. Deallocation is just moving the stack pointer back, which is why the stack is so fast."

### Q111. How are primitive and objects stored in memory?

**In simple words:**
- A **primitive (value type)** variable holds **the value itself**.
- An **object** variable holds only a **reference** (an address). The real object sits on the heap.

**Real-life example:** A primitive is cash in your wallet - the money itself. An object variable is a locker key - the key points to where the goods are kept.

**Key points:**
- As a local, a primitive's storage is on the stack (or a register).
- The heap object has a **header** (sync block index), a **method table pointer** (type handle - tells the runtime its type), then its fields.

**Code example:**
```csharp
int i = 5;                  // stack: [i = 5]  -> the value itself
var p = new Person();       // stack: [p = 0x00A1...] ---> heap: [header | MT ptr | fields]
```

**Say this in the interview:**
> "A value-type variable holds the value itself, so a local int sits directly on the stack. An object variable holds a reference; the object lives on the managed heap with a header, a method table pointer and then its fields."

### Q112. Can primitive data types be stored in heap?

**In simple words:** Yes. A primitive goes to the heap whenever it lives **inside something that is on the heap**, or when it is **boxed**.

**Real-life example:** A coin is normally in your pocket. Put it inside a piggy bank kept in the warehouse, and now it is in the warehouse.

**Key points:** Primitives are on the heap:
- When they are **fields of a class** (inside the object).
- When they are **boxed** (`object o = 5;`).
- As **elements of an array** (`int[]` is a heap object; its ints are inline in it).
- As **static fields**.
- When a local is **captured by a lambda** or used across an `await`/`yield` (hoisted into a heap closure or state machine).

**Say this in the interview:**
> "Yes. Primitives go on the heap when they are class fields, array elements, static fields, when they are boxed, or when a local is captured by a lambda or used across await or yield."

### Q113. Explain value types and reference types?

**In simple words:** A **value type** variable **contains the data**; assignment **copies the data**. A **reference type** variable contains a **reference** to an object; assignment **copies the reference**, so both variables point to the **same object**.

**Real-life example:** Value type = photocopy of a document; editing your copy does not change mine. Reference type = a shared Google Doc link; we both edit the same document.

| | Value type | Reference type |
|---|---|---|
| Examples | `int`, `double`, `bool`, `char`, `decimal`, `DateTime`, `enum`, `struct`, `record struct` | `class`, `string`, `object`, arrays, `interface`, `delegate`, `record` |
| Derives from | `System.ValueType` | `System.Object` (directly or not) |
| Holds | The data | A reference to the data |
| Assignment | Copies the value | Copies the reference |
| Default | Zeroed value (`0`, `false`) | `null` |
| Nullable | Only via `Nullable<T>` (`int?`) | Yes (NRT annotations in C# 8+ are compile-time only) |
| Inheritance | Cannot inherit or be inherited (sealed); can implement interfaces | Full inheritance |
| Typical location | Inline where declared (stack as a local, heap as a field) | Object always on heap |

**Code example:**
```csharp
int a = 10; int b = a; b = 20;              // value copy: a is still 10
var p1 = new Person { Name = "A" };
var p2 = p1; p2.Name = "B";                 // reference copy: p1.Name is now "B" (same object)
```

**Say this in the interview:**
> "A value type holds its data directly, so assignment copies the value - like int or struct. A reference type holds a reference, so assignment copies the reference and both variables point to the same object - like a class. Value types default to zero and reference types default to null."

### Q114. Explain byval and byref?

**In simple words:** They describe **how arguments are passed** to methods.
- **ByVal** (default in C#): the method gets a **copy of the variable**.
- **ByRef** (`ref`, `out`, `in`): the method gets an **alias** (another name) for the **caller's variable itself**.

**Real-life example:** ByVal = giving a friend a photocopy of your house key's address card; they can visit and rearrange furniture, but cannot change which house your card points to. ByRef = giving them your actual address card; they can rewrite it to point to a new house.

**Key points:**
- ByVal with a value type: a copy of the value.
- ByVal with a reference type: a copy of the reference. The method **can modify the object's contents** but **cannot make the caller's variable point to a new object**.
- ByRef: reassigning the parameter **changes the caller's variable**.
- `ref`: must be initialized before the call; read/write.
- `out`: need not be initialized; the method **must** assign it.
- `in` / `ref readonly`: passed by reference but **read-only** (avoids copying large structs).

**Code example:**
```csharp
void ByVal(int x, Person p) { x = 99; p.Name = "Changed"; p = new Person(); } // last line only changes the local copy
void ByRef(ref int x, ref Person p) { x = 99; p = new Person { Name = "New" }; } // changes caller's variables

int n = 1; var per = new Person { Name = "Orig" };
ByVal(n, per);           // n = 1, per.Name = "Changed" (same object, reassignment lost)
ByRef(ref n, ref per);   // n = 99, per now points to the new Person
```

**Say this in the interview:**
> "By default C# passes by value: the method gets a copy. For a reference type that copy is the reference, so it can change the object's contents but not repoint the caller's variable. With ref, out or in, the method works on the caller's variable itself. ref needs initialization, out must be assigned by the method, and in is read-only."

### Q115. Differentiate between copy byvalue and copy byref?

**In simple words:** Copy by value copies the **data**. Copy by reference copies the **address**, so both variables share one object.

**Real-life example:** Copy by value = two printed copies of a menu. Copy by reference = two people holding the same restaurant's website link.

| | Copy by value | Copy by reference |
|---|---|---|
| What is copied | The actual data | The address (reference) |
| Independence | Two independent copies | Two variables share one object |
| Change through one variable | Not visible through the other | Visible through the other |
| Happens with | Value types (int, struct) on assignment | Reference types (class) on assignment |
| Cost | Proportional to size of the value (large structs are expensive) | Constant (pointer size) |

**Say this in the interview:**
> "Copy by value duplicates the data, so the two variables are independent - that happens with structs and ints. Copy by reference duplicates only the address, so both variables see the same object - that happens with classes. Copying large structs is expensive; copying a reference is always pointer-sized."

**Common mistake:** "Copy by reference" on assignment is **different** from passing "by ref" (Q114). Assigning a class variable copies the reference **by value**.

### Q116. What is boxing and unboxing?

**In simple words:**
- **Boxing** converts a value type to `object` (or to an interface it implements). It creates a **new heap object** and **copies** the value into it.
- **Unboxing** takes the value back out into a value-type variable, with a **type check** and a **copy**.

**Real-life example:** Boxing is packing a gift into a box to post it. Unboxing is opening the box. You must know exactly what is inside, or you get the wrong item.

**Key points:**
- Boxing is **implicit** (automatic); unboxing is **explicit** (needs a cast).
- You must unbox to the **exact type**.
- The box is a **copy**: changing `i` later does not change `o`.

**Code example:**
```csharp
int i = 10;
object o = i;          // boxing: implicit, heap allocation + copy
int j = (int)o;        // unboxing: explicit cast, type check + copy
// long l = (long)o;   // InvalidCastException: must unbox to the exact type
long l = (long)(int)o; // correct: unbox to int first, then convert to long
IComparable c = 5;     // boxing via interface
```

**Say this in the interview:**
> "Boxing converts a value type to object or an interface by allocating a heap object and copying the value in. Unboxing is the explicit cast back, which checks the type and copies the value out. You must unbox to the exact original type, otherwise you get InvalidCastException."

### Q117. Is boxing unboxing good or bad?

**In simple words:** **Bad in hot paths** (code that runs very often), **harmless in occasional code**.

**Real-life example:** Packing and unpacking one gift is fine. Packing and unpacking a million items a day wastes a lot of time and boxes.

**Key points:**
- It allocates heap memory, copies data and adds **GC pressure** (more work for the Garbage Collector).
- It can cause bugs: mutating a boxed copy, `InvalidCastException`.
- It exists so value types can be treated as objects (**unified type system**), which is useful.
- Avoid it in loops and performance-critical code.

**Say this in the interview:**
> "It's bad in hot paths and harmless in occasional code. It allocates, copies and adds GC pressure, and it can cause bugs like InvalidCastException. It's useful because it unifies the type system, but I avoid it in loops and performance-critical code."

### Q118. Can we avoid boxing and unboxing?

**In simple words:** Yes, mostly - mainly by using **generics**.

**Real-life example:** Use a reusable container made for that exact item, so you never need to pack it into a generic box.

**Key points:**
- Use **generics**: `List<int>` instead of `ArrayList`, `Dictionary<int,..>` instead of `Hashtable`.
- Use generic interfaces: implement `IEquatable<T>`, `IComparable<T>` on structs; override `Equals`/`GetHashCode` in structs (the default `ValueType.Equals` uses **reflection and boxing**).
- Use **string interpolation** in .NET 6+ (`$"{i}"` uses interpolated string handlers, no boxing) instead of `string.Format("{0}", i)` / `string.Concat(object, ...)`.
- Use **generic constraints** (`where T : struct, IFoo`) instead of passing a struct as an interface parameter.
- Use `Enum.HasFlag` carefully (the JIT optimizes it in .NET Core 2.1+), and call `ToString()` on value types before concatenation.
- Detect boxing with **analyzers**, **profilers** (allocations view), or by looking for `box` IL instructions.

**Code example:**
```csharp
var bad  = new System.Collections.ArrayList(); bad.Add(5);  // boxes 5 into object
var good = new List<int>(); good.Add(5);                    // no boxing - stores int directly
string s = $"Value: {good[0]}";                             // .NET 6+ handler, no boxing
```

**Say this in the interview:**
> "Yes, mostly. I use generic collections like List of int instead of ArrayList, implement IEquatable of T on structs, use generic constraints instead of interface parameters, and use string interpolation in .NET 6 and later. Profilers and analyzers help me find the remaining box instructions."

### Q119. What effect does boxing and unboxing have on performance?

**In simple words:** Boxing **slows code down** and **uses more memory**, because each box is a new heap object that the GC must later clean.

**Real-life example:** Wrapping every single chocolate in its own box before putting it on the shelf. Slow, wasteful, and lots of boxes to throw away later.

**Key points:**
- Each boxing allocates a new heap object (at least **24 bytes on x64 for an `int`**), copies the value and later costs GC time.
- Unboxing adds a type check and a copy.
- Microsoft documents boxing as up to about **20 times slower** than a simple assignment, and unboxing up to about **4 times slower**.
- In a loop of millions of items (e.g. `ArrayList` of ints) you get slower execution, **more Gen0 collections** and higher memory use.
- A simple benchmark with `ArrayList` vs `List<int>` shows the difference clearly.

**Say this in the interview:**
> "Each box allocates at least 24 bytes on the heap for an int, copies the value and creates GC work later. Microsoft documents boxing as up to about 20 times slower than a plain assignment, and unboxing about 4 times slower. In big loops, like an ArrayList of ints, that means more Gen0 collections and more memory."

### Q120. Are string allocated on stack or heap?

**In simple words:** **On the heap.** `string` is a **reference type** (and is **immutable** - cannot change - and **sealed** - cannot be inherited). The variable holds a reference; the characters live in a heap object.

**Real-life example:** A printed book in a library (heap). You hold only the library card number (reference). You cannot edit the book; you can only print a new one.

**Key points:**
- String literals are **interned**: one shared instance per literal in the **intern pool** (on the heap), so `"abc"` used twice refers to the same object.
- Every "modification" creates a **new string**, so use `StringBuilder` for repeated concatenation.
- For stack-based text work without allocation, use `Span<char>` / `ReadOnlySpan<char>` with `stackalloc`. The span refers to stack memory, but it is **not** a `string`.

**Code example:**
```csharp
string a = "abc", b = "abc";
bool same = ReferenceEquals(a, b);        // true - literals are interned (one shared object)
Span<char> buf = stackalloc char[3];      // stack memory, no heap allocation (not a string)
```

**Say this in the interview:**
> "Strings are on the heap because string is an immutable, sealed reference type. Literals are interned, so identical literals share one object. For repeated changes I use StringBuilder, and for allocation-free work I use Span of char with stackalloc."

### Q121. How many stack and heaps are created for an application?

**In simple words:** **One stack per thread**, and **one managed heap per process** shared by all threads.

**Real-life example:** In an office, each employee (thread) has a personal desk (stack), but they all share one storeroom (heap).

**Key points:**
- A process with 10 threads has **10 stacks**.
- The single managed heap is logically divided into:
  - **Small Object Heap** (Gen0/1/2).
  - **Large Object Heap** (objects of **85,000 bytes or more**).
  - **Pinned Object Heap** (.NET 5+).
- With **Server GC**, there is one heap (and GC thread) **per logical CPU core**, still forming **one logical managed heap**. **Workstation GC** uses a single heap.
- (Old .NET Framework AppDomains shared the process GC heap; native code also uses separate native heaps.)

**Say this in the interview:**
> "There is one stack per thread and one managed heap per process, shared by all threads. The heap is split into the Small Object Heap, the Large Object Heap for objects of 85,000 bytes or more, and the Pinned Object Heap. With Server GC there is one heap per logical core, but it still acts as one logical heap."

### Q122. How are stack and heap memory deallocated?

**In simple words:**
- **Stack:** freed **automatically and immediately** when the method returns.
- **Heap:** freed **later, at an unknown time** by the **Garbage Collector**.

**Real-life example:** Stack = a hotel room that is cleared the moment you check out. Heap = a public park cleaned by a crew that comes by when it decides to.

**Key points:**
- **Stack:** **deterministic** (you know exactly when). The stack pointer moves back and the frame is gone. No GC involvement.
- **Heap:** **non-deterministic**. The GC finds objects **no longer reachable from roots** (live references such as locals, statics), reclaims them and **compacts** the heap (moves objects together to remove gaps).
- **Unmanaged resources** held by objects (files, connections) must be released with `Dispose` / finalizers (Part 12).

**Say this in the interview:**
> "Stack memory is freed deterministically when the method returns - the stack pointer just moves back. Heap memory is freed non-deterministically by the Garbage Collector, which reclaims unreachable objects and compacts the heap. Unmanaged resources still need Dispose or a finalizer."

### Q123. Who clears the heap memory?

**In simple words:** The **.NET Garbage Collector (GC)**, which is part of the **CLR**.

**Real-life example:** The cleaning staff of a building. You do not clean it yourself; they come automatically.

**Key points:** The GC runs automatically:
- When **Gen0 fills up**.
- When the **system is low on memory**.
- When **`GC.Collect()`** is called.
- See Q127 for details.

**Say this in the interview:**
> "The .NET Garbage Collector, which is part of the CLR. It runs automatically when Gen0 fills up or the system is low on memory, or when GC.Collect is called."

### Q124. Where is structure allocated Stack or Heap?

**In simple words:** A struct is a **value type**, so it is stored **inline wherever it is declared**. As a local it is on the stack; inside a class or array it is on the heap.

**Real-life example:** Water takes the shape of its container. A struct "lives" wherever its container lives.

**Key points:**
- **Local variable or parameter:** on the stack (or in registers).
- **Field of a class, element of an array, static field:** on the heap, inside that object/array.
- **Boxed** (cast to `object`/interface), **captured by a lambda**, or used **across `await`:** on the heap.
- Classic answer: "on the stack". Correct answer: "**the stack when it is a local; otherwise wherever its container lives**".
- Exception: a **`ref struct`** (like `Span<T>`) is **guaranteed never** to go to the heap.

**Code example:**
```csharp
struct Point { public int X; }
class Shape { public Point Origin; }     // Point lives on the heap, inside Shape

void Demo()
{
    Point local = new Point();           // local -> stack
    Point[] arr = new Point[10];         // array elements -> heap, inline in the array
}
```

**Say this in the interview:**
> "A struct is stored inline wherever it is declared. As a local or parameter it's on the stack; as a class field, array element or static it's on the heap inside its container; and it moves to the heap when boxed or captured. Only ref structs like Span of T are guaranteed to stay on the stack."

### Q125. Are structures copy byval or copy byref?

**In simple words:** **By value.** Assigning a struct, or passing it to a method, **copies all its fields**. Changing the copy does not change the original.

**Real-life example:** Photocopying a form. Writing on the photocopy does not change the original form.

**Key points:**
- To avoid copying large structs, pass them with **`in`** or **`ref`**.
- Mark them **`readonly struct`** so the compiler does not create **defensive copies** (hidden extra copies made to protect data).

**Code example:**
```csharp
struct Point { public int X; }
var a = new Point { X = 1 };
var b = a;   // full copy of a
b.X = 5;     // a.X is still 1
```

**Say this in the interview:**
> "Structs are copied by value - assignment or passing copies all fields, so changes on the copy don't affect the original. For large structs I pass them with in or ref and declare them readonly struct to avoid defensive copies."

### Q126. Can structures get created on Heap?

**In simple words:** Yes. A struct goes to the heap when it is **boxed**, or when it lives **inside** something that is on the heap.

**Real-life example:** Your wallet is normally in your pocket, but if you put it inside a suitcase in the hotel storeroom, it is now in the storeroom.

**Key points:** A struct is on the heap when it is:
- **Boxed** (`object o = myStruct;`, or cast to an interface).
- A **field of a class**.
- An **element of an array** (`Point[]`).
- A **static field**.
- **Captured** in a closure or an async state machine.
- See Q124. Only **`ref struct`** types cannot go on the heap.

**Code example:**
```csharp
interface IShape { }
struct Circle : IShape { }
IShape s = new Circle();   // cast to interface = boxed -> on the heap
```

**Say this in the interview:**
> "Yes. A struct ends up on the heap when it's boxed, for example cast to an interface, or when it's a class field, an array element, a static field, or captured in a closure or async method. Only ref struct types can never be on the heap."

---

[<- Back to Module 2 - .NET / C#](README.md)
