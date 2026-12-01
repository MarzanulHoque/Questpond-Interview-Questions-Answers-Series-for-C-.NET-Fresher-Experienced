# Part 3: Component Lifecycle (Q32-Q34)

[<- Module 3 - Angular](README.md)

### Q32. Explain the importance of Component life cycle?

**In simple words:** Angular **creates**, **shows**, **updates** and **destroys** components. At each of these moments, Angular calls special methods called **lifecycle hooks**. You put your code in the right hook so it runs at the right time.

**Real-life example:** A shop's day. Open the shutters (create), set up the shelves (init), restock when items sell (changes), and switch off lights and lock up at night (destroy). Each job has its proper time.

**How it works / key points:**
- **Set up data** after inputs arrive -> `ngOnInit`.
- **React to `@Input` changes** -> `ngOnChanges`.
- **Work with the DOM or child components** after they are shown -> `ngAfterViewInit`.
- **Prevent memory leaks** - unsubscribe, clear timers -> `ngOnDestroy`. A **memory leak** is memory that is never freed because something still holds on to it.

**Say this in the interview:**
> "Angular creates, renders, updates and destroys components, and lifecycle hooks are methods it calls at those moments so I can run code at the right time. I load data in `ngOnInit` after inputs are set, react to input changes in `ngOnChanges`, access child views in `ngAfterViewInit`, and clean up subscriptions and timers in `ngOnDestroy` to avoid memory leaks."

---

### Q33. Explain events and sequence of component life cycle?

**In simple words:** The hooks run in this order: constructor -> `ngOnChanges` -> `ngOnInit` -> `ngDoCheck` -> `ngAfterContentInit` -> `ngAfterContentChecked` -> `ngAfterViewInit` -> `ngAfterViewChecked` -> (the "check" hooks repeat on every change detection) -> `ngOnDestroy`.

**Real-life example:** Moving into a new flat. Sign the lease (constructor), get the keys and details (ngOnChanges / ngOnInit), friends bring boxes in (content init), you arrange the furniture (view init), you keep tidying daily (checked hooks), and finally you move out (destroy).

**How it works / key points:**
- **Change detection** = Angular checking whether data changed and the screen needs updating.
- **Projected content** = HTML passed in from the parent through `<ng-content>`.

| Hook | When it runs | How many times |
|---|---|---|
| `constructor` | Class object is created (DI happens here) | Once |
| `ngOnChanges(changes)` | Before `ngOnInit`, and whenever an `@Input` reference changes | Many |
| `ngOnInit` | After the first `ngOnChanges`; inputs are now set | Once |
| `ngDoCheck` | On every change detection run (for your own custom checks) | Many |
| `ngAfterContentInit` | After projected content is set up | Once |
| `ngAfterContentChecked` | After projected content is checked | Many |
| `ngAfterViewInit` | After the component's view and child views are set up | Once |
| `ngAfterViewChecked` | After the view and child views are checked | Many |
| `ngOnDestroy` | Just before the component is removed | Once |

**Code example:**
```typescript
export class CustomerComponent implements OnChanges, OnInit, OnDestroy {
  @Input() customerId!: number;                       // value comes from the parent
  ngOnChanges(c: SimpleChanges) {                     // runs when customerId changes
    console.log(c['customerId'].previousValue, c['customerId'].currentValue); // old and new value
  }
  ngOnInit() { this.load(); }                         // inputs are ready - load data once
  ngOnDestroy() { this.sub?.unsubscribe(); }          // clean up before the component is removed
}
```

- Newer additions:
  - `afterNextRender` / `afterRender` (renamed `afterEveryRender`) - run code after Angular has updated the DOM.
  - `DestroyRef` - register cleanup code without writing `ngOnDestroy`.

**Say this in the interview:**
> "The order is constructor, `ngOnChanges`, `ngOnInit`, `ngDoCheck`, `ngAfterContentInit`, `ngAfterContentChecked`, `ngAfterViewInit`, `ngAfterViewChecked`, and finally `ngOnDestroy`. `ngOnInit`, the two Init hooks after it and `ngOnDestroy` run once; `ngOnChanges`, `ngDoCheck` and the Checked hooks run many times. Newer Angular also has `afterNextRender` for DOM work and `DestroyRef` for cleanup."

**Common mistake:** Expecting `ngOnChanges` to fire when you change a property **inside** an input object. It fires only when the **reference** changes (a new object).

---

### Q34. constructor vs ngOnInit()?

**In simple words:** The **constructor** is a normal TypeScript/class feature. Use it only for dependency injection and simple defaults. **`ngOnInit`** is an Angular hook that runs **after** Angular sets the input values. Put your setup logic and data loading there.

**Real-life example:** The constructor is the day you hire an employee and hand them their tools. `ngOnInit` is their first working day, after they have received their assignment (inputs). You would not ask them to start work before they know the task.

**How it works / key points:**

| | constructor | ngOnInit |
|---|---|---|
| Owned by | TypeScript/JavaScript | Angular |
| Runs when | The class object is created | After the first `ngOnChanges` (inputs are set) |
| `@Input` values available? | No | Yes |
| Use it for | Injecting dependencies, very simple defaults | HTTP calls, subscriptions, logic that needs inputs |
| Testing | Heavy logic here makes tests hard | Easy to control in tests |

**Code example:**
```typescript
constructor(private svc: CustomerService) {}             // DI only - inputs are NOT ready yet
ngOnInit() {
  this.svc.get(this.customerId)                          // customerId (an @Input) is ready now
    .subscribe(c => this.customer = c);                  // load the customer and store it
}
```

**Say this in the interview:**
> "The constructor is a TypeScript feature used for dependency injection and simple field defaults. `ngOnInit` is an Angular lifecycle hook that runs after Angular has set the input properties, so that's where I put initialisation logic like HTTP calls. Keeping the constructor light also makes the component easier to test."

**Common mistake:** Calling an API with an `@Input` value inside the constructor - the value is still `undefined`.

---

[<- Back to Module 3 - Angular](README.md)
