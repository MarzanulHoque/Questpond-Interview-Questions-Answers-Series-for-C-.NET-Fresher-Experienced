# Part 5: WebAPI and REST

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q54. What is WebAPI ?

**ASP.NET Core Web API is a framework for building HTTP services (usually RESTful, returning JSON) that any client can call: browsers, SPAs, mobile apps, IoT devices and other servers.**

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController(IProductService svc) : ControllerBase
{
    [HttpGet]           public IEnumerable<ProductDto> GetAll() => svc.GetAll();
    [HttpGet("{id}")]   public ActionResult<ProductDto> Get(int id) => svc.Get(id) is { } p ? p : NotFound();
}

// Or a Minimal API
app.MapGet("/api/products/{id}", (int id, IProductService svc) =>
    svc.Get(id) is { } p ? Results.Ok(p) : Results.NotFound());
```

### Q55. What is the advantage of WebAPI ?

**It is a lightweight, HTTP-native way to expose data to any client on any platform, using standard verbs, status codes and formats (JSON or XML), without SOAP overhead.**

- Works with any client: Angular, React, mobile, desktop, third parties.
- Uses HTTP features: verbs, status codes, caching, content negotiation.
- Lightweight JSON payloads, which perform better than SOAP/XML.
- Built-in model binding, validation (`[ApiController]` returns automatic 400s), routing, DI and filters.
- Easy to version, document (OpenAPI/Swagger), test and host (Kestrel, IIS, containers).

### Q56. Explain REST and Architectural constraints of REST?

**REST (Representational State Transfer) is an architectural style, defined by Roy Fielding, where everything is a resource identified by a URI. Resources are manipulated with standard HTTP verbs, and the design follows six constraints.**

| Constraint | Meaning |
|---|---|
| **Client-Server** | UI and data storage are separated and evolve independently |
| **Stateless** | Each request carries all the info it needs. No server-side session |
| **Cacheable** | Responses declare whether they can be cached (`Cache-Control`, `ETag`) |
| **Uniform Interface** | Resource URIs, standard verbs, self-descriptive messages, HATEOAS |
| **Layered System** | Client can't tell if it talks to the server or a proxy or load balancer |
| **Code on Demand** (optional) | Server may send executable code (for example JS) |

| Verb | Use | Idempotent | Typical success code |
|---|---|---|---|
| GET | Read | Yes | 200 |
| POST | Create | No | 201 + Location |
| PUT | Replace | Yes | 200 / 204 |
| PATCH | Partial update | Not guaranteed | 200 / 204 |
| DELETE | Delete | Yes | 204 |

- Good URIs use nouns, not verbs: `GET /api/orders/5/items`, not `/api/getOrderItems?id=5`.

### Q57. Can we use TCPIP protocol with Web API?

**Not directly. Web API is built on HTTP (an application-layer protocol). HTTP itself runs over TCP/IP (or QUIC/UDP for HTTP/3), so Web API uses TCP underneath, but you can't expose it over raw TCP, named pipes or MSMQ the way WCF could.**

- For raw TCP or other transports, use WCF (CoreWCF), gRPC (HTTP/2), sockets, or SignalR / WebSockets for real-time communication.

### Q58. How WebAPI different from MVC controller ?

**An MVC controller returns views (HTML) for browsers. A Web API controller returns data (JSON/XML) for any client. In ASP.NET Core both are unified: MVC derives from `Controller` and APIs from `ControllerBase` with `[ApiController]`.**

| | MVC Controller | Web API Controller |
|---|---|---|
| Base class (Core) | `Controller` | `ControllerBase` (no view support) |
| Returns | Views (HTML), redirects | Data (JSON/XML), status codes |
| Attribute | — | `[ApiController]`: auto 400 on invalid model, binding inference, ProblemDetails |
| Routing | Conventional (`{controller}/{action}/{id?}`) | Attribute routing (`[Route("api/[controller]")]`) |
| Content negotiation | No | Yes |
| Client | Browser | Any (SPA, mobile, services) |
| Classic .NET Framework | `System.Web.Mvc.Controller` | `System.Web.Http.ApiController` (separate stack) |

### Q59. What is content negotiations in Web API ?

**Content negotiation (conneg) is how the server picks the response format based on the client's `Accept` header, for example JSON or XML, using the registered output formatters.**

```http
GET /api/products/1
Accept: application/xml
```

```csharp
builder.Services.AddControllers(o =>
{
    o.RespectBrowserAcceptHeader = true;
    o.ReturnHttpNotAcceptable = true;      // 406 if format unsupported
}).AddXmlSerializerFormatters();
```

- The default is JSON (`System.Text.Json`). `[Produces("application/json")]` forces a format.
- The request body format is chosen by the `Content-Type` header (input formatters). An unsupported type returns 415.

### Q60. WebAPI vs WCF ?

**WCF is a SOAP-based, multi-transport (HTTP, TCP, named pipes, MSMQ) framework with heavy configuration. Web API is a lightweight, HTTP-only, REST-friendly framework. Web API (or gRPC) is the modern choice. WCF server is not part of .NET Core; CoreWCF is a community port.**

| | WCF | Web API |
|---|---|---|
| Protocols | HTTP, TCP, Named Pipes, MSMQ | HTTP/HTTPS only |
| Message format | SOAP/XML (mainly) | JSON, XML, any (conneg) |
| Style | Service/operation-based (RPC) | Resource-based (REST) |
| Configuration | Heavy (bindings, endpoints, contracts) | Minimal, code-based |
| WS-* standards (WS-Security, transactions) | Yes | No |
| Clients | .NET proxies, SOAP clients | Any HTTP client, browsers |
| Platform | .NET Framework (CoreWCF for .NET) | Cross-platform .NET |
| Use today | Legacy/enterprise SOAP | New HTTP APIs |

### Q61. WCF REST vs WebAPI REST ?

**WCF REST (`webHttpBinding`, `[WebGet]`/`[WebInvoke]`) bolted REST onto a SOAP-oriented framework, with lots of configuration and limited HTTP control. Web API was designed for HTTP and REST from the start.**

| | WCF REST | Web API |
|---|---|---|
| Design | SOAP framework adapted for REST | Built for HTTP/REST |
| Config | `webHttpBinding`, behaviors in config | Convention and attributes |
| Routing | `UriTemplate` | Full routing (attribute/conventional) |
| Content negotiation | Limited | Full, extensible formatters |
| HTTP control (status, headers) | Awkward (`WebOperationContext`) | First class (`IActionResult`) |
| Testability, DI, filters | Limited | Built in |
| Status | Legacy | Recommended |

### Q62. How to return HTTP status codes ?

**Return `IActionResult` / `ActionResult<T>` and use the `ControllerBase` helpers (`Ok()`, `CreatedAtAction()`, `NoContent()`, `BadRequest()`, `NotFound()`, `Unauthorized()`, `Forbid()`, `StatusCode(n)`), or `Results.*` / `TypedResults.*` in Minimal APIs.**

```csharp
[HttpGet("{id}")]
public ActionResult<ProductDto> Get(int id)
{
    var p = _svc.Get(id);
    if (p is null) return NotFound();                        // 404
    return Ok(p);                                            // 200
}

