# Part 3: Sync, Async, Threading, Event Loop and Callback Queue

[<- Module 6 - JavaScript](README.md)

### Q43. Explain Synchronous execution?

**In simple words:** Synchronous means **one after another, in order**. Each line must finish before the next line starts.

**Real-life example:** A **single ticket counter** with one queue. The clerk serves one person completely before calling the next.

**How it works / key points:**
- JavaScript runs synchronous code on a **single thread** (one worker) using the **call stack** (see Q44).

**Code example:**
```js
console.log("1");
function work() { console.log("2"); }
work();               // waits for work() to finish before moving on
console.log("3");
// Output: 1 2 3
```

**Say this in the interview:**
> "Synchronous execution means statements run one after another in order, and each must finish before the next starts. JavaScript runs synchronous code on a single thread using the call stack."

### Q44. What is a call Stack?

**In simple words:** The call stack is how JavaScript **keeps track of which function is running**. Calling a function puts it on top; when it finishes, it is taken off.

**Real-life example:** A **stack of plates**. You add plates on top and remove from the top. The last plate added is the first one removed.

**How it works / key points:**
- It is **LIFO** - Last In, First Out.
- Calling a function **pushes** a **frame** (a record of that call) onto the stack. Returning **pops** it off.
- JavaScript has **one call stack per thread**.
- Endless recursion fills it up: `RangeError: Maximum call stack size exceeded` (a "stack overflow").

**Code example:**
```js
function c() { console.log("in c"); }
function b() { c(); }
function a() { b(); }
a();
// Stack grows:  global -> a -> b -> c
// Then unwinds: c returns, b returns, a returns
```

**Say this in the interview:**
> "The call stack is a LIFO data structure the engine uses to track function execution. Calling a function pushes a frame and returning pops it. There is one call stack per thread, and infinite recursion overflows it with a 'Maximum call stack size exceeded' error."

### Q45. What is a blocking call?

**In simple words:** A blocking call is a **long synchronous task** that holds the call stack. Nothing else can run until it finishes. In a browser, the page **freezes**.

**Real-life example:** One customer at the only counter starts counting **10,000 coins**. Everyone behind them just waits.

**How it works / key points:**
- While blocked: no other code runs, the screen does not repaint, clicks are not handled.
- Examples: heavy loops, `alert()`, synchronous XHR, `fs.readFileSync` in Node.

**Code example:**
```js
console.log("start");
const end = Date.now() + 3000;
while (Date.now() < end) {}   // blocks the main thread for 3 seconds
console.log("end");           // UI frozen until here
```

**Say this in the interview:**
> "A blocking call is a long-running synchronous operation that occupies the call stack, so no other code, rendering or user events can run until it finishes. In the browser the page freezes. Typical examples are heavy loops, `alert`, synchronous XHR and `readFileSync` in Node."

### Q46. How to avoid blocking calls?

**In simple words:** Either make the slow work **asynchronous**, **break it into small pieces**, or **move it to another thread**.

**Real-life example:** The coin-counting customer is asked to step aside to a **back office** (a worker), or count in small batches and let others go in between.

**How it works / key points:**
- Use **async APIs**: `fetch`, timers, promises, `async/await`.
- **Split work into chunks** so the browser gets breaks to stay responsive.
- Move CPU-heavy work to **Web Workers** (in Node: **Worker Threads**).

**Code example:**
```js
// Async I/O instead of blocking
async function loadUsers() {
  const res = await fetch("/api/users");  // main thread stays free while waiting
  return res.json();
}

// Chunk a big loop so the UI stays responsive
function processInChunks(items, chunk = 1000, i = 0) {
  const end = Math.min(i + chunk, items.length);
  for (; i < end; i++) { /* work */ }          // do one small batch
  if (i < items.length) setTimeout(() => processInChunks(items, chunk, i), 0); // schedule the next batch later
}
```

**Say this in the interview:**
> "I keep long work off the main thread. For I/O I use async APIs like fetch with promises or async/await. For big loops I split the work into chunks scheduled with setTimeout so the UI stays responsive, and for CPU-heavy work I use Web Workers, or Worker Threads in Node."

### Q47. Explain Asynchronous execution?

**In simple words:** Asynchronous means: **start a slow task, hand it off, and keep going**. When the result is ready, a callback or promise handler runs later.

**Real-life example:** You order at a restaurant and get a **token number**. You sit and chat. When the food is ready, they call your number.

**How it works / key points:**
- The slow work is handed to the **runtime** (the browser or Node).
- The main thread continues immediately.
- A **callback** (a function to call later) or **promise handler** runs when the result is ready.

**Code example:**
```js
console.log("A");
setTimeout(() => console.log("B"), 1000);  // handed off; runs later
console.log("C");                          // does not wait for B
// Output: A C B   (B after ~1 second)
```

**Say this in the interview:**
> "In asynchronous execution a long operation is started and handed off to the browser or Node runtime, the main thread continues immediately, and a callback or promise handler runs later when the result is ready. So `A`, a one-second timeout for `B`, then `C` prints A, C, B."

