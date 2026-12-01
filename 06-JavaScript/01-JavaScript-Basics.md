# Part 1: JavaScript Basics

[<- Module 6 - JavaScript](README.md)

### Q1. Why do we call JavaScript as dynamic language?

**In simple words:** In JavaScript, a variable does not have a fixed type. The **value** has the type, and JavaScript decides it while the program runs. The same variable can hold a number now and a string later.

**Real-life example:** Think of a variable as a **box with a label**. In some languages the box says "only shoes". In JavaScript the box is a plain box. Today you put shoes in it, tomorrow books, and nobody complains.

**How it works / key points:**
- **Dynamically typed:** you never write the type. Type checking happens at **runtime** (while the code runs), not at **compile time** (before it runs).
- **Objects can change shape:** you can add or delete properties at any time. An object is a mutable "bag" of properties.
- **Functions are first-class values:** you can store a function in a variable, pass it to another function, or return it.
- Code can also be evaluated at runtime, which is another reason we call it "dynamic".

**Code example:**
```js
let x = 10;        // x holds a number
x = "ten";         // now the same x holds a string
x = { v: 10 };     // now it holds an object
x.extra = true;    // we add a new property while the program runs
console.log(typeof x, x); // object { v: 10, extra: true }
```

**Say this in the interview:**
> "JavaScript is a dynamic language because it is dynamically typed. The type belongs to the value, not the variable, and it is decided at runtime, so one variable can hold different types over time. Objects are also dynamic: I can add or remove properties at runtime, and functions are first-class values."

**Common mistake / tip:** Dynamic does not mean "no types". Every value still has a type; the variable just is not locked to one.

### Q2. How does JavaScript determine data types?

**In simple words:** JavaScript looks at the **value** you assign and decides the type from it. You never declare the type yourself.

**Real-life example:** A shop assistant does not ask you "is this a coin or a note?". They just look at what you hand over and know.

**How it works / key points:**
- This is **type inference by value**: every value carries its own hidden type tag.
- `let a = 5` gives a number; `let a = "5"` gives a string; `let a = [5]` gives an object (an array).
- Some operators change types automatically. This is called **type coercion** (JavaScript converts one type to another for you).
  - `"5" * 2` gives `10` (string turned into a number).
  - `"5" + 2` gives `"52"` (number turned into a string).

**Code example:**
```js
let v = 42;      console.log(typeof v); // "number"
v = "42";        console.log(typeof v); // "string" - type follows the new value
console.log("5" * 2); // 10   (* converts the string to a number)
console.log("5" + 2); // "52" (+ with a string joins text)
```

**Say this in the interview:**
> "JavaScript decides the type at runtime from the value that is assigned, not from a declaration. Each value carries its own type. Operators can also trigger implicit type coercion, for example `"5" * 2` is `10` but `"5" + 2` is `"52"`."

**Common mistake / tip:** Remember that `+` prefers strings, while `-`, `*`, `/` always convert to numbers.

### Q3. What is typeof?

**In simple words:** `typeof` is an operator that tells you the type of a value. It always returns the answer as a **string**, like `"number"`.

**Real-life example:** It is like a label printer. You hold up any item and it prints a sticker saying what kind of item it is.

**How it works / key points:**
- It is a **unary operator** (it works on one value): `typeof value`.
- Most results are what you expect. Two surprises: `null` gives `"object"`, and arrays also give `"object"`.

| Expression | Result |
|---|---|
| `typeof 1` | `"number"` |
| `typeof "a"` | `"string"` |
| `typeof true` | `"boolean"` |
| `typeof undefined` | `"undefined"` |
| `typeof null` | `"object"` (historic bug) |
| `typeof {}` / `typeof []` | `"object"` |
| `typeof function(){}` | `"function"` |
| `typeof Symbol()` | `"symbol"` |
| `typeof 10n` | `"bigint"` |

- `typeof undeclaredVar` returns `"undefined"` and does **not** throw an error.
- Exception: a `let`/`const` variable still in the **TDZ** (Temporal Dead Zone, the time before its declaration line runs) **does** throw.

**Say this in the interview:**
> "`typeof` is a unary operator that returns a string naming the type of a value, such as `"number"`, `"string"` or `"function"`. It has two well-known quirks: `typeof null` is `"object"` because of an old bug, and arrays also return `"object"`. It is safe on undeclared variables, but it throws for `let` or `const` in the Temporal Dead Zone."

**Common mistake / tip:** Do not use `typeof` to check for arrays or `null`. Use `Array.isArray()` and `=== null`.

### Q4. How to check data type in JavaScript?

**In simple words:** Use `typeof` for simple values and functions. For objects, use more specific checks, because `typeof` says `"object"` for many different things.

**Real-life example:** `typeof` tells you "this is a vehicle". To know if it is a car or a truck, you need a closer look, like reading the number plate.

**How it works / key points:**
- `typeof` - good for **primitives** (simple values like numbers and strings) and functions.
- `Array.isArray(x)` - is it an array?
- `x instanceof Date` - was it created from that class/constructor?
- `x === null` - the only reliable null check.
- `Object.prototype.toString.call(x)` - gives a precise tag like `"[object Array]"`.
- `Number.isNaN(x)` - checks for `NaN` ("Not a Number"), whose `typeof` is, surprisingly, `"number"`.