[HttpPost]
public IActionResult Create(CreateProductDto dto)
{
    if (!ModelState.IsValid) return BadRequest(ModelState);  // 400 (auto with [ApiController])
    var id = _svc.Create(dto);
    return CreatedAtAction(nameof(Get), new { id }, dto);    // 201 + Location header
}

[HttpDelete("{id}")]
public IActionResult Delete(int id) { _svc.Delete(id); return NoContent(); }   // 204

return Conflict();                                  // 409
return StatusCode(StatusCodes.Status503ServiceUnavailable);
return Problem("Payment gateway down", statusCode: 502);   // RFC 7807 ProblemDetails

// Minimal API
app.MapGet("/p/{id}", (int id) => id > 0 ? TypedResults.Ok(id) : Results.NotFound());
```

| Code | Meaning |
|---|---|
| 200 OK / 201 Created / 204 No Content | Success |
| 301/302 / 304 Not Modified | Redirect / cache |
| 400 Bad Request | Validation or malformed input |
| 401 Unauthorized | Not authenticated (missing or invalid token) |
| 403 Forbidden | Authenticated but not allowed |
| 404 Not Found / 405 Method Not Allowed / 409 Conflict | Resource issues |
| 415 Unsupported Media Type / 422 Unprocessable Entity / 429 Too Many Requests | Payload / rate limit |
| 500 Internal Server Error / 502 / 503 / 504 | Server-side failures |

### Q63. For error which status code is returned ?

**For client errors return a 4xx code (400 validation, 401 unauthenticated, 403 forbidden, 404 not found, 409 conflict, 422 semantic validation). For unhandled server exceptions return 500 Internal Server Error, with a ProblemDetails body and no stack trace.**

```csharp
// Global error handling (.NET 8)
builder.Services.AddProblemDetails();
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();

