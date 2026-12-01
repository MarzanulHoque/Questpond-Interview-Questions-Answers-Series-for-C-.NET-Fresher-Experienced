# Part 4: Promises, Async/Await, Micro/Macro Tasks and Web Workers

[<- Module 6 - JavaScript](README.md)

### Q57. What are promises in JavaScript?

**Answer:** A Promise is an object representing the eventual completion or failure of an asynchronous operation and its resulting value; it lets you attach handlers (`then`/`catch`/`finally`) instead of nesting callbacks.

```js
const getData = () =>
  new Promise((resolve, reject) => {
    setTimeout(() => {
      const ok = true;
      ok ? resolve("data loaded") : reject(new Error("failed"));
    }, 500);
  });

getData()
  .then(result => console.log(result))   // "data loaded"
  .catch(err => console.error(err.message))
  .finally(() => console.log("done"));   // "done"
```

- Combinators: `Promise.all` (all succeed or first failure), `Promise.allSettled` (all outcomes), `Promise.race` (first settled), `Promise.any` (first fulfilled).

### Q58. How to catch error in promises?

**Answer:** Use `.catch()` at the end of the chain (or the second argument of `.then`), and with async/await wrap `await` in `try/catch`. A rejection or a thrown error anywhere in the chain skips to the nearest `catch`.

```js
// 1. .catch()
Promise.reject(new Error("boom"))
  .then(() => console.log("skipped"))
  .catch(err => console.log("caught:", err.message)); // caught: boom

// 2. throw inside then also goes to catch
Promise.resolve(1)
  .then(v => { throw new Error("bad " + v); })
  .catch(e => console.log(e.message));               // bad 1

// 3. async/await
async function load() {
  try {
    await Promise.reject(new Error("network"));
  } catch (e) {
    console.log("try/catch:", e.message);             // try/catch: network
  } finally {
    console.log("cleanup");                           // cleanup
  }
}
load();
```

- Unhandled rejections trigger `unhandledrejection` (browser) / crash warnings in Node.

### Q59. What are callbacks?

**Answer:** A callback is a function passed as an argument to another function, to be called later, either synchronously (e.g. `array.map`) or asynchronously (e.g. after a timer or I/O completes).

```js
function fetchUser(id, callback) {
  setTimeout(() => callback(null, { id, name: "Neha" }), 100);
}
fetchUser(1, (err, user) => {
  if (err) return console.error(err);
  console.log(user.name); // "Neha"
});
```

- Problem: deeply nested callbacks create **callback hell** (pyramid of doom) with scattered error handling; Promises and async/await solve this.

### Q60. Explain Promise chaining?

**Answer:** Each `.then()` returns a **new promise** that resolves with the handler's return value (or follows a returned promise), so async steps can be written as a flat sequence where each step receives the previous step's result.

```js
const delay = (v, ms) => new Promise(res => setTimeout(() => res(v), ms));

delay(1, 100)
  .then(v => { console.log(v); return v * 2; })         // 1
  .then(v => { console.log(v); return delay(v * 2, 100); }) // 2
  .then(v => { console.log(v); throw new Error("stop"); })  // 4
  .then(() => console.log("never runs"))
  .catch(e => { console.log("error:", e.message); return "recovered"; })
  .then(v => console.log(v));                             // recovered
```

**Output:**
```
1
2
4
error: stop
recovered
```

- Always `return` inside `then`; forgetting it breaks the chain (next step gets `undefined`).

### Q61. Three States of Promises?

**Answer:** A promise is **pending** (initial, not settled), **fulfilled** (resolved with a value) or **rejected** (failed with a reason). Once fulfilled or rejected it is **settled** and its state can never change again.

```js
const p = new Promise(resolve => setTimeout(() => resolve("ok"), 100));
console.log(p);              // Promise { <pending> }
p.then(() => console.log(p)); // Promise { 'ok' }  (fulfilled)

const r = new Promise((resolve, reject) => {
  reject("err");
  resolve("ignored");        // no effect - already settled
});
r.catch(e => console.log(e)); // "err"
```

### Q62. Explain Async and Await?

**Answer:** `async`/`await` is syntax over promises: an `async` function always returns a promise, and `await` pauses that function (not the thread) until the awaited promise settles, letting you write asynchronous code that reads like synchronous code.