**Code example:**
```js
console.log(typeof "hi");                          // "string"
console.log(Array.isArray([1, 2]));                // true
console.log(new Date() instanceof Date);           // true
console.log(null === null);                        // true (only reliable null check)
console.log(Object.prototype.toString.call([]));   // "[object Array]"
console.log(Object.prototype.toString.call(null)); // "[object Null]"
console.log(Number.isNaN(NaN));                    // true (typeof NaN is "number")
```

**Say this in the interview:**
> "I use `typeof` for primitives and functions. For objects I use specific checks: `Array.isArray` for arrays, `instanceof` for class instances, `=== null` for null, and `Object.prototype.toString.call` when I need an exact type tag. For NaN I use `Number.isNaN`."

### Q5. What are different datatypes in JavaScript?

**In simple words:** JavaScript has **8 types**. Seven are simple values called **primitives**. The eighth is **object**, which covers everything else.

**Real-life example:** Primitives are like **photocopies**: when you give one away, the other person gets their own copy. Objects are like a **shared Google Doc link**: if you share the link and they edit it, you see the change too.

**How it works / key points:**
- **7 primitives:** `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`.
- **1 non-primitive:** `object` (arrays, functions, dates, maps and more are all objects).
- Primitives are **immutable** (cannot be changed in place) and are copied and compared **by value**.
- Objects are copied and compared **by reference** (by their address in memory).

**Code example:**
```js
let a = { n: 1 }, b = a;     // b gets the SAME object reference as a
b.n = 2;                     // change through b...
console.log(a.n);            // 2 (...a sees it, same object)
console.log({} === {});      // false (two different objects)
console.log("a" === "a");    // true (primitives compared by value)
```

**Say this in the interview:**
> "JavaScript has eight data types: seven primitives - string, number, bigint, boolean, undefined, null and symbol - and one non-primitive, object, which includes arrays and functions. Primitives are immutable and compared by value, while objects are compared and copied by reference."

**Common mistake / tip:** `const obj = {}` does not make the object unchangeable. It only stops you from pointing `obj` at a different object.

### Q6. Explain Undefined Data types?

**In simple words:** `undefined` means "this has no value yet". JavaScript sets it **automatically** when something is missing.

**Real-life example:** A new employee's desk with an empty name plate. The desk exists, but nobody has written a name on it yet.

**How it works / key points:** JavaScript gives you `undefined` when:
- A variable is declared but not assigned.
- A function parameter is not passed.
- You read an object property that does not exist.
- A function has no `return` statement.

**Code example:**
```js
let a;                       // declared, never assigned
function f(p) { return p; }
function g() {}              // no return
console.log(a);           // undefined
console.log(f());         // undefined (missing argument)
console.log({}.missing);  // undefined (property does not exist)
console.log(g());         // undefined (no return)
console.log(typeof a);    // "undefined"
```

**Say this in the interview:**
> "`undefined` is a primitive that means a value has not been assigned. The engine sets it automatically for unassigned variables, missing parameters, missing object properties, and functions that do not return anything."

### Q7. What is Null?

**In simple words:** `null` means "empty on purpose". The **developer** sets it. JavaScript never sets it by itself.

**Real-life example:** A hotel room with a "Vacant" sign that the manager put up. Someone decided it should be empty.

**How it works / key points:**
- `null` is a primitive for the **intentional absence of an object value**.
- `typeof null === "object"` is a **legacy bug** from the first JavaScript version. It was never fixed, to avoid breaking old websites.
- Use it to clearly "clear" or "empty" a variable or reference.

**Code example:**
```js
let user = null;            // I am saying: no user right now
console.log(user);          // null
console.log(typeof user);   // "object" (the old bug)
console.log(user === null); // true - the correct way to check
```

**Say this in the interview:**
> "`null` is a primitive that represents the intentional absence of a value. Only the developer assigns it; the engine never does. A known quirk is that `typeof null` returns `"object"`, which is a legacy bug kept for compatibility, so I always check with `=== null`."

### Q8. Differentiate between Null and Undefined?

**In simple words:** `undefined` = "not given a value yet" (JavaScript sets it). `null` = "empty on purpose" (you set it).

**Real-life example:** A form field you **skipped** is `undefined`. A field where you **wrote "None"** is `null`.

| Aspect | `undefined` | `null` |
|---|---|---|
| Meaning | No value given yet | Empty on purpose |
| Set by | JavaScript engine | Developer |
| `typeof` | `"undefined"` | `"object"` |
| Turned into a number | `Number(undefined)` -> `NaN` | `Number(null)` -> `0` |
| In JSON | Property is left out | Written as `null` |
| Default parameters | Uses the default value | Does NOT use the default |

**Code example:**
```js
console.log(null == undefined);  // true  (loose equality treats them as equal)
console.log(null === undefined); // false (strict: different types)
console.log(null + 1, undefined + 1); // 1 NaN  (null -> 0, undefined -> NaN)
function f(x = "default") { return x; }
console.log(f(undefined), f(null)); // "default" null - only undefined triggers the default
```

**Say this in the interview:**
> "`undefined` means a value was never assigned and is set by the engine; `null` means intentionally empty and is set by the developer. They are loosely equal but not strictly equal. They also behave differently: `null` becomes 0 in maths while `undefined` becomes NaN, and only `undefined` triggers a default parameter."

