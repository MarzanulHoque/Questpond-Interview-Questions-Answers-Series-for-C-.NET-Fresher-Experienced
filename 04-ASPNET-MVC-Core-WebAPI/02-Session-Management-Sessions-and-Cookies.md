# Part 2: Session Management, Sessions and Cookies

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q26. What exactly is a session ?

**A session is server-side storage for one user. The server keeps a dictionary of values identified by a unique session ID, and the browser carries that ID in a cookie so the server can find the right data on each request.**

- In ASP.NET Core, `HttpContext.Session` is an `ISession` that stores `byte[]` values, with helpers `SetString` / `GetString` / `SetInt32`.
- Backed by `IDistributedCache`: in-memory, Redis or SQL Server.

### Q27. Explain "HTTP is a stateless protocol" ?

**Every HTTP request is independent. The server keeps no memory of earlier requests from the same client, so each request must carry everything needed to process it.**

- Pros: simplicity, scalability (any server can handle any request), resilience.
- Cons: identity and state must be rebuilt, which is why cookies, sessions and tokens exist.
- REST APIs deliberately stay stateless: a JWT is sent on every request.

### Q28. What are various way of doing session management ?

**Same as Q25. Client-side options are cookies, query strings, hidden fields and tokens. Server-side options are Session, TempData, cache and database. Request-scoped options are ViewData, ViewBag and `HttpContext.Items`.**

- Choose client-side for small, non-sensitive data and scalability.
- Choose server-side for sensitive or large data.
- For a web farm, use a **distributed** store (Redis or SQL) so all servers see the same session.

### Q29. Are sessions enabled by default ?

**No. In ASP.NET Core, session is opt-in. You must register the services (`AddSession` plus a distributed cache) and add the `UseSession()` middleware.** Calling `HttpContext.Session` without this throws `InvalidOperationException`.

### Q30. How to enable sessions in MVC core ?

**Call `AddDistributedMemoryCache()` and `AddSession()` in services, then `app.UseSession()` in the pipeline (after `UseRouting`, before the endpoints are mapped). Read and write through `HttpContext.Session`.**

```csharp
// Program.cs
builder.Services.AddDistributedMemoryCache();          // or AddStackExchangeRedisCache(...)
builder.Services.AddSession(options =>
{
    options.IdleTimeout = TimeSpan.FromMinutes(20);
    options.Cookie.HttpOnly = true;
    options.Cookie.IsEssential = true;                  // not blocked by GDPR consent
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
});

var app = builder.Build();
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.UseSession();
app.MapDefaultControllerRoute();
```

```csharp
// Controller
HttpContext.Session.SetString("UserName", "Shiv");
HttpContext.Session.SetInt32("CartCount", 3);
var name = HttpContext.Session.GetString("UserName");

// Complex objects: serialize to JSON
HttpContext.Session.SetString("Cart", JsonSerializer.Serialize(cart));
var cart = JsonSerializer.Deserialize<Cart>(HttpContext.Session.GetString("Cart")!);
```

### Q31. Are sessions variables shared(global) between users ?

**No. Session data is private to each user (each browser session ID). For data shared by all users, use a singleton service or `IMemoryCache` / `IDistributedCache`.**

- Two tabs in the same browser share the same session cookie, so they share a session.
- `Application` state from classic ASP.NET does not exist in Core. Use a singleton or cache instead.

### Q32. Do session variables use cookies ?

**Yes, by default. The session data stays on the server, but the session ID travels in a cookie (`.AspNetCore.Session`). The cookie only holds the encrypted ID, never the data.**

- If cookies are disabled, the session is lost. ASP.NET Core does not support cookieless sessions (URL-embedded IDs were a security risk).
- The ID cookie is encrypted with Data Protection, so web farms need a shared Data Protection key ring.

### Q33. What is a cookie ?

**A cookie is a small text name-value pair that the server asks the browser to store. The browser sends it back with every matching request. It is the basic client-side state mechanism.** (See Q23.)

| Attribute | Meaning |
|---|---|
| `Domain` / `Path` | Which requests the cookie is sent with |
| `Expires` / `Max-Age` | Persistent vs session cookie |
| `HttpOnly` | Not accessible to JavaScript (`document.cookie`), which mitigates XSS theft |
| `Secure` | Sent only over HTTPS |
| `SameSite` (`Strict`/`Lax`/`None`) | Controls cross-site sending, which mitigates CSRF |

### Q34. Explain idle time out in sessions ?

**Idle timeout is how long a session survives without activity. Each request resets the timer. If no request arrives within the timeout (default 20 minutes), the server discards the session data.**

```csharp
builder.Services.AddSession(o => o.IdleTimeout = TimeSpan.FromMinutes(30));
```

- It is a **sliding** expiration, not an absolute one.
- `IdleTimeout` applies to the server-side data. The session cookie itself is a browser-session cookie by default (`Cookie.MaxAge` can change that).
- After a timeout, the user gets a fresh empty session automatically.

### Q35. What does a Context means in HTTP ?

**`HttpContext` holds everything about the current HTTP request and response: the request, response, user, session, items, services and connection info. It is created per request and passed through the whole middleware pipeline.**

| Member | Purpose |
|---|---|
| `Request` | Path, query, headers, body, cookies |
| `Response` | Status code, headers, body, cookies |
| `User` | `ClaimsPrincipal` (authenticated identity) |
| `Session` | Session storage |
| `Items` | Per-request dictionary for sharing data between middleware |
| `RequestServices` | Scoped DI container |
| `Connection` | Remote IP, port |
| `RequestAborted` | Cancellation token |
| `TraceIdentifier` | Correlation ID |

- In controllers use `HttpContext`. In services inject `IHttpContextAccessor` (`AddHttpContextAccessor()`).

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
