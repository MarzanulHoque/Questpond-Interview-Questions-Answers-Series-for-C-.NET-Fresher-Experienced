# Part 4: HTTP Calls, Emitters and Routing (Q35-Q41)

[<- Module 3 - Angular](README.md)

### Q35. How to make HTTP calls using Angular?

**Answer:** Use the `HttpClient` service: register it (`provideHttpClient()` or `HttpClientModule`), inject it into a service, and call `get/post/put/delete`, which return Observables you subscribe to.

```typescript
// main.ts / app.config.ts (Angular 15+)
bootstrapApplication(AppComponent, {
  providers: [provideHttpClient(withInterceptors([authInterceptor]))]
});
// Classic: imports: [HttpClientModule] in AppModule
```
```typescript
@Injectable({ providedIn: 'root' })
export class CustomerService {
  private http = inject(HttpClient);
  private url = 'https://localhost:5001/api/customers';

  getAll(): Observable<Customer[]> { return this.http.get<Customer[]>(this.url); }
  getById(id: number) { return this.http.get<Customer>(`${this.url}/${id}`); }
  add(c: Customer) { return this.http.post<Customer>(this.url, c); }
  update(c: Customer) { return this.http.put<void>(`${this.url}/${c.id}`, c); }
  delete(id: number) { return this.http.delete<void>(`${this.url}/${id}`); }
  search(name: string) {
    return this.http.get<Customer[]>(this.url, { params: { name }, headers: { 'X-Trace': '1' } });
  }
}
```
```typescript
// component
ngOnInit() { this.svc.getAll().subscribe(data => this.customers = data); }
```

- HttpClient automatically parses JSON and is strongly typed via generics.
- Calls are **lazy/cold**: nothing is sent until you subscribe (or use the `async` pipe).
- The ASP.NET Core API must allow the Angular origin via **CORS** (or use a dev proxy `proxy.conf.json`).

---

### Q36. What is the need of Subscribe function?

**Answer:** HttpClient methods return a cold Observable - the request is only executed when someone subscribes. `subscribe()` triggers execution and registers callbacks to receive the data, the error and the completion.

```typescript
this.svc.getAll().subscribe({
  next: data => this.customers = data,
  error: err => this.errorMsg = err.message,
  complete: () => console.log('done')
});
```

- No subscribe = no HTTP request.
- Each subscribe = a new request (use `shareReplay` to share).
- Alternatives that subscribe for you: the `async` pipe (`customers$ | async`) and `toSignal()`.

---

### Q37. How to handle errors when HTTP fails?

**Answer:** Handle errors in the `error` callback of `subscribe`, or in the pipeline with the RxJS `catchError` (often combined with `retry`), and handle global concerns (401, logging, toast) in an HTTP interceptor.

```typescript
getAll(): Observable<Customer[]> {
  return this.http.get<Customer[]>(this.url).pipe(
    retry(2),
    catchError((err: HttpErrorResponse) => {
      if (err.status === 0) console.error('Network/client error', err.error);
      else console.error(`API returned ${err.status}`, err.error);
      return throwError(() => new Error('Could not load customers'));
      // or return of([]) to fall back to an empty list
    })
  );
}
```
```typescript
this.svc.getAll().subscribe({
  next: d => this.customers = d,
  error: e => this.errorMsg = e.message
});
```

Global: an interceptor that catches 401 -> redirect to login, 500 -> show a notification (see Part 7).

---

### Q38. How to pass data between components?

**Answer:** It depends on the relationship: parent -> child with `@Input`, child -> parent with `@Output` + `EventEmitter`, parent accessing child with `@ViewChild`, unrelated components via a shared service (Subject/BehaviorSubject or signals), and between routes via route parameters, query params or navigation state.

| Relationship | Technique |
|---|---|
| Parent -> Child | `@Input()` / `input()` |
| Child -> Parent | `@Output()` + `EventEmitter` / `output()` |
| Parent reads child directly | `@ViewChild` / template reference variable |
| Siblings / unrelated | Shared service with `BehaviorSubject` or `signal` |
| Across routes | Route params, query params, `history.state`, resolver |
| App-wide state | NgRx / signal store, or a service |
| Persist across reloads | localStorage / sessionStorage |

---

### Q39. What are input, output and event emitters?

**Answer:** `@Input` lets a parent pass data **into** a child; `@Output` exposes an `EventEmitter` that the child uses to **emit** events/data out to the parent.

```typescript
// child
@Component({
  selector: 'app-customer-row',
  template: `{{ customer.name }} <button (click)="remove()">Delete</button>`
})
export class CustomerRowComponent {
  @Input({ required: true }) customer!: Customer;
  @Output() deleted = new EventEmitter<number>();
  remove() { this.deleted.emit(this.customer.id); }
}
```
```html
<!-- parent -->
<app-customer-row [customer]="c" (deleted)="onDeleted($event)"></app-customer-row>
```

Signal-based equivalents (v17.1+):
```typescript
customer = input.required<Customer>();   // read as this.customer()
deleted = output<number>();              // this.deleted.emit(id)
```

---

### Q40. How to pass data during routing?

**Answer:** Use route parameters (`/customer/5`), query parameters (`?tab=orders`), static `data` in the route config, a resolver, or navigation `state`; read them with `ActivatedRoute` (or directly as component inputs with `withComponentInputBinding()`).

```typescript
// route config
{ path: 'customer/:id', component: CustomerComponent, data: { title: 'Customer' },
  resolve: { customer: customerResolver } }

// navigate
this.router.navigate(['/customer', 5], { queryParams: { tab: 'orders' }, state: { from: 'list' } });
```
```html
<a [routerLink]="['/customer', 5]" [queryParams]="{ tab: 'orders' }">View</a>
```
```typescript
// read
private route = inject(ActivatedRoute);
ngOnInit() {
  const id = this.route.snapshot.paramMap.get('id');            // one-time read
  this.route.paramMap.subscribe(p => this.load(+p.get('id')!));  // reacts to param changes
  const tab = this.route.snapshot.queryParamMap.get('tab');
  const title = this.route.snapshot.data['title'];
  const from = history.state.from;
}
```

Modern shortcut: `provideRouter(routes, withComponentInputBinding())`, then `@Input() id!: string;` receives the route param directly.

---

### Q41. Is it a good practice to pass data using services?

**Answer:** Yes - for sharing data between unrelated/sibling components or across routes, a shared singleton service (with `BehaviorSubject` or signals) is a recommended pattern. For simple parent-child communication, `@Input`/`@Output` is clearer and preferred.

```typescript
@Injectable({ providedIn: 'root' })
export class CartService {
  private items$ = new BehaviorSubject<Item[]>([]);
  readonly items = this.items$.asObservable();       // expose read-only
  add(i: Item) { this.items$.next([...this.items$.value, i]); }
}

// signal version
@Injectable({ providedIn: 'root' })
export class CartStore {
  readonly items = signal<Item[]>([]);
  readonly count = computed(() => this.items().length);
  add(i: Item) { this.items.update(x => [...x, i]); }
}
```

Cautions:
- Expose read-only streams; mutate only through methods.
- Data is lost on page refresh (persist if needed).
- Watch the provider scope - a service listed in a component's `providers` gets a separate instance.
- For large, complex state, consider NgRx or a signal store.

---

[<- Back to Module 3 - Angular](README.md)