**Common mistake / tip:** `x == null` is a handy shortcut that is true for both `null` and `undefined`.

### Q9. Explain Hoisting?

**In simple words:** Before running your code, JavaScript first scans it and **registers all declarations** at the top of their scope. So you can sometimes use a variable or function before the line where you wrote it.

**Real-life example:** Before a class starts, the teacher reads the **attendance list**. She knows every student's name before anyone speaks. But she does not yet know what each student will say.

**How it works / key points:**
- Every piece of code runs in an **execution context**. It has a **creation phase** (declarations are registered) and then an **execution phase** (code runs line by line). Hoisting happens in the creation phase.
- `var` is hoisted and set to `undefined`.
- **Function declarations** are hoisted **with their body**, so you can call them early.
- `let`, `const` and `class` are hoisted but **not initialized**. They sit in the **Temporal Dead Zone** (TDZ) until their line runs.
- A function expression or arrow function stored in a `var` behaves like `var`: it is `undefined`, so calling it early fails.

**Code example:**
```js
console.log(a);   // undefined - var a is hoisted, value is not
var a = 5;

greet();          // "Hello" - function declaration fully hoisted
function greet() { console.log("Hello"); }

sayHi();          // TypeError: sayHi is not a function (sayHi is undefined here)
var sayHi = function () { console.log("Hi"); };
```

**Say this in the interview:**
> "Hoisting means declarations are processed before code runs, during the creation phase of the execution context. `var` is hoisted and initialized to `undefined`, function declarations are hoisted with their body, and `let`, `const` and `class` are hoisted but stay uninitialized in the Temporal Dead Zone. Function expressions follow the rules of the variable they are stored in."

**Common mistake / tip:** Code is not physically moved to the top. It is just how the engine prepares the scope.

### Q10. Are JavaScript initialization hoisted?

**In simple words:** No. Only the **declaration** (`var x`) moves up. The **initialization** (`= 10`) stays exactly where you wrote it.

**Real-life example:** The attendance list knows a student called "x" exists, but his marks are only written when the exam is checked.

**Code example:**
```js
console.log(x); // undefined (declaration hoisted, value not)
var x = 10;
console.log(x); // 10

// Engine effectively sees:
// var x;            <- declaration moved up
// console.log(x);
// x = 10;           <- assignment stays in place
// console.log(x);
```

**Say this in the interview:**
> "No, only declarations are hoisted, not initializations. With `var x = 10`, the `var x` part is hoisted and set to `undefined`, but the assignment of 10 happens only when that line runs."

### Q11. What are global variables?

**In simple words:** A global variable is declared **outside every function and block**, so any code in the program can read and change it.

**Real-life example:** A **notice board in the office lobby**. Everyone can read it, and everyone can write on it.

**How it works / key points:**
- Also created when you assign to an undeclared name in **sloppy mode** (normal, non-strict mode).
- In browsers, top-level `var` and function declarations become properties of `window` (also called `globalThis`).
- Top-level `let`/`const` are global too, but they are **not** properties of `window`.

**Code example:**
```js
var g1 = "var global";
let g2 = "let global";
function show() { console.log(g1, g2); } // both visible everywhere
show();                    // "var global" "let global"
console.log(window.g1);    // "var global" - var is attached to window
console.log(window.g2);    // undefined    - let is not
```

**Say this in the interview:**
> "Global variables are declared outside any function or block and can be accessed from anywhere. In browsers, top-level `var` and function declarations become properties of `window`, while top-level `let` and `const` are global but are not added to `window`."

### Q12. What are the issues with Global variables?

**In simple words:** Because everyone can touch a global, anyone can break it. This causes name clashes and bugs that are hard to find.

**Real-life example:** A shared office fridge with no names on the food. Someone eats your lunch, and you never know who did it.

**How it works / key points:**
- **Name collisions:** your code and a third-party library may use the same name.
- **Unpredictable state:** any function can change the value.
- **Hard to test and debug:** you cannot easily track who changed what.
- **Memory:** globals live for the whole page lifetime, so they are never garbage collected (cleaned up).
- **Security:** any script on the page can read them.
- **Tight coupling:** code becomes dependent on shared hidden state.

**Code example:**
```js
// lib1.js
var count = 10;
// lib2.js
var count = "oops";   // silently overwrites lib1's value - no error!
console.log(count);   // "oops"
```

**Say this in the interview:**
> "Globals pollute the shared namespace. Any script can overwrite them, which causes name collisions, unpredictable state and bugs that are hard to trace. They also stay in memory for the page's whole life and are exposed to every script, so I keep them to a minimum."

### Q13. What happens when you declare variable without VAR?

**In simple words:** In normal mode, JavaScript quietly creates a **global variable** for you, even inside a function. In strict mode, it throws an error.

**Real-life example:** You write a private note but forget to put it in your drawer, so it ends up pinned on the lobby notice board for everyone.

**How it works / key points:**
- In **sloppy (non-strict) mode**, assigning to an undeclared name creates an **implicit global**: a property on the global object.
- In **strict mode** it throws a `ReferenceError`.
- Unlike `var` globals, implicit globals **can** be removed with `delete`.

