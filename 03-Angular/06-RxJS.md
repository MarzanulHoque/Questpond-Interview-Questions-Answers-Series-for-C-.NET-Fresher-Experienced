# Part 6: RxJS (Q45-Q55)

[<- Module 3 - Angular](README.md)

### Q45. What is the full form of RxJS?

**Answer:** RxJS stands for **Reactive Extensions for JavaScript** - a library for reactive programming using Observables to compose asynchronous and event-based code.

---

### Q46. What is the purpose of RxJS?

**Answer:** RxJS makes it easy to work with asynchronous data streams (HTTP responses, user events, WebSockets, timers) by treating them as Observables that can be subscribed to and transformed/combined with operators.

- One uniform model for anything async: events, HTTP, timers, sockets.
- Powerful operators: `map`, `filter`, `debounceTime`, `switchMap`, `combineLatest`, `retry`.
- Cancellation (unsubscribe) - something Promises can't do.
- Angular uses it internally: HttpClient, Router events, Reactive Forms `valueChanges`, `EventEmitter`.

---

### Q47. What are Observables and Observers?

**Answer:** An **Observable** is a stream that emits data over time; an **Observer** is the consumer - an object with `next`, `error` and `complete` callbacks - that subscribes to the Observable to receive those values.

```typescript
const numbers$ = new Observable<number>(subscriber => {   // producer
  subscriber.next(1);
  subscriber.next(2);
  subscriber.complete();
});

const observer: Observer<number> = {                       // consumer
  next: v => console.log(v),
  error: e => console.error(e),
  complete: () => console.log('done')
};
numbers$.subscribe(observer);
```

- **Subject**: both an Observable and an Observer (multicast).
- **BehaviorSubject**: Subject with a current value; new subscribers immediately get the latest value.
- **ReplaySubject**: replays N previous values to new subscribers.

---

### Q48. Explain the use of Subscribe with sample code?

**Answer:** `subscribe()` connects an Observer to an Observable, starts its execution, and returns a `Subscription` that is used later to unsubscribe.

```typescript
const sub: Subscription = interval(1000).pipe(take(5)).subscribe({
  next: v => console.log('tick', v),
  error: e => console.error(e),
  complete: () => console.log('finished')
});
// later
sub.unsubscribe();
```

In Angular:
```typescript
this.searchCtrl.valueChanges.subscribe(term => this.search(term));
this.http.get<Customer[]>('/api/customers').subscribe(c => this.customers = c);
```

---

### Q49. How to unsubscribe in RxJS?

**Answer:** Call `unsubscribe()` on the `Subscription` (typically in `ngOnDestroy`), or prefer declarative approaches: the `async` pipe, `takeUntilDestroyed()`, `takeUntil(destroy$)`, `take(1)`/`first()`, or `toSignal()`.

```typescript
// 1. Manual
private sub!: Subscription;
ngOnInit() { this.sub = source$.subscribe(); }
ngOnDestroy() { this.sub.unsubscribe(); }

// 2. takeUntil + Subject (classic pattern)
private destroy$ = new Subject<void>();
ngOnInit() { source$.pipe(takeUntil(this.destroy$)).subscribe(); }
ngOnDestroy() { this.destroy$.next(); this.destroy$.complete(); }

// 3. takeUntilDestroyed (Angular 16+), in an injection context
constructor() { source$.pipe(takeUntilDestroyed()).subscribe(); }
```
```html
<!-- 4. async pipe subscribes and unsubscribes automatically -->
@for (c of customers$ | async; track c.id) { <li>{{ c.name }}</li> }
```

Why: long-lived streams (`interval`, `valueChanges`, Subjects in services) cause memory leaks if not unsubscribed. HttpClient Observables complete after one response, so they are lower risk, but unsubscribing also cancels in-flight requests.

---

### Q50. Explain the concept of operators with sample code?

**Answer:** Operators are pure functions that take an Observable and return a new, transformed Observable; they are chained inside `pipe()`. There are creation operators (`of`, `from`, `interval`) and pipeable operators (`map`, `filter`, `switchMap`, ...).

```typescript
of(1, 2, 3, 4, 5).pipe(
  filter(n => n % 2 === 0),
  map(n => n * 10)
).subscribe(console.log);   // 20, 40
```

Classic type-ahead search:
```typescript
this.searchCtrl.valueChanges.pipe(
  debounceTime(300),                         // wait for typing to pause
  distinctUntilChanged(),                    // ignore same value
  filter(term => term.length > 2),
  switchMap(term => this.svc.search(term)),  // cancel previous request
  catchError(() => of([]))
).subscribe(results => this.results = results);
```