```js
const getUser = () => new Promise(r => setTimeout(() => r({ id: 7 }), 100));
const getOrders = id => new Promise(r => setTimeout(() => r(["o1", "o2"]), 100));

async function showOrders() {
  try {
    const user = await getUser();          // waits, thread stays free
    const orders = await getOrders(user.id);
    console.log(user.id, orders);          // 7 ["o1", "o2"]
  } catch (e) {
    console.error(e);
  }
}
showOrders();
console.log("runs first"); // printed before "7 [...]"

// Run independent calls in parallel
// const [a, b] = await Promise.all([getUser(), getOrders(1)]);
```

### Q63. Why to make a promise synch?

**Answer:** We don't actually make it synchronous; `await` makes async code **look and flow** synchronously when later steps depend on earlier results. It improves readability, enables ordinary `try/catch`, loops and conditionals, while the main thread is still not blocked.

```js
// Steps depend on each other: sequential style is natural
async function checkout(cartId) {
  const cart = await getCart(cartId);
  const total = await calculateTotal(cart);
  if (total > 0) {
    await charge(total);
  }
  return "paid";
}
```

- Use when order matters (step B needs step A's result). For independent calls, prefer `Promise.all` to avoid unnecessary serialization.

### Q64. Does Async represent a promise?

**Answer:** Yes. An `async` function **always returns a promise**: a returned value is wrapped in a resolved promise, and a thrown error becomes a rejected promise.

```js
async function f() { return 42; }
async function g() { throw new Error("x"); }

console.log(f());                  // Promise { 42 }
console.log(f() instanceof Promise); // true
f().then(v => console.log(v));     // 42
g().catch(e => console.log(e.message)); // x
```

### Q65. Can we use Async without Await?

**Answer:** Yes. An `async` function without `await` runs fully synchronously until it returns, but its result is still wrapped in a promise. The reverse is not true: `await` is only allowed inside `async` functions (or at top level of ES modules).

```js
async function noAwait() {
  console.log("inside");
  return "value";
}
const p = noAwait();          // "inside" logs immediately (synchronously)
console.log(p);               // Promise { 'value' }
p.then(v => console.log(v));  // value

function normal() {
  // await fetch("/x");  // SyntaxError: await is only valid in async functions
}
```

### Q66. What are Micro and Macro queues?

**Answer:** They are two queues the event loop uses for pending callbacks. The **microtask queue** holds high-priority jobs (promise reactions, `await` continuations, `queueMicrotask`, `MutationObserver`); the **macrotask (task/callback) queue** holds regular tasks (`setTimeout`, `setInterval`, I/O, UI events, `MessageChannel`, `setImmediate` in Node).

| Aspect | Microtask queue | Macrotask queue |
|---|---|---|
| Sources | `Promise.then/catch/finally`, `await`, `queueMicrotask`, `MutationObserver`, `process.nextTick` (Node, own higher-priority queue) | `setTimeout`, `setInterval`, I/O, DOM events, `postMessage`, `setImmediate` (Node) |
| When processed | After current script/task, **entire queue drained** | **One** task per event-loop turn |
| Priority | Higher | Lower |
| Risk | Endless microtasks starve rendering and macrotasks | Small delays between tasks |

### Q67. Who executes first Micro or Macro?

**Answer:** Microtasks. After the current synchronous code (itself a macrotask) finishes, the event loop drains **all** microtasks, including ones added while draining, before it picks the next macrotask.

```js
setTimeout(() => console.log("macro"), 0);
Promise.resolve().then(() => console.log("micro"));
console.log("sync");
// Output: sync, micro, macro
```

### Q68. How will the code execute (testing Micro and Macro)?

**Answer:** Order is: all synchronous code -> all microtasks (in queue order, including newly queued ones) -> one macrotask -> its microtasks -> next macrotask.

```js
console.log("1: script start");

setTimeout(() => {
  console.log("8: setTimeout 1");
  Promise.resolve().then(() => console.log("9: micro inside timeout"));
}, 0);

setTimeout(() => console.log("10: setTimeout 2"), 0);

Promise.resolve()
  .then(() => console.log("4: promise 1"))
  .then(() => console.log("7: promise 2"));

queueMicrotask(() => console.log("5: queueMicrotask"));

(async () => {
  console.log("2: async fn body (sync part)");
  await null;
  console.log("6: after await");
})();

console.log("3: script end");
```

**Output:**
```
1: script start
2: async fn body (sync part)
3: script end
4: promise 1
5: queueMicrotask
6: after await
7: promise 2
8: setTimeout 1
9: micro inside timeout
10: setTimeout 2
```

Why:
- Lines 1, 2, 3 are synchronous (an async function runs synchronously until its first `await`).
- Microtasks queued during the script: `promise 1`, `queueMicrotask`, `after await` - run in that order.
- `promise 2` was queued only when `promise 1` ran, so it goes to the back of the microtask queue but still runs before any timer.
- First timer runs; its promise is a microtask, so it runs **before** the second timer.

### Q69. Can we schedule a MicroTask Manually?

**Answer:** Yes, with `queueMicrotask(callback)` (or indirectly with `Promise.resolve().then(callback)`; `process.nextTick` in Node has even higher priority).

```js
console.log("A");
setTimeout(() => console.log("D (macro)"), 0);
queueMicrotask(() => console.log("C (micro)"));
console.log("B");
// Output: A, B, C (micro), D (macro)
```

- Use it to defer work until the current operation completes but before rendering/next task (e.g. batching state updates). Avoid recursive microtasks: they block the page.

### Q70. Are Micro and Macro Task synch or Async?

**Answer:** Both are **asynchronous** mechanisms: their callbacks are deferred and run later, only after the current synchronous code finishes. But once a microtask or macrotask callback is picked, its code runs **synchronously** on the single main thread until it completes (it is never interrupted).

```js
Promise.resolve().then(() => console.log("micro"));
setTimeout(() => console.log("macro"), 0);
console.log("sync");
// sync, micro, macro - both deferred = asynchronous scheduling
```

### Q71. Explain Webworker?

**Answer:** A Web Worker is a browser feature that runs a JavaScript file on a **separate background thread**, so CPU-heavy work does not block the main (UI) thread. It has its own global scope and event loop and communicates with the main thread only via messages.

- No access to the DOM, `window` or `document`; has `self`, `fetch`, timers, `IndexedDB`, `importScripts`.
- Data is passed by **structured cloning** (copied) or **transferred** (ownership of e.g. `ArrayBuffer`).
- Types: dedicated workers, shared workers, service workers (network proxy/offline).
- Use cases: image processing, parsing large files/JSON, encryption, complex calculations.

### Q72. How to create WebWorker?

**Answer:** Put the worker code in a separate file and create it with `new Worker("file.js")`; then exchange messages using `postMessage` and `onmessage`, and stop it with `terminate()`.

```js
// main.js
const worker = new Worker("worker.js");          // or new Worker(url, { type: "module" })
worker.postMessage(40);                          // send input
worker.onmessage = e => console.log("Result:", e.data);
worker.onerror = e => console.error("Worker error:", e.message);
// worker.terminate();                           // stop when done
```

```js
// worker.js
function fib(n) { return n < 2 ? n : fib(n - 1) + fib(n - 2); }
self.onmessage = e => {
  const result = fib(e.data);                    // heavy CPU work off the UI thread
  self.postMessage(result);
};
```

**Output (main thread console):**
```
Result: 102334155
```

### Q73. What are postmessage and onmessage in webworker?

**Answer:** They are the communication channel between the main thread and the worker: `postMessage(data)` **sends** a message to the other side, and `onmessage` is the **event handler that receives** it, with the payload in `event.data`.

```js
// main.js
const w = new Worker("worker.js");
w.onmessage = (event) => console.log("Main got:", event.data);
w.postMessage({ numbers: [1, 2, 3, 4] });

// worker.js
self.onmessage = (event) => {
  const sum = event.data.numbers.reduce((a, b) => a + b, 0);
  self.postMessage({ sum });          // reply to main thread
};
```

**Output:**
```
Main got: { sum: 10 }
```

- Data is copied (structured clone), not shared; functions and DOM nodes cannot be sent.
- `addEventListener("message", ...)` is equivalent to `onmessage`.
- Large binary data can be transferred without copying: `w.postMessage(buf, [buf])`.

### Q74. Can Webworker update UI?

**Answer:** No. Workers have no access to the DOM (`document`, `window`), so they cannot update the UI directly. They must `postMessage` the result to the main thread, which then updates the DOM. (Exception: `OffscreenCanvas` transferred to a worker can be drawn on from there.)

```js
// main.js
worker.onmessage = e => {
  document.getElementById("result").textContent = e.data; // main thread updates UI
};
```

### Q75. WebWorker vs Async Task

**Answer:** Async tasks (callbacks, promises, async/await) still run your JavaScript on the **same main thread**, they just avoid waiting on I/O; Web Workers run JavaScript on a **separate thread**, giving true parallelism for CPU-bound work.

| Aspect | Async task (promise/callback) | Web Worker |
|---|---|---|
| Thread | Main thread | Separate background thread |
| Best for | I/O-bound (network, timers) | CPU-bound (heavy computation) |
| CPU-heavy code | Still blocks the UI | Does not block the UI |
| DOM access | Yes | No |
| Communication | Shared variables, return values | `postMessage` / `onmessage` (copied data) |
| Setup cost | None | Separate file, thread startup |

### Q76. WebWorker vs Promises

**Answer:** A Promise is just a way to **represent and compose** a future result on the current thread; it does not create a thread. A Web Worker **creates a new thread** to execute code in parallel. They are often combined: wrap a worker call in a promise.

| Aspect | Promise | Web Worker |
|---|---|---|
| What it is | Object for an eventual value | Background thread running a script |
| Parallelism | No (concurrency on main thread) | Yes (true parallel execution) |
| Heavy sync loop inside | Blocks UI | UI stays responsive |
| DOM access | Yes | No |
| API | `then`, `catch`, `await` | `postMessage`, `onmessage`, `terminate` |

```js
// Combining both
function runInWorker(input) {
  return new Promise((resolve, reject) => {
    const w = new Worker("worker.js");
    w.onmessage = e => { resolve(e.data); w.terminate(); };
    w.onerror = reject;
    w.postMessage(input);
  });
}
const result = await runInWorker(40);   // inside an async function / module
```

### Q77. Asynch vs Threads

**Answer:** Async is about **not waiting**: a single thread starts an operation and handles other work until the result arrives. Threads are about **doing multiple things at once**: separate execution units that can run in parallel on multiple cores.

| Aspect | Async (event loop) | Threads |
|---|---|---|
| Execution units | One thread, many tasks interleaved | Multiple threads |
| Parallel CPU work | No | Yes |
| Ideal workload | I/O-bound | CPU-bound |
| Shared-state bugs | Rare (no preemption mid-function) | Race conditions, deadlocks, need locks |
| Resource cost | Low | Higher (stack memory, context switching) |
| JS example | `fetch` + `await` | Web Worker / Node Worker Thread |

- In .NET terms: `async/await` frees the thread while waiting on I/O; `Task.Run`/`Parallel` uses additional threads for CPU work.

### Q78. Concurrency vs Parallelism

**Answer:** **Concurrency** is dealing with many tasks at once by interleaving them (they make progress in overlapping time periods, possibly on one core). **Parallelism** is doing many tasks at the exact same instant on multiple cores/threads.

| Aspect | Concurrency | Parallelism |
|---|---|---|
| Definition | Managing multiple tasks, interleaved | Executing multiple tasks simultaneously |
| Hardware | Possible on a single core | Requires multiple cores |
| Goal | Responsiveness, structure | Throughput, speed |
| JavaScript | Event loop, promises, async/await | Web Workers, Node Worker Threads |
| Analogy | One cook switching between dishes | Several cooks each making a dish |

```js
// Concurrency: both requests in flight on one thread
const [users, orders] = await Promise.all([fetch("/users"), fetch("/orders")]);

// Parallelism: two workers crunch numbers on separate cores
const w1 = new Worker("calc.js");
const w2 = new Worker("calc.js");
w1.postMessage(1e8);
w2.postMessage(2e8);
```

---

[<- Back to Module 6 - JavaScript](README.md)