**Code example:**
```js
function test() {
  leaked = 100;      // no var/let/const - creates a global by accident
}
test();
console.log(leaked);         // 100 - leaked to global scope
console.log(window.leaked);  // 100

function strictTest() {
  "use strict";
  oops = 1;          // ReferenceError: oops is not defined
}
```

**Say this in the interview:**
> "In non-strict mode, assigning to an undeclared variable creates an implicit global, even inside a function, which is a common source of bugs. In strict mode the same code throws a ReferenceError. One small difference is that implicit globals can be deleted, while `var` globals cannot."

### Q14. What is Use Strict?

**In simple words:** `"use strict"` switches on a **safer, stricter mode** of JavaScript. Mistakes that were silently ignored now throw real errors.

**Real-life example:** Like a strict teacher who stops you the moment you make a mistake, instead of letting it slide.

**How it works / key points:**
- It is a **directive** (a special instruction string) added in ES5. Put it at the top of a file or a function.
- Assigning to undeclared variables throws `ReferenceError`.
- `this` is `undefined` in plain function calls (not `window`).
- Duplicate parameter names are a syntax error.
- Writing to read-only properties throws.
- The `with` statement is forbidden. `delete` on non-configurable properties throws.
- ES6 **modules** and **class bodies** are strict automatically.

**Code example:**
```js
"use strict";
function f() { return this; }
console.log(f());   // undefined (would be window in sloppy mode)
x = 5;              // ReferenceError: x is not defined
```

**Say this in the interview:**
> "`"use strict"` is an ES5 directive that puts a script or function into strict mode. It turns silent errors into thrown errors - for example, assigning to an undeclared variable throws - makes `this` undefined in plain function calls, and bans risky features like `with`. ES modules and classes are strict by default."

### Q15. How to force developers to use Var keyword?

**In simple words:** Add `"use strict";` at the top. Then using a variable without declaring it throws an error, so developers must use `var`, `let` or `const`.

**Real-life example:** A security gate that will not open unless you show an ID card.

**Code example:**
```js
"use strict";
var a = 1;   // OK
let b = 2;   // OK
c = 3;       // ReferenceError: c is not defined - forced to declare it
```

**How it works / key points:**
- Linters also enforce it, for example ESLint rules `no-undef` and `no-implicit-globals`. A **linter** is a tool that checks code for problems.
- ES modules are strict by default, so they enforce it too.

**Say this in the interview:**
> "I put `"use strict"` at the top of the file or function. Then any assignment to an undeclared variable throws a ReferenceError, so everyone must declare variables with `var`, `let` or `const`. I also back it up with ESLint rules and ES modules, which are strict by default."

### Q16. How can we handle Global Variables?

**In simple words:** Use as few globals as possible. If you must share data, put it all inside **one namespace object** instead of many loose variables.

**Real-life example:** Instead of leaving 20 loose papers on the lobby table, put them in **one labelled folder** called "MyApp".

**Code example:**
```js
var MyApp = MyApp || {};       // one global namespace (reuse it if it already exists)
MyApp.config = { apiUrl: "/api" };
MyApp.utils = {
  format(n) { return n.toFixed(2); }
};
console.log(MyApp.utils.format(3.14159)); // "3.14"
```

**How it works / key points:**
- Use `const` for globals that should never be reassigned.
- Use `Object.freeze` to stop changes to config objects.
- Prefer **ES modules** (`import`/`export`), where each file has its own private scope.

**Say this in the interview:**
> "I minimize globals, and when I need shared state I put it behind a single namespace object or, better, an ES module. I use `const` for values that should not be reassigned and `Object.freeze` to protect configuration objects."

### Q17. How can we avoid Global variables?

**In simple words:** Wrap your code in a **private scope** so its variables cannot leak out.

**Real-life example:** Work inside your own **cabin with the door closed** instead of in the open lobby.

**How it works / key points:**
- **IIFE** - a function that runs immediately and keeps its variables inside (see Q20).
- **Closures** - inner functions that keep private access to outer variables (see Q18).
- **Module / revealing module pattern** (see Q26).
- **ES6 modules** - each file has its own scope.
- Block-scoped `let`/`const` inside `{ }`.

**Code example:**
```js
// IIFE - nothing leaks
(function () {
  var secret = 42;
  console.log(secret); // 42
})();
console.log(typeof secret); // "undefined" - secret stayed inside

// ES module (file scope)
// counter.js: let count = 0; export const inc = () => ++count;
```

**Say this in the interview:**
> "I avoid globals by giving code its own scope: IIFEs, closures, the module or revealing module pattern, and in modern code ES6 modules plus block-scoped `let` and `const`."

### Q18. What are Closures?

**In simple words:** A closure is when an **inner function remembers the variables of its outer function**, even after the outer function has finished running.

**Real-life example:** A child leaves home but carries a **backpack** with things from home. Wherever the child goes, the backpack (the outer variables) goes too.

**How it works / key points:**
- **Lexical environment** = the variables that were in scope where the function was **written**.
- A closure = a function + a reference to that environment.
- The captured variable is shared **by reference**, not copied. So changes are remembered.

**Code example:**
```js
function makeCounter() {
  let count = 0;                 // captured variable (in the "backpack")
  return function () {
    count++;                     // inner function still reaches count
    return count;
  };
}
const counter = makeCounter();   // makeCounter has finished here...
console.log(counter()); // 1
console.log(counter()); // 2
console.log(counter()); // 3  - ...but count persists between calls
```

