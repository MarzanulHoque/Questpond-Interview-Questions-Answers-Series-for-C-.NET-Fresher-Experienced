# Part 10 - Composition, Aggregation and Association

[<- Module 2 - .NET / C#](README.md)

### Q100. What are the different types of "USING/HAS A" relationship?

**In simple words:** Besides **"IS A"** (inheritance), objects can relate by **"USING / HAS A"**. There are three types, from weakest to strongest: **Association**, **Aggregation** and **Composition**.

**Real-life example:**
- A customer **uses** a taxi (association).
- A college **has** teachers, but teachers can move to another college (aggregation).
- A human **has** a heart, and the heart cannot live without the body (composition).

**Key points:**
1. **Association** - objects use each other, no ownership, independent lifetimes.
2. **Aggregation** - "has a" with **weak ownership**: a whole contains parts, but parts can exist without the whole.
3. **Composition** - "has a" with **strong ownership**: parts cannot exist without the whole; they die with it.

- Aggregation and composition are **special kinds of association**.

**Say this in the interview:**
> "Apart from IS-A inheritance, objects relate through USING or HAS-A relationships. From weakest to strongest they are association, aggregation and composition. Aggregation and composition are special kinds of association that add ownership."

### Q101. What is a composition relationship?

**In simple words:** Composition is a **strong "part-of"** relationship. The container **owns** the part, usually **creates** it, and the part **dies with** the container.

**Real-life example:** A house and its rooms. If you demolish the house, the rooms are gone too.

**Key points:**
- The whole controls the part's **lifetime**.
- Examples: `House` and `Room`, `Order` and `OrderLine`, `Customer` and its `Address` **value object** (an object defined only by its values).

**Code example:**
```csharp
public class Order
{
    private readonly List<OrderLine> _lines = new();   // created and owned by Order
    // Order creates the OrderLine itself - nobody outside holds it
    public void AddLine(string product, int qty) => _lines.Add(new OrderLine(product, qty));
}
public record OrderLine(string Product, int Qty);       // has no meaning without its Order
```

**Say this in the interview:**
> "Composition is a strong part-of relationship. The whole owns and usually creates the part, and the part's lifetime is tied to the whole. For example, an Order creates its OrderLines; delete the order and the lines go too."

### Q102. Explain Aggregation?

**In simple words:** Aggregation is a **weak "has-a"** relationship. The whole holds the parts, but the parts are **created elsewhere** and can **live without** the whole, or be **shared**.

**Real-life example:** A department has employees. If the department closes, the employees still exist and can join another department.

**Key points:**
- Parts are usually **passed in** from outside.
- Examples: `Department` and `Employee`, `Team` and `Player`, `Playlist` and `Song`.

**Code example:**
```csharp
public class Department
{
    private readonly List<Employee> _employees = new();   // only holds references
    public void Add(Employee e) => _employees.Add(e);     // employee created outside, passed in
}
```

**Say this in the interview:**
> "Aggregation is a weak has-a relationship. The whole holds references to parts that are created elsewhere and can outlive it or be shared. A Department has Employees, but closing the department doesn't delete the employees."

### Q103. Explain Association?

**In simple words:** Association is the **most general** relationship. Two objects **know about or use each other**. Nobody owns anybody, and they live independently.

**Real-life example:** A doctor treats a patient. The doctor does not own the patient, and both exist on their own.

**Key points:**
- Can be **one-to-one, one-to-many, many-to-many**.
- Can be **unidirectional** (one knows the other) or **bidirectional** (both know each other).
- Examples: `Teacher` and `Student`, `Doctor` and `Patient`, a class using a logger passed to a method.

**Code example:**
```csharp
public class Doctor
{
    // Doctor only uses the patient during this call; owns nothing
    public void Treat(Patient p) { /* uses the patient, owns nothing */ }
}
```

**Say this in the interview:**
> "Association is the most general relationship: two objects know or use each other, with no ownership and independent lifetimes. A Doctor treating a Patient is a good example. It can be one-to-one, one-to-many or many-to-many, and one-way or two-way."

### Q104. Differentiate between Composition vs Aggregation vs Association?

**In simple words:** All three are "uses/has" relationships. The difference is **how strong the ownership is** and **whether the part dies with the whole**.

**Real-life example:** Doctor-Patient (just uses), Department-Employee (holds, but employee survives), House-Room (owns, room dies with house).

| | Association | Aggregation | Composition |
|---|---|---|---|
| Relationship | "uses" / "knows" | "has a" (weak) | "part of" / "owns a" (strong) |
| Ownership | None | Weak, whole holds the parts | Strong, whole owns the parts |
| Lifetime | Independent | Parts outlive the whole | Parts die with the whole |
| Sharing | Yes | Parts can be shared | A part belongs to one whole only |
| Who creates the part | Either | Usually outside, passed in | Usually the whole |
| Example | Doctor - Patient | Department - Employee | House - Room |
| UML | Plain line / arrow | Hollow diamond | Filled diamond |

**Say this in the interview:**
> "Association means objects just use each other with no ownership. Aggregation is a weak has-a, where parts can outlive the whole, like Department and Employee. Composition is strong ownership, where parts die with the whole, like House and Room. In UML, aggregation is a hollow diamond and composition is a filled diamond."

**Tip:** Ask one question: "If I delete the whole, does the part die too?" Yes = composition. No = aggregation.

### Q105. UML Symbols for Composition, Aggregation and Association

**In simple words:** **UML** (Unified Modeling Language) is a standard way to draw class diagrams. Each relationship has its own line or symbol.

**Real-life example:** Like road signs - a diamond shape tells you the type of relationship at a glance, just as a sign shape tells you "stop" or "yield".

| Relationship | UML notation |
|---|---|
| Association | Solid line; an open arrow head shows navigation direction |
| Aggregation | Solid line with a **hollow (empty) diamond** at the whole's end |
| Composition | Solid line with a **filled (black) diamond** at the whole's end |
| (For contrast) Inheritance | Solid line with a hollow triangle pointing to the parent |
| (For contrast) Dependency | Dashed line with an open arrow |

```
Doctor ---------> Patient          (association)
Department <>---- Employee         (aggregation, hollow diamond)
House <*>-------- Room             (composition, filled diamond)
```

**Key point:** The diamond always sits on the **container's (the whole's) side**.

**Say this in the interview:**
> "Association is a plain solid line, with an arrow for direction. Aggregation uses a hollow diamond and composition a filled diamond, always on the whole's side. For contrast, inheritance is a hollow triangle and dependency is a dashed arrow."

---

[<- Back to Module 2 - .NET / C#](README.md)