### Q48. Synch vs Asynch?

**In simple words:** **Sync** waits for each task to finish before moving on. **Async** starts a task, moves on, and handles the result later.

**Real-life example:** Sync is **waiting in line at the counter** until your coffee is made. Async is **getting a buzzer** and sitting down until it rings.

| Aspect | Synchronous | Asynchronous |
|---|---|---|
| How it runs | One by one, waits | Does not wait, keeps going |
| Main thread | Stuck during long work | Free while waiting |
| Getting the result | Return value directly | Callback, promise, async/await |
| Order | Predictable, top to bottom | Depends on when tasks finish and the event loop |
| Use it for | Fast calculations | I/O, network calls, timers |

**Say this in the interview:**
> "Synchronous code runs sequentially and blocks until each operation completes, returning results directly. Asynchronous code starts the operation and continues, handling the result later through callbacks, promises or async/await. I use sync for fast computations and async for I/O, network calls and timers."

### Q49. How can we do Asynch calls?

**In simple words:** Use **callbacks**, **Promises**, **async/await**, **timers**, **event listeners**, and async Web APIs like `fetch`. For heavy CPU work, use **Web Workers** for real parallelism.

**Real-life example:** Different ways a restaurant can tell you your food is ready: they call your name (callback), give a token (promise), or you just wait politely at your table (async/await).

**Code example:**
```js
// 1. Callback - pass a function to run later
setTimeout(() => console.log("callback"), 0);

// 2. Promise - chain .then() handlers
fetch("/api/data").then(r => r.json()).then(d => console.log(d));

// 3. async/await - write async code that reads like sync code
async function get() {
  const r = await fetch("/api/data");
  console.log(await r.json());
}

// 4. Event listener - run when the user does something
document.addEventListener("click", () => console.log("clicked"));
```

**Say this in the interview:**
> "I can make asynchronous calls with callbacks, Promises, async/await, timers, event listeners and async Web APIs such as fetch. In modern code I prefer async/await. For CPU-heavy work that needs true parallelism I use Web Workers."

### Q50. What is a thread?

**In simple words:** A thread is the **smallest unit of work** the operating system can run. A program (a **process**) can have one or many threads.

**Real-life example:** A restaurant is the **process**. Each cook is a **thread**. Every cook has their own task list, but they all share the same kitchen and fridge.

**How it works / key points:**
- The **OS** (operating system) schedules threads.
- Each thread has its **own call stack** and **instruction pointer** (a marker of which instruction it is on).
- Threads **share the process memory** with the other threads of the same process.

**Say this in the interview:**
> "A thread is the smallest unit of execution scheduled by the operating system within a process. Each thread has its own call stack and instruction pointer, but it shares the process memory with the other threads of that process."

### Q51. Explain Multi-threading?

**In simple words:** Multi-threading means **one program runs many threads at the same time**, so several tasks make progress together.

**Real-life example:** A kitchen with **several cooks**. More dishes get done, but two cooks may grab the same knife at once - so they need rules.

**How it works / key points:**
- Threads can run **truly in parallel** on multiple CPU cores, or take turns (**interleaved**) on one core.
- **Pros:** better CPU use; the UI stays responsive while background work runs.
- **Cons:** shared memory causes **race conditions** (two threads change the same data and the result depends on timing) and **deadlocks** (two threads wait for each other forever). You need **locks/synchronization**.
- .NET examples: `Thread`, `Task.Run`, `Parallel.For`.

**Say this in the interview:**
> "Multi-threading means a process runs multiple threads concurrently - truly in parallel on several cores or interleaved on one - so several tasks progress at the same time. It improves CPU use and responsiveness, but shared memory brings race conditions and deadlocks, so it needs locks and synchronization. In .NET we use Thread, Task.Run or Parallel.For."

### Q52. Is JavaScript Multi-threaded?

**In simple words:** **No.** JavaScript runs your code on **one main thread with one call stack**. But the **environment** around it (the browser or Node) uses many threads behind the scenes.

**Real-life example:** A restaurant with **one chef** (JavaScript) but many **helpers** (the browser): an oven with a timer, a delivery person, a dishwasher. The chef cooks one thing at a time, while helpers handle the waiting.

**How it works / key points:**
- JavaScript **execution** is **single-threaded**.
- The **runtime** (browser or Node) is multi-threaded: timers, network and file I/O are handled by the environment.
- **Web Workers** (browser) and **Worker Threads** (Node) let you run JS on extra threads.
- Each worker has its **own isolated memory and event loop**, and they talk by sending **messages**.

**Say this in the interview:**
> "No, JavaScript execution is single-threaded - one main thread and one call stack run my code. The runtime, browser or Node, is multi-threaded and handles timers, network and file I/O. If I need extra threads, Web Workers or Node Worker Threads run JavaScript with their own isolated memory and event loop, and communicate by messages."

### Q53. Then how does Settimeout run?