**Say this in the interview:**
> "A closure is a function bundled with references to its lexical environment. It means an inner function keeps access to the outer function's variables even after the outer function has returned. The variables are captured by reference, so their state persists between calls - for example, a counter function."

### Q19. Why do we need Closures?

**In simple words:** Closures let us keep **private data** and build functions that **remember state**, without using global variables.

**Real-life example:** An ATM. You can deposit and check your balance through the buttons, but you can never reach inside and change the balance directly.

**How it works / key points:**
- **Data privacy / encapsulation** - hide variables from outside code.
- **Stateful functions** - functions that remember values between calls.
- They power the **module pattern**, **callbacks**, **currying** (turning `f(a, b)` into `f(a)(b)`), **memoization** (caching results) and **event handlers**.

**Code example:**
```js
// 1. Private state
function bankAccount(initial) {
  let balance = initial;                     // not accessible from outside
  return {
    deposit: amt => (balance += amt),        // can change balance
    getBalance: () => balance                // can read balance
  };
}
const acc = bankAccount(100);
acc.deposit(50);
console.log(acc.getBalance()); // 150
console.log(acc.balance);      // undefined - truly private

// 2. Function factories / partial application
const multiplier = x => y => x * y;          // inner function remembers x
const double = multiplier(2);
console.log(double(5)); // 10
```

**Say this in the interview:**
> "We need closures for encapsulation and state. They let me keep private variables, like a bank balance that is only changed through methods, and build stateful functions without globals. They are the foundation of the module pattern, callbacks, currying, memoization and event handlers."

### Q20. Explain IIFE?

**In simple words:** An **IIFE** (Immediately Invoked Function Expression) is a function that is **created and run at the same moment**. It gives you a private scope.

**Real-life example:** A **use-and-throw paper cup**. You make it, use it once right away, and it does not stay on the shelf.

**How it works / key points:**
- The wrapping parentheses `( ... )` turn a function declaration into an **expression**. Only an expression can be called immediately with `()`.
- Variables inside stay private.

**Code example:**
```js
(function () {
  var msg = "Inside IIFE";
  console.log(msg);           // "Inside IIFE"
})();                         // () at the end runs it immediately

// With parameters and return value
const result = (function (a, b) {
  return a + b;
})(2, 3);                     // 2 and 3 passed in
console.log(result);          // 5

// Arrow IIFE
(() => console.log("arrow IIFE"))();  // "arrow IIFE"
```

**Say this in the interview:**
> "An IIFE is a function expression that is defined and executed immediately. The surrounding parentheses make it an expression so it can be invoked straight away. Its main purpose is to create a private scope so variables do not leak into the global scope."

### Q21. What is the use of IIFE?

**In simple words:** An IIFE gives code its own private room, so it does not pollute the global scope, and it runs setup code exactly once.

**Real-life example:** A one-time **setup crew** that arrives, sets up the stage, and leaves without leaving tools lying around.

**How it works / key points:**
- **Encapsulation / private variables** (the module pattern before ES6).
- **Avoid conflicts** between scripts and libraries, for example jQuery plugins: `(function($){ ... })(jQuery)`.
- **One-time initialization** code.
- **Capturing loop variables** in old `var`-based code.
- **Top-level `await` workaround:** `(async () => { await init(); })();`

**Say this in the interview:**
> "I use IIFEs to create an isolated scope so nothing pollutes the global namespace or collides with other scripts. They are also useful for one-time initialization, for capturing loop variables in old `var` code, and for running async code with `await` at the top level."

### Q22. What is name collision in global scope?

**In simple words:** Two scripts use the **same global name**. The later one silently replaces the first, and the first script breaks.

**Real-life example:** Two people named "Rahul" in one office. You shout "Rahul!" and the wrong one answers.

**Code example:**
```js
// analytics.js
function init() { console.log("analytics init"); }
// chat.js
function init() { console.log("chat init"); }   // overwrites analytics init

init(); // "chat init" - analytics never initializes
```

**How it works / key points:**
- No error is shown. That is what makes it dangerous.
- **Fix:** wrap each script in an IIFE or module, or use a namespace (`Analytics.init`, `Chat.init`).

**Say this in the interview:**
> "A name collision happens when two scripts declare the same global identifier, so the later one silently overwrites the earlier one. I avoid it with IIFEs, ES modules or namespaces like `Analytics.init` and `Chat.init`."

### Q23. IIFE vs Normal Function

**In simple words:** A normal function is written once and called later, maybe many times. An IIFE runs **immediately, only once**, mainly to create a private scope.

**Real-life example:** A normal function is your **own coffee mug** - you reuse it daily. An IIFE is a **paper cup** - used once, then gone.

| Aspect | Normal Function | IIFE |
|---|---|---|
| How it runs | You call it, as many times as you want | Runs right away, once |
| Name in scope | Adds its name to the scope | Usually has no name; adds nothing outside |
| Hoisting | Declaration is hoisted | It is an expression, so not hoisted |
| Purpose | Reusable logic | Isolation, setup code, avoiding globals |
| Syntax | `function f(){}; f();` | `(function(){ })();` |

