# Part 2: ViewChild, ViewChildren and Content Projection (Q26-Q31)

[<- Module 3 - Angular](README.md)

### Q26. Explain ViewChild and ViewChildren?

**In simple words:** `@ViewChild` lets your component class grab **one** element, directive or child component from its own template. `@ViewChildren` grabs **all** matching ones as a list called a **`QueryList`**.

**Real-life example:** A teacher in a classroom. `@ViewChild` is calling one student by name: "Ravi, come here." `@ViewChildren` is "All students wearing red, stand up."

**How it works / key points:**
- You can search by a **template reference variable** name (`'nameBox'`) or by a type (`AddressComponent`).
- **`ElementRef`** wraps a real DOM element; use `.nativeElement` to reach it.
- **`QueryList`** is a live list. Its `changes` Observable tells you when items are added or removed.
- The results are ready in **`ngAfterViewInit`**. You can read them in `ngOnInit` only with `{ static: true }`, and only if the element is **not** inside `@if`/`*ngIf`.
- Signal-based alternatives (v17.2+): `viewChild()`, `viewChildren()`.

**Code example:**
```typescript
@Component({
  template: `
    <input #nameBox>                                       <!-- #nameBox = a name we can query -->
    <app-address></app-address>
    @for (p of phones; track p) { <app-phone [number]="p"></app-phone> }`
})
export class CustomerComponent implements AfterViewInit {
  @ViewChild('nameBox') nameBox!: ElementRef<HTMLInputElement>;    // one element, found by name
  @ViewChild(AddressComponent) address!: AddressComponent;         // one child component, found by type
  @ViewChildren(PhoneComponent) phoneList!: QueryList<PhoneComponent>; // all PhoneComponents

  ngAfterViewInit() {                                    // queries are available from here
    this.nameBox.nativeElement.focus();                  // put the cursor in the input
    this.address.validate();                             // call a method on the child component
    this.phoneList.changes.subscribe(list => console.log(list.length)); // react when the list changes
  }
}
```

**Say this in the interview:**
> "`@ViewChild` gives the component class a reference to a single element, directive or child component in its own template, and `@ViewChildren` gives a `QueryList` of all matches. The results are ready in `ngAfterViewInit`, or in `ngOnInit` with `static: true` if the element isn't inside an `@if`. In Angular 17.2+ I can also use the signal versions `viewChild()` and `viewChildren()`."

**Common mistake:** Reading a `@ViewChild` in the constructor or `ngOnInit` and getting `undefined`.

---

### Q27. Why do we need Template reference variables?

**In simple words:** A **template reference variable** (`#name`) gives a name to an element, component or directive inside the HTML. You can then use that name elsewhere in the template, or reach it from the class with `@ViewChild`.

**Real-life example:** Giving nicknames to kids on a playground. Instead of "the boy in the blue shirt near the slide", you just say "Sam".

**How it works / key points:**
- `#phone` on an `<input>` points to that input element.
- `#f="ngForm"` points to the **`ngForm` directive instance**, not the plain `<form>` element. This gives you form state like `f.valid`.
- Common uses:
  - Read input values without two-way binding.
  - Reference child components.
  - Access `ngForm`/`ngModel` state for validation (see Q63).

**Code example:**
```html
<input #phone placeholder="phone">                     <!-- name the input "phone" -->
<button (click)="call(phone.value)">Call</button>      <!-- use its value directly in the template -->

<form #f="ngForm"> ... {{ f.valid }} </form>            <!-- f = the ngForm directive; show if form is valid -->
```
```typescript
@ViewChild('phone') phoneInput!: ElementRef;             // access the same input from the class
```

**Say this in the interview:**
> "A template reference variable, written with `#`, gives a name to a DOM element, component or directive inside the template. I can use it elsewhere in the template, like passing `phone.value` to a click handler, or query it from the class with `@ViewChild`. With `#f="ngForm"` I get the form directive itself, so I can check `f.valid`."

---

### Q28. What is Content Projection?

**In simple words:** **Content projection** lets a parent component pass HTML **into** a child component. The child shows that HTML wherever it places `<ng-content>`. It is how you build reusable wrappers like cards, modals and panels.

**Real-life example:** A picture frame. The frame (child component) gives the border and style. You (the parent) choose which photo goes inside it.

**How it works / key points:**
- `<ng-content>` is a **placeholder** in the child template.
- Whatever HTML the parent puts between the child's tags appears at that placeholder.
- Older names for this idea: **"transclusion"** (AngularJS) or **"slots"** (Web Components / Vue).

**Code example:**
```typescript
@Component({
  selector: 'app-card',
  template: `<div class="card"><ng-content></ng-content></div>` // parent's content goes here
})
export class CardComponent {}
```
```html
<!-- Parent template: everything inside <app-card> is projected into the card -->
<app-card>
  <h3>Customer</h3>
  <p>Projected from the parent</p>
</app-card>
```

