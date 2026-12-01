# Part 2: ES6 and JavaScript Functions

[<- Module 6 - JavaScript](README.md)

### Q36. What is class in ES6?

**In simple words:** An ES6 `class` is a **template for creating objects**. It is a cleaner way to write what JavaScript already did with constructor functions and prototypes.

**Real-life example:** A class is a **cookie cutter**. Each cookie you cut (each object) has the same shape but can have its own decoration (its own data).

**How it works / key points:**
- It is **syntactic sugar**: nicer syntax, same old machinery (constructor functions + prototypes) underneath.
- It supports `constructor`, methods, `static` members (belong to the class, not each object), getters/setters, `extends`/`super`, and **private fields** (`#field`, added in ES2022).
- Class bodies always run in **strict mode**.
- Class declarations are hoisted but sit in the **TDZ** (you cannot use them before the line where they are declared).

**Code example:**
```js
class Employee {
  #salary;                               // private field - hidden from outside
  static company = "Acme";               // static - shared by the class itself
  constructor(name, salary) {            // runs when we call new Employee(...)
    this.name = name;
    this.#salary = salary;
  }
  get annual() { return this.#salary * 12; }   // getter - read like a property
  describe() { return `${this.name} @ ${Employee.company}`; }
}
const e = new Employee("Ravi", 1000);
console.log(e.describe());    // "Ravi @ Acme"
console.log(e.annual);        // 12000
console.log(typeof Employee); // "function" - still a function underneath
```

**Say this in the interview:**
> "An ES6 class is a template for creating objects and is syntactic sugar over constructor functions and prototypes. It supports a constructor, methods, static members, getters and setters, inheritance with `extends` and `super`, and private `#fields`. Class bodies are always strict, and `typeof` a class is still `"function"`."

### Q37. So with class Keyword does it imply JavaScript is a OOP language?

**In simple words:** JavaScript was **already object-oriented** before ES6. But it is **prototype-based**, not class-based like C# or Java. The `class` keyword did not change how it works inside.

**Real-life example:** Putting a new **front door** on an old house. The entrance looks modern, but the rooms inside (prototypes) are the same.

**How it works / key points:**
- It supports the 4 **OOP pillars**:
  - **Encapsulation** (hiding data) - via closures and `#private`.
  - **Inheritance** - via the prototype chain and `extends`.
  - **Polymorphism** (same method name, different behavior) - via method overriding.
  - **Abstraction** (showing only what is needed).
- It is **multi-paradigm**: OOP, functional and procedural styles all work.
- Classes are functions; their methods live on `ClassName.prototype`.

**Code example:**
```js
class A { hi() { return "hi"; } }
console.log(typeof A);                                       // "function"
console.log(Object.getPrototypeOf(new A()) === A.prototype); // true - prototypes underneath
```

**Say this in the interview:**
> "JavaScript was object-oriented even before ES6, but it is prototype-based rather than class-based like Java or C#. The `class` keyword is sugar over prototypes - a class is still a function and its methods live on its prototype. It supports encapsulation, inheritance, polymorphism and abstraction, and it is multi-paradigm, so functional and procedural styles work too."

### Q38. Differentiate between class and normal function?

**In simple words:** Both can create objects with `new`. But a class is **stricter**: you must use `new`, you cannot use it before its line, it is always in strict mode, and its methods are hidden from loops.

**Real-life example:** A normal function is a **general-purpose tool** you can use any way. A class is a **machine with a safety lock**: it only works the proper way.

| Aspect | Class | Constructor / normal function |
|---|---|---|
| Called without `new` | TypeError | Allowed (`this` = global object or `undefined`) |
| Hoisting | Hoisted but in TDZ (not usable early) | Declaration fully hoisted |
| Strict mode | Always | Only if you turn it on |
| Methods | On prototype, hidden from `for...in` (non-enumerable) | Added to `prototype` by hand (shown in loops) |
| Inheritance | `extends` / `super` | `Object.create` + `Parent.call(this)` |
| Private members | `#field` | Closures only |

**Code example:**
```js
function F() {}
class C {}
F();   // OK - a normal function can be called directly
C();   // TypeError: Class constructor C cannot be invoked without 'new'
```

**Say this in the interview:**
> "Both can construct objects, but a class is stricter. It must be called with `new`, it is in the Temporal Dead Zone until declared, its body is always strict, and its methods are non-enumerable. Classes also give built-in `extends`, `super` and private `#fields`, while with functions I wire inheritance manually with `Object.create`."

### Q39. What is a Arrow function?

**In simple words:** An arrow function (ES6) is a **short way to write a function** using `=>`. It does not have its own `this`; it borrows it from the code around it.

**Real-life example:** It is like **shorthand notes**. "Add a and b" becomes `(a, b) => a + b`.

**How it works / key points:**
- It has no own `this`, `arguments`, `super` or `new.target`. It takes them **lexically**, meaning from the surrounding code where it was written.
- One expression body = **implicit return** (no `return` keyword needed).
- One parameter = parentheses are optional.
- To return an object directly, wrap it in `( )`.
- A body with `{ }` needs an explicit `return`.