**Say this in the interview:**
> "A normal function is declared, hoisted and can be called many times. An IIFE is an expression that runs immediately and only once, adds nothing to the outer scope, and is mainly used for isolation and initialization."

### Q24. What are design patterns?

**In simple words:** Design patterns are **proven, reusable solutions** to common coding problems. They are templates for organizing code, not ready-made code.

**Real-life example:** Like **standard house blueprints**. Builders do not reinvent "how to design a staircase" every time.

**How it works / key points:**
- **Creational** (how objects are made): Singleton, Factory, Constructor, Prototype.
- **Structural** (how pieces fit together): Module, Revealing Module, Decorator, Facade, Adapter.
- **Behavioral** (how objects talk): Observer (pub/sub), Mediator, Strategy, Iterator.
- **Benefits:** a shared vocabulary for the team, easier maintenance, easier testing.

**Say this in the interview:**
> "Design patterns are proven, reusable solutions to common design problems - templates for structuring code rather than finished code. They are grouped as creational, like Singleton and Factory; structural, like Module and Facade; and behavioral, like Observer and Strategy. They give the team a shared vocabulary and make code easier to maintain and test."

### Q25. Which is the most used design pattern?

**In simple words:** In JavaScript, the **Module pattern** (and its cousin, the Revealing Module pattern) has historically been the most used. The **Observer** pattern is also everywhere.

**Real-life example:** The Module pattern is like a **vending machine**: you only see the buttons (public methods); the machinery inside is hidden.

**How it works / key points:**
- Module pattern gives **encapsulation** and avoids globals. Today, **ES6 modules** make it an official language feature.
- **Observer** pattern = "subscribe and get notified". You see it in events, `addEventListener` and RxJS.

**Code example:**
```js
const Logger = (function () {
  const logs = [];                       // private - hidden inside
  return {
    log(msg) { logs.push(msg); },        // public button
    count() { return logs.length; }      // public button
  };
})();
Logger.log("a"); Logger.log("b");
console.log(Logger.count()); // 2
```

**Say this in the interview:**
> "In JavaScript the Module pattern, including the Revealing Module variant, is historically the most used because it gives encapsulation and avoids globals; ES6 modules now formalize it. The Observer pattern is also extremely common - every `addEventListener` call uses it."

### Q26. What is module Pattern and revealing module pattern?

**In simple words:**
- **Module pattern:** an IIFE plus a closure keeps data private, and returns an object with public methods **written directly inside** it.
- **Revealing Module pattern:** write **all** functions privately first, then return an object that just **points to** ("reveals") the ones you want public.

**Real-life example:** A restaurant kitchen. In the Revealing Module version, the chef cooks everything in the back, and the **menu card** at the end simply lists which dishes customers can order.

**Code example:**
```js
// Module pattern
const CartModule = (function () {
  let items = [];                         // private
  return {
    add: function (item) { items.push(item); },   // public methods written inline
    total: function () { return items.length; }
  };
})();

// Revealing Module pattern
const CartRevealing = (function () {
  let items = [];                         // private
  function add(item) { items.push(item); }
  function total() { return items.length; }
  function reset() { items = []; }        // stays private
  return { add, total };                  // reveal only these (the "menu card")
})();

CartRevealing.add("book");
CartRevealing.add("pen");
console.log(CartRevealing.total()); // 2
console.log(CartRevealing.items);   // undefined (private)
console.log(CartRevealing.reset);   // undefined (not revealed)
```

| Aspect | Module | Revealing Module |
|---|---|---|
| Where public methods are written | Inside the returned object | As private functions, then listed in the return |
| Readability | Public and private code are mixed | Public API is clearly listed at the bottom |
| One private function calling another | Must use `this.x` | Just call it by name |

**Say this in the interview:**
> "Both use an IIFE and a closure to keep state private. In the Module pattern I define public methods inline in the returned object. In the Revealing Module pattern I define everything as private functions and the return statement just maps the public ones, which makes the public API easy to read and lets functions call each other by name."

### Q27. How many ways are there to create JavaScript objects?

**In simple words:** There are **six main ways**: object literal, `new Object()`, constructor function, `Object.create()`, ES6 `class`, and factory function.

**Real-life example:** Like getting a cake: bake it by hand (literal), use a mould (constructor/class), copy a sample cake (`Object.create`), or order from a cake shop (factory).

**Code example:**
```js
// 1. Object literal - the simplest
const o1 = { name: "A" };

// 2. Object constructor
const o2 = new Object(); o2.name = "B";

// 3. Constructor function - called with new
function Person(name) { this.name = name; }
const o3 = new Person("C");

// 4. Object.create (sets the prototype explicitly)
const o4 = Object.create({ greet() { return "hi " + this.name; } });
o4.name = "D";

// 5. ES6 class
class Emp { constructor(name) { this.name = name; } }
const o5 = new Emp("E");

// 6. Factory function - a normal function that returns an object
const makeUser = name => ({ name });
const o6 = makeUser("F");

console.log(o1.name, o2.name, o3.name, o4.greet(), o5.name, o6.name);
// A B C hi D E F
```

**Say this in the interview:**
> "There are six common ways: an object literal, `new Object()`, a constructor function with `new`, `Object.create` to set the prototype explicitly, an ES6 class, and a factory function that returns an object. In day-to-day code I mostly use literals and classes."