public class GlobalExceptionHandler(ILogger<GlobalExceptionHandler> log) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(HttpContext ctx, Exception ex, CancellationToken ct)
    {
        log.LogError(ex, "Unhandled");
        ctx.Response.StatusCode = ex switch
        {
            KeyNotFoundException        => StatusCodes.Status404NotFound,
            UnauthorizedAccessException => StatusCodes.Status403Forbidden,
            _                           => StatusCodes.Status500InternalServerError
        };
        await ctx.Response.WriteAsJsonAsync(new ProblemDetails
        {
            Status = ctx.Response.StatusCode, Title = "An error occurred"
        }, ct);
        return true;
    }
}
```

- Never return 200 with an error body. Clients and monitoring tools rely on the status code.

### Q64. How did you secure your web API ?

**Use layers: HTTPS everywhere, JWT bearer authentication (issued by our auth service or an identity provider through OAuth2/OIDC), `[Authorize]` with role- and policy-based authorization, input validation, CORS restrictions, rate limiting, and secrets kept in Key Vault.**

- **Transport**: HTTPS only, HSTS (`app.UseHsts()`), `UseHttpsRedirection`.
- **Authentication**: JWT bearer tokens with short expiry, refresh tokens, validation of issuer, audience, lifetime and signature. Or an IdP such as Entra ID, Auth0, Duende IdentityServer or Keycloak.
- **Authorization**: `[Authorize(Roles="Admin")]`, policy/claims-based, resource-based checks (to prevent IDOR).
- **Input**: model validation, parameterized queries / EF (SQL injection), payload size limits.
- **CORS**: allow only known origins. Never use `AllowAnyOrigin` together with credentials.
- **Rate limiting**: `builder.Services.AddRateLimiter(...)` (built in since .NET 7).
- **Secrets**: no secrets in code or appsettings. Use Key Vault, managed identity and User Secrets.
- **Other**: API keys for server-to-server calls, security headers, logging/monitoring, no stack traces in responses, API gateway/WAF.

### Q65. How do current JS frameworks work with webAPI ?

**SPAs (Angular, React, Vue) render the UI in the browser and call the Web API over HTTP (`fetch`, `axios`, Angular `HttpClient`). They exchange JSON, attach the JWT in the `Authorization` header (or rely on an HttpOnly cookie), and the API enables CORS if it is on a different origin.**

```csharp
builder.Services.AddCors(o => o.AddPolicy("spa", p =>
    p.WithOrigins("https://app.example.com").AllowAnyHeader().AllowAnyMethod().AllowCredentials()));
app.UseCors("spa");
```

```ts
// Angular
this.http.get<Product[]>('/api/products').subscribe(p => this.products = p);
```

- Hosting options: SPA served from `wwwroot` with `MapFallbackToFile("index.html")`, a separate origin with CORS, or the **BFF (Backend-for-Frontend)** pattern, where the server keeps tokens and the SPA uses a cookie.
- API contracts are often generated from OpenAPI (NSwag, openapi-generator).

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
