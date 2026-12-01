# Part 7: Interceptors (Q56-Q59)

[<- Module 3 - Angular](README.md)

### Q56. What are Interceptors in Angular?

**Answer:** HTTP interceptors are middleware for `HttpClient`: they sit between your code and the server and can inspect or transform every outgoing request and incoming response in one central place.

- Similar in spirit to ASP.NET Core middleware / `DelegatingHandler`.
- Requests are immutable - you `clone()` them to modify.
- Run as a chain in the order they are registered (responses flow back in reverse order).

---

### Q57. How to implement Interceptors?

**Answer:** Modern Angular (15+) uses **functional interceptors** registered with `provideHttpClient(withInterceptors([...]))`; the classic approach is a class implementing `HttpInterceptor` registered with the `HTTP_INTERCEPTORS` multi-provider.

Functional (Angular 15+, recommended):
```typescript
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).token();
  const authReq = token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req;
  return next(authReq);
};

// app.config.ts
export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(withInterceptors([authInterceptor, errorInterceptor]))]
};
```

Class-based (classic):
```typescript
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  constructor(private auth: AuthService) {}
  intercept(req: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {
    const authReq = req.clone({ setHeaders: { Authorization: `Bearer ${this.auth.token}` } });
    return next.handle(authReq);
  }
}

// AppModule
providers: [{ provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true }]
// (standalone apps can keep class interceptors with provideHttpClient(withInterceptorsFromDi()))
```

---

### Q58. Give some uses of Interceptors?

**Answer:** Adding auth tokens/headers, global error handling, logging and timing, showing/hiding a loading spinner, retrying failed requests, caching, setting the base URL, and transforming request/response bodies.

```typescript
export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const router = inject(Router);
  const loader = inject(LoaderService);
  loader.show();
  return next(req).pipe(
    retry({ count: 1, delay: 500 }),
    catchError((err: HttpErrorResponse) => {
      if (err.status === 401) router.navigate(['/login']);
      return throwError(() => err);
    }),
    finalize(() => loader.hide())
  );
};
```

Common uses:
- Attach JWT `Authorization` header / refresh expired tokens.
- Central error handling (401 redirect, 500 toast).
- Spinner / busy indicator.
- Logging request duration.
- Caching GET responses.
- Prefixing API base URL, adding correlation IDs or culture headers.

---

### Q59. Can we provide multiple Interceptors?

**Answer:** Yes. Register several interceptors and they run in the order they are provided for requests, and in reverse order for responses. In the classic approach, `multi: true` is mandatory so each registration adds to the list instead of replacing it.

```typescript
// Functional
provideHttpClient(withInterceptors([loggingInterceptor, authInterceptor, errorInterceptor]))

// Classic
providers: [
  { provide: HTTP_INTERCEPTORS, useClass: LoggingInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: AuthInterceptor, multi: true },
  { provide: HTTP_INTERCEPTORS, useClass: ErrorInterceptor, multi: true }
]
```

Request: Logging -> Auth -> Error -> server; Response: Error -> Auth -> Logging.

---

[<- Back to Module 3 - Angular](README.md)