### Q28. How can we do inheritance in JavaScript?

**In simple words:** In JavaScript, objects inherit **directly from other objects**. This is called **prototypal inheritance**. ES6 `class ... extends` is just a nicer way to write it.

**Real-life example:** A child inherits a surname from the parent. If the child does not have something, they "borrow" it from the parent.

**How it works / key points:**
- Objects are linked through the **prototype chain** (see Q30).
- Three ways: constructor functions + `Object.create`, `Object.create` directly, or `class ... extends`.
- `class` is **syntax sugar**: nicer syntax, same prototypes underneath.

**Code example:**
```js
// ES6 class syntax
class Animal {
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; }
}
class Dog extends Animal {
  speak() { return `${super.speak()} - Woof`; }  // super calls the parent's method
}
console.log(new Dog("Rex").speak()); // "Rex makes a sound - Woof"

// Pre-ES6 constructor-function way
function Shape(n) { this.n = n; }
Shape.prototype.describe = function () { return "Shape " + this.n; };
function Circle(n) { Shape.call(this, n); }          // inherit properties
Circle.prototype = Object.create(Shape.prototype);   // inherit methods
Circle.prototype.constructor = Circle;               // fix the constructor link
console.log(new Circle("c1").describe());            // "Shape c1"
```

**Say this in the interview:**
> "JavaScript uses prototypal inheritance, where objects inherit from other objects through the prototype chain. In modern code I use `class` and `extends` with `super`, which is syntax sugar over prototypes. The older way is calling the parent constructor with `call` and setting the child prototype with `Object.create`."

### Q29. What is prototype in JavaScript?

**In simple words:** Every object has a hidden link to another object, called its **prototype**. If the object does not have a property, JavaScript borrows it from the prototype.

**Real-life example:** A **family recipe book** kept at grandma's house. Each family member does not need their own copy; they all use the shared book.

**How it works / key points:**
- The hidden link is called `[[Prototype]]`.
- Functions have a `prototype` property. When you use `new`, that becomes the `[[Prototype]]` of the new object.
- Methods on the prototype are **shared by all instances**, which saves memory.
- Read it with `Object.getPrototypeOf(obj)` (or the old `obj.__proto__`).

**Code example:**
```js
function Person(name) { this.name = name; }
Person.prototype.greet = function () { return "Hi " + this.name; }; // shared method

const p = new Person("Raj");
console.log(p.greet());                                    // "Hi Raj"
console.log(Object.getPrototypeOf(p) === Person.prototype); // true
console.log(p.hasOwnProperty("greet"));                    // false (inherited, not own)
```

**Say this in the interview:**
> "Every object has an internal `[[Prototype]]` link to another object it inherits from. A function's `prototype` property becomes the prototype of objects created with `new`. Methods placed on the prototype are shared by all instances, which is memory efficient."

### Q30. Explain Prototype chaining?

**In simple words:** When you read a property, JavaScript checks the object first, then its prototype, then that prototype's prototype, and so on, until it finds it or reaches `null`. This path is the **prototype chain**.

**Real-life example:** You need money. You check your wallet, then ask your parent, then your grandparent. If nobody has it, the answer is "no money" (`undefined`).

**Code example:**
```js
const grandParent = { surname: "Sharma" };
const parent = Object.create(grandParent);   // parent -> grandParent
parent.city = "Mumbai";
const child = Object.create(parent);         // child -> parent
child.name = "Aarav";

console.log(child.name);     // "Aarav"   (own)
console.log(child.city);     // "Mumbai"  (from parent)
console.log(child.surname);  // "Sharma"  (from grandParent)
console.log(child.age);      // undefined (end of chain)
console.log(child.toString()); // "[object Object]" (from Object.prototype)

// Chain: child -> parent -> grandParent -> Object.prototype -> null
console.log(Object.getPrototypeOf(Object.prototype)); // null
```

**Say this in the interview:**
> "When I access a property, JavaScript looks on the object itself, then walks up through each prototype until it finds the property or reaches `null`. That linked lookup path is the prototype chain, and it usually ends with `Object.prototype` and then `null`."

### Q31. What is Let Keyword?

**In simple words:** `let` (added in ES6) creates a variable that lives **only inside its block** `{ }`. You can change its value, but you cannot declare it twice in the same block.

**Real-life example:** A **meeting-room whiteboard**. You can erase and rewrite it during the meeting, but it stays in that room.

**How it works / key points:**
- **Block-scoped:** visible only inside the nearest `{ }`.
- **Reassignable:** `a = 2` is fine.
- **No redeclaration** in the same scope.
- In the **TDZ** until its declaration line runs (see Q33).

**Code example:**
```js
{
  let a = 1;
  a = 2;          // reassignment OK
  // let a = 3;   // SyntaxError: Identifier 'a' has already been declared
  console.log(a); // 2
}
console.log(typeof a); // "undefined" - not visible outside block
```

**Say this in the interview:**
> "`let` is an ES6 keyword that declares a block-scoped variable. It can be reassigned but not redeclared in the same scope, and it is in the Temporal Dead Zone until its declaration runs."

### Q32. Are Let variables hoisted?