**Code example:**
```js
const add = (a, b) => a + b;              // implicit return
const square = x => x * x;                // single param, no parens needed
const makeObj = () => ({ id: 1 });        // wrap object literal in ()
const log = msg => { console.log(msg); }; // block body needs explicit return

console.log(add(2, 3));  // 5
console.log(square(4));  // 16
console.log(makeObj());  // { id: 1 }
```

**Say this in the interview:**
> "An arrow function is a concise ES6 function expression written with `=>`. It does not have its own `this`, `arguments`, `super` or `new.target` - it inherits them lexically from the surrounding scope. With a single expression it returns the value implicitly."

**Common mistake / tip:** `() => { id: 1 }` returns `undefined`, because the braces are read as a function body. Write `() => ({ id: 1 })`.

### Q40. Why do we use Arrow function?

**In simple words:** Two reasons: **shorter code**, and mainly **lexical `this`**. A callback inside a method automatically uses the method's `this`.

**Real-life example:** A **personal assistant** who always works for the same boss who hired them, no matter who passes them a task.

**How it works / key points:**
- No more `var self = this` or `.bind(this)` tricks.
- Great for short callbacks like `map`, `filter`, and timers.

**Code example:**
```js
class Timer {
  constructor() { this.seconds = 0; }
  start() {
    setTimeout(() => {
      this.seconds++;              // 'this' is the Timer instance (borrowed from start)
      console.log(this.seconds);   // 1
    }, 0);
  }
}
new Timer().start();

console.log([1, 2, 3].map(n => n * 2)); // [2, 4, 6] - concise callbacks
```

Note: the `map` line prints **first**, because the `setTimeout` callback runs later (see Part 3).

**Say this in the interview:**
> "I use arrow functions for shorter syntax and, more importantly, for lexical `this`. Inside a method, an arrow callback automatically uses the method's `this`, so I do not need `var self = this` or `.bind(this)`."

### Q41. Differentiate between Arrow vs Normal Function?

**In simple words:** Arrow functions are short and **borrow `this`** from outside. Normal functions get `this` from **how they are called**, and they support `arguments` and `new`.

**Real-life example:** A normal function is a **freelancer**: they work for whoever calls them. An arrow function is a **permanent employee**: always works for the company that created them.

| Feature | Normal function | Arrow function |
|---|---|---|
| `this` | Changes with how it is called | Taken from the surrounding code |
| `call`/`apply`/`bind` can change `this` | Yes | No |
| `arguments` object | Yes | No (use rest `...args`) |
| Can be used with `new` | Yes | No (TypeError) |
| Has a `prototype` property | Yes | No |
| Hoisting | Declarations are hoisted | Follows the variable rules (`const` = TDZ) |
| Good as an object method | Yes | Usually no |

**Code example:**
```js
const obj = {
  name: "Obj",
  normal: function () { return this.name; }, // this = obj (called as obj.normal())
  arrow: () => this?.name                    // this = outer scope, NOT obj
};
console.log(obj.normal()); // "Obj"
console.log(obj.arrow());  // not "Obj" - this = outer scope (undefined in a module)

function f() { return arguments.length; }  // normal function has arguments
const g = (...args) => args.length;        // arrow uses rest parameters instead
console.log(f(1, 2, 3), g(1, 2, 3)); // 3 3
```

**Say this in the interview:**
> "A normal function has a dynamic `this` that depends on the call site, and it supports `arguments`, `new` and a `prototype`. An arrow function has a lexical `this` that `call`, `apply` or `bind` cannot change, has no `arguments` - I use rest parameters instead - and cannot be a constructor. So I use arrows for callbacks and normal functions for object methods."

**Common mistake / tip:** Do not use an arrow function as an object method if it needs `this` to be the object.

### Q42. Does Arrow function create its own this?

**In simple words:** **No.** An arrow function has no `this` of its own. It uses the `this` of the place where it was **written**, and nothing can change it.

**Real-life example:** A **mirror**. It has no face of its own; it shows whoever stands in front of it - the surrounding scope.

**How it works / key points:**
- It captures `this` from the **enclosing lexical scope** (the code around it).
- `call`, `apply` and `bind` cannot change it.

**Code example:**
```js
"use strict";
const person = {
  name: "Asha",
  hobbies: ["music", "chess"],
  showNormal() {
    this.hobbies.forEach(function (h) {
      console.log(this?.name, h);  // undefined music / undefined chess
    });                            // (own 'this' = undefined in strict mode)
  },
  showArrow() {
    this.hobbies.forEach(h => {
      console.log(this.name, h);   // Asha music / Asha chess
    });                            // ('this' borrowed from showArrow)
  }
};
person.showNormal();
person.showArrow();

const arrow = () => this;
console.log(arrow.call({ x: 1 }) === this); // true - call() is ignored
```

**Say this in the interview:**
> "No, an arrow function does not create its own `this`. It captures `this` from the enclosing lexical scope where it is defined, and `call`, `apply` or `bind` cannot change it. That is why an arrow callback inside a method correctly sees the object, while a normal function callback gets its own `this`, which is `undefined` in strict mode."

---

[<- Back to Module 6 - JavaScript](README.md)