**In simple words:** `setTimeout` is **not part of JavaScript itself**. It is a **Web API** given by the browser (or Node's timers). The browser runs the timer; JavaScript just gets called back later.

**Real-life example:** The chef sets a **kitchen timer** and goes on cooking other dishes. When it rings, the dish is put in the "ready" line, and the chef handles it once their hands are free.

**How it works / key points:**
1. JS registers the callback with the runtime and moves on.
2. When the timer expires, the runtime puts the callback in the **macrotask (callback) queue** (a waiting line for ready callbacks).
3. The **event loop** pushes it onto the call stack **once the stack is empty**.
- The delay is a **minimum**, not a guarantee. A busy stack delays it more.

**Code example:**
```js
console.log("start");
setTimeout(() => console.log("timeout 0ms"), 0); // still waits for the stack to empty
console.log("end");
// Output: start, end, timeout 0ms
```

**Say this in the interview:**
> "`setTimeout` is not part of the JS engine; it is a Web API from the browser, or Node's timers. JavaScript registers the callback and moves on. When the timer expires, the callback goes to the macrotask queue, and the event loop moves it to the call stack once the stack is empty. So the delay is a minimum, not a guarantee - even a 0 ms timeout runs after the current synchronous code."

### Q54. What is a WebAPI/Browser API?

**In simple words:** Web APIs are **extra features the browser gives** to JavaScript. They are not part of the JS engine. Many do their work outside the main thread and report back later.

**Real-life example:** The chef (JS engine) uses **kitchen appliances** (Web APIs) - oven, microwave, phone for deliveries. The appliances belong to the kitchen, not to the chef.

**How it works / key points:**
- They report back using **callbacks** or **promises**.
- Examples: DOM (`document`), `setTimeout`/`setInterval`, `fetch`/`XMLHttpRequest`, `localStorage`, Geolocation, `WebSocket`, Web Workers, `requestAnimationFrame`, IndexedDB.
- In **Node.js**, **libuv** (a C library for async I/O) and Node core APIs (`fs`, `http`, timers) play this role.

**Say this in the interview:**
> "Web APIs are capabilities provided by the browser environment, not the JavaScript engine, such as the DOM, timers, fetch, localStorage, WebSocket and Web Workers. Many of them do their work outside the main thread and report back through callbacks or promises. In Node, libuv and core modules like fs and http play the same role."

### Q55. What is a Event loop and callback queue?

**In simple words:**
- The **callback queue** (also called task or macrotask queue) is a **waiting line** of callbacks that are ready to run (timers, events, I/O).
- The **event loop** is a **watchman**. When the call stack is empty, it first runs **all microtasks**, then takes the **next macrotask** and puts it on the stack.

**Real-life example:** A **chef and a waiter**. The chef (call stack) cooks one order at a time. The waiter (event loop) keeps checking: "Is the chef free?" If yes, the waiter first hands over all **VIP orders** (microtasks, like promises), then **one normal order** (macrotask, like a timer).

**How it works / key points:**
- **Microtask** = a high-priority job, such as a promise `.then` callback.
- **Macrotask** = a normal job, such as a `setTimeout` callback, a click event or I/O.

Flow:
1. Synchronous code runs on the call stack.
2. Async work is delegated to Web APIs.
3. On completion, callbacks go to the macrotask queue (promise reactions go to the microtask queue).
4. When the stack is empty: run all microtasks, then one macrotask, then all microtasks again (the browser may render in between), and repeat.

**Say this in the interview:**
> "The callback queue, or macrotask queue, holds callbacks that are ready to run, like timers, events and I/O. The event loop keeps checking the call stack. When it is empty, it first drains all microtasks such as promise callbacks, then takes one macrotask and runs it, then drains microtasks again, with the browser possibly rendering in between."

**Common mistake / tip:** Microtasks always run **before** the next macrotask, even if the timer was set to 0 ms.

### Q56. Eventloop and Callback code question

**In simple words:** The order is always: **synchronous code first**, then **microtasks** (promises), then **macrotasks** (timers) in order of expiry.

**Real-life example:** The chef first finishes what is in their hands (sync), then the VIP orders (promises), then the normal orders as their timers ring (shortest timer first).

**Code example:**
```js
console.log("1");                                   // sync
setTimeout(() => console.log("2"), 100);            // macrotask, after 100 ms
setTimeout(() => console.log("3"), 0);              // macrotask, after 0 ms
Promise.resolve().then(() => console.log("4"));     // microtask
console.log("5");                                   // sync
```

**Output:**
```
1
5
4
3
2
```

**How it works / key points:**
- `1`, `5`: synchronous - run first.
- `4`: promise callback is a microtask, runs as soon as the stack empties.
- `3`: 0ms timer macrotask.
- `2`: 100ms timer macrotask, runs last.

**Say this in the interview:**
> "The output is 1, 5, 4, 3, 2. First the synchronous logs, 1 and 5, run. Then the event loop drains the microtask queue, so the promise prints 4. Then the macrotasks run in order of timer expiry: the 0 ms timer prints 3 and the 100 ms timer prints 2."

---

[<- Back to Module 6 - JavaScript](README.md)