**In simple words:** **Yes**, `let` (and `const` and `class`) are hoisted, but they are **not initialized**. If you touch them before their line, you get a `ReferenceError`.

**Real-life example:** The teacher's attendance list has your name (hoisted), but you are not allowed to speak until she calls you (initialized).

**Code example:**
```js
let x = "outer";
{
  // If inner x were NOT hoisted, this would print "outer".
  console.log(x); // ReferenceError: Cannot access 'x' before initialization
  let x = "inner";
}
```

**How it works / key points:**
- The error **proves** hoisting: the inner `x` already "covers" (shadows) the outer `x` from the very start of the block.

**Say this in the interview:**
> "Yes, `let`, `const` and `class` are hoisted to the top of their block, but they are not initialized, so accessing them early throws a ReferenceError because they are in the Temporal Dead Zone. You can prove it: an inner `let x` shadows an outer `x` from the start of the block, so reading `x` before the inner declaration throws instead of printing the outer value."

### Q33. Explain Temporal Dead Zone?

**In simple words:** The **Temporal Dead Zone (TDZ)** is the time between the start of a scope and the line where a `let`/`const`/`class` is declared. During this time the variable exists but you cannot use it.

**Real-life example:** A shop has **opened its doors**, but the cash counter is still being set up. The counter exists, but you cannot pay there yet.

**Code example:**
```js
function demo() {
  // TDZ for 'value' starts here
  console.log(typeof value); // ReferenceError (even typeof throws in TDZ)
  let value = 10;            // TDZ ends here
  console.log(value);        // 10
}

// TDZ in default parameters
function f(a = b, b = 1) {}  // a tries to use b before b is set
f(); // ReferenceError: Cannot access 'b' before initialization
```

**How it works / key points:**
- "Temporal" means it is about **time** (order of execution), not position.
- Even `typeof` throws inside the TDZ.
- **Purpose:** catch "used before declared" bugs that `var` hides by quietly giving `undefined`.

**Say this in the interview:**
> "The Temporal Dead Zone is the period from the start of a scope until a `let`, `const` or `class` declaration runs. The variable exists but any access, even `typeof`, throws a ReferenceError. Its purpose is to catch use-before-declaration bugs that `var` hides by returning `undefined`."

### Q34. Let vs Var

**In simple words:** `var` is the old way: function-scoped, can be redeclared, and starts as `undefined`. `let` is the modern way: block-scoped, cannot be redeclared, and is in the TDZ before its line.

**Real-life example:** `var` is a **house-wide speaker** - heard in every room of the function. `let` is a **room speaker** - heard only inside that `{ }` room.

| Feature | `var` | `let` |
|---|---|---|
| Scope | Whole function (or global) | Only the block `{ }` |
| Hoisting | Hoisted, starts as `undefined` | Hoisted, but not usable yet (TDZ) |
| Declare again in same scope | Allowed | SyntaxError |
| Added to `window` | Yes (`window.x`) | No |
| In a loop with closures | One shared variable | A fresh variable each loop round |

**Code example (classic loop):**
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 0); // runs later, after the loop
}
// var: 3
// var: 3
// var: 3   (one shared i, already 3 when callbacks run)

for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 0);
}
// let: 0
// let: 1
// let: 2   (fresh j per iteration)
```

**Say this in the interview:**
> "`var` is function-scoped, hoisted with `undefined`, can be redeclared and becomes a property of `window`. `let` is block-scoped, hoisted but in the Temporal Dead Zone, and cannot be redeclared. The classic difference is in loops: with `var` all callbacks share one variable and print 3, while `let` creates a new binding per iteration and prints 0, 1, 2."

**Common mistake / tip:** In modern code, use `const` by default, `let` when the value must change, and avoid `var`.

### Q35. String Concatenation and Arithmetic puzzle

**In simple words:** `+` works **left to right**. If either side is a string, it **joins text**. Otherwise it **adds numbers**. So the answer depends on where the first string appears.

**Real-life example:** Adding coins is maths. But once a **name tag** (a string) joins the pile, everything after it gets "stuck on" as text.

**How it works / key points:**
- `+` with a string -> **concatenation** (joining text).
- `-`, `*`, `/` -> always convert to **numbers**.
- Unary `+` (a plus in front of one value, like `+"2"`) converts to a number.

**Code example:**
```js
console.log("1" + 2 + 3);  // "123"  -> ("1"+2)="12", "12"+3="123"
console.log(1 + 2 + "3");  // "33"   -> (1+2)=3, 3+"3"="33"
console.log(1 + "2" - 1);  // 11     -> "12" - 1 = 11 (minus forces numeric)
console.log("5" * "2");    // 10     -> *, /, - always convert to number
console.log("10" - "4");   // 6
console.log(1 + +"2");     // 3      -> unary + converts "2" to 2
console.log([] + []);      // ""     -> both become empty strings
console.log(true + 1);     // 2      -> true -> 1
```

**Say this in the interview:**
> "The `+` operator is evaluated left to right. If either operand is a string it concatenates, otherwise it adds numbers, so `"1" + 2 + 3` is `"123"` but `1 + 2 + "3"` is `"33"`. Other arithmetic operators like `-`, `*` and `/` always convert to numbers, so `1 + "2" - 1` is 11."

---

[<- Back to Module 6 - JavaScript](README.md)