---

### Q51. How to install RxJS?

**Answer:** It is installed automatically with every Angular project (it is listed in `package.json`). For a standalone install use `npm install rxjs`.

```bash
npm install rxjs
```
```typescript
import { Observable, of, Subject, map, filter, switchMap } from 'rxjs'; // v7.2+
// older style: import { map } from 'rxjs/operators';
```

---

### Q52. Differentiate between Promise and RxJS?

**Answer:** A Promise handles a single future value, is eager and cannot be cancelled; an RxJS Observable handles a stream of zero-to-many values, is lazy, cancellable and comes with a rich set of operators.

| | Promise | Observable (RxJS) |
|---|---|---|
| Values | Single value | Multiple values over time |
| Execution | Eager - runs when created | Lazy - runs on subscribe |
| Cancellation | Not cancellable | `unsubscribe()` cancels |
| Operators | `then`, `catch`, `finally` | 100+ (`map`, `retry`, `switchMap`, `debounceTime`...) |
| Retry | Manual | `retry()` built in |
| Sync/async | Always async | Can be sync or async |
| Sharing | Result shared with all `then` handlers | Unicast (cold) by default; Subjects/`shareReplay` multicast |
| Native | Built into JavaScript | Library |

Convert between them: `firstValueFrom(obs$)` / `lastValueFrom(obs$)` and `from(promise)`.

---

### Q53. In Angular where have you used RxJS?

**Answer:** In HttpClient calls, Reactive Forms `valueChanges`, Router events and `ActivatedRoute` params, sharing state between components via `BehaviorSubject` services, `@Output` (`EventEmitter` extends `Subject`), HTTP interceptors and NgRx effects.

Practical examples:
- Type-ahead search with `debounceTime` + `switchMap`.
- Parallel API calls with `forkJoin` (load dropdowns before showing a form).
- Polling with `interval` + `switchMap`.
- Retry and error handling with `retry`/`catchError` in interceptors.
- Real-time updates from SignalR wrapped in an Observable.
- Interop with signals via `toSignal` / `toObservable`.

---

### Q54. Which operators have you used from RxJS?

**Answer:** Commonly `map`, `filter`, `tap`, `switchMap`, `mergeMap`, `concatMap`, `debounceTime`, `distinctUntilChanged`, `catchError`, `retry`, `forkJoin`, `combineLatest`, `takeUntil`, `take`, `finalize` and `shareReplay`.

| Category | Operators | Typical use |
|---|---|---|
| Transform | `map`, `scan` | Shape an API response |
| Filter | `filter`, `take`, `first`, `distinctUntilChanged`, `debounceTime` | Search box, one-off reads |
| Flattening | `switchMap` (cancel previous), `mergeMap` (parallel), `concatMap` (in order), `exhaustMap` (ignore while busy) | Dependent HTTP calls, save button |
| Combination | `forkJoin`, `combineLatest`, `withLatestFrom`, `merge`, `zip` | Load multiple APIs together |
| Error | `catchError`, `retry` | Resilient HTTP |
| Utility | `tap`, `finalize`, `delay` | Logging, hide spinner |
| Multicast | `shareReplay` | Cache an HTTP result |
| Lifecycle | `takeUntil`, `takeUntilDestroyed` | Unsubscribe |

```typescript
forkJoin({ countries: this.api.countries(), roles: this.api.roles() })
  .pipe(finalize(() => this.loading = false))
  .subscribe(({ countries, roles }) => { this.countries = countries; this.roles = roles; });
```

---

### Q55. What is the Push/Reactive vs Pull/Imperative?

**Answer:** In **pull/imperative** code the consumer asks for data when it wants it (calling a function, iterating an array); in **push/reactive** code the producer pushes data to the consumer whenever it becomes available, and the consumer just reacts (Observables, events, signals).

| | Pull / Imperative | Push / Reactive |
|---|---|---|
| Who decides when data arrives | Consumer | Producer |
| Examples | Function call, iterator, `array.forEach` | Observable, DOM events, Promise |
| Style | Step-by-step "how" | Declarative "what to do when" |
| Async handling | Callbacks / polling | Natural streams + operators |

```typescript
// Pull
const price = getPrice();                 // I ask, I get it now

// Push
price$.subscribe(p => this.price = p);    // notify me whenever it changes
```

---

[<- Back to Module 3 - Angular](README.md)