**Say this in the interview:**
> "Content projection lets a parent pass HTML content into a child component, and the child renders it where it places `<ng-content>`. I use it to build reusable wrapper components like cards, modals and panels. It's similar to transclusion in AngularJS or slots in other frameworks."

---

### Q29. Explain Content projection Slot?

**In simple words:** **Multi-slot projection** means the child has **several** `<ng-content select="...">` tags. Each one picks a different piece of the parent's content and puts it in a different place.

**Real-life example:** A lunch box with compartments. Rice goes in one section, curry in another, dessert in the third. Anything extra goes in the main section.

**How it works / key points:**
- The `select` attribute takes a **CSS selector**:
  - attribute: `[card-title]`
  - class: `.body`
  - element: `app-card-footer`
- An `<ng-content>` with **no** `select` is the **default slot** - it catches everything that did not match.
- Use **`ngProjectAs`** when a wrapper element needs to match a different selector than its own.

**Code example:**
```html
<!-- card.component.html -->
<div class="card">
  <header><ng-content select="[card-title]"></ng-content></header>     <!-- elements with card-title attribute -->
  <section><ng-content select=".body"></ng-content></section>          <!-- elements with class "body" -->
  <footer><ng-content select="app-card-footer"></ng-content></footer>  <!-- <app-card-footer> elements -->
  <ng-content></ng-content>   <!-- default slot: everything not matched -->
</div>
```
```html
<!-- Parent: each piece lands in its matching slot -->
<app-card>
  <h3 card-title>Order #100</h3>
  <div class="body">Order details</div>
  <app-card-footer>Total: 500</app-card-footer>
</app-card>
```

**Say this in the interview:**
> "Multi-slot content projection uses several `<ng-content select>` tags so different pieces of projected content go to different places in the child template. The `select` attribute accepts CSS selectors - element, attribute or class - and an `<ng-content>` without `select` is the default slot. If a wrapper must match a different selector, I use `ngProjectAs`."

---

### Q30. What is ContentChild and ContentChildren?

**In simple words:** `@ContentChild` and `@ContentChildren` find elements or components that the **parent projected** into your component through `<ng-content>`. `@ViewChild` looks at your **own** template instead.

**Real-life example:** A gift box. `ViewChild` is looking at the box's own wrapping paper (made by you). `ContentChild` is looking at the gift someone else put inside it.

**How it works / key points:**
- `@ContentChild` returns the **first** match.
- `@ContentChildren` returns a **`QueryList`** of all matches.
- Results are ready in **`ngAfterContentInit`**.
- Signal versions: `contentChild()`, `contentChildren()`.

**Code example:**
```typescript
@Component({ selector: 'app-tabs', template: `<ng-content></ng-content>` })
export class TabsComponent implements AfterContentInit {
  @ContentChild('header') header!: ElementRef;                 // the projected element named #header
  @ContentChildren(TabComponent) tabs!: QueryList<TabComponent>; // all projected <app-tab> components

  ngAfterContentInit() {                 // projected content is available from here
    this.tabs.first.active = true;       // make the first tab active
  }
}
```
```html
<!-- Parent: projects a header and two tabs into <app-tabs> -->
<app-tabs>
  <h2 #header>Settings</h2>
  <app-tab title="General"></app-tab>
  <app-tab title="Security"></app-tab>
</app-tabs>
```

**Say this in the interview:**
> "`@ContentChild` and `@ContentChildren` query elements or components that were projected into my component through `<ng-content>` by the parent, while ViewChild queries my component's own template. They are ready in `ngAfterContentInit`. A typical use is a tabs component that finds all projected tab components. The signal versions are `contentChild()` and `contentChildren()`."

---

### Q31. ViewChild vs ViewChildren vs ContentChild vs ContentChildren?

**In simple words:** **"View"** queries look inside the component's **own template**. **"Content"** queries look at content **projected in by the parent**. The **singular** forms return the first match; the **plural** forms return a `QueryList` of all matches.

**Real-life example:** In your own house: "View" = furniture you bought yourself. "Content" = items guests brought in. "Child" = one item; "Children" = all items.

**How it works / key points:**

| | Where it looks | What you get | Ready in |
|---|---|---|---|
| `@ViewChild` | Own template | First match | `ngAfterViewInit` |
| `@ViewChildren` | Own template | `QueryList` (all matches) | `ngAfterViewInit` |
| `@ContentChild` | Content projected by parent (`<ng-content>`) | First match | `ngAfterContentInit` |
| `@ContentChildren` | Content projected by parent | `QueryList` (all matches) | `ngAfterContentInit` |

**Say this in the interview:**
> "View queries look into the component's own template, and Content queries look into content projected from the parent through `<ng-content>`. The singular forms return the first match and the plural forms return a `QueryList`. View queries are ready in `ngAfterViewInit`, and Content queries in `ngAfterContentInit`."

**Tip:** Remember it as "View = mine, Content = given to me".

---

[<- Back to Module 3 - Angular](README.md)
