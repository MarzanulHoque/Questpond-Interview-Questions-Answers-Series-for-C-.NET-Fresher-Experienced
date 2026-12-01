# Part 6: JWT, Principal, Claims, Roles, Refresh Tokens, OpenID, OAuth

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q66. How does Token based Authentication works?

**The user logs in once with credentials. The server validates them and issues a signed token (usually a JWT). The client sends that token on every request (`Authorization: Bearer <token>`), and the server validates the signature and expiry without storing any session.**

1. Client → `POST /api/auth/login` with username and password.
2. Server validates the credentials, creates a JWT with claims (user ID, roles), and signs it with a secret or private key.
3. Server returns the access token (plus a refresh token).
4. Client stores the token and sends `Authorization: Bearer eyJ...` on every API call.
5. The JWT bearer middleware validates the signature, issuer, audience and expiry, then builds `HttpContext.User`.
6. `[Authorize]` allows or denies access. An invalid or missing token gets **401**. Insufficient rights get **403**.

- Stateless and scalable (no server session), works across domains and for mobile, and suits microservices.

### Q67. Why is it called JWT Token?

**JWT stands for JSON Web Token (RFC 7519). It is a compact, URL-safe token whose payload is a JSON object of claims, digitally signed (JWS) and optionally encrypted (JWE).** Pronounced "jot". "JWT token" is technically redundant, like "ATM machine".

### Q68. Explain the 3 sections of JWT Token?

**A JWT is `header.payload.signature`. Each part is Base64Url-encoded and separated by dots.**

| Section | Contains | Example |
|---|---|---|
| **Header** | Token type and signing algorithm | `{"alg":"HS256","typ":"JWT"}` |
| **Payload** | Claims: registered (`iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti`), public, and private (`role`, `email`) | `{"sub":"42","role":"Admin","exp":1767225600}` |
| **Signature** | `HMACSHA256(base64Url(header) + "." + base64Url(payload), secret)`, or RSA/ECDSA with a private key | Proves integrity and authenticity |

- The payload is **encoded, not encrypted**. Anyone can decode it (for example on jwt.io).
- If the payload is changed, the signature check fails, so the token is tamper-evident.
- HS256 uses a symmetric shared secret. RS256/ES256 uses an asymmetric key pair: the IdP signs with the private key and APIs verify with the public key (via JWKS). Asymmetric is preferred for distributed systems.

### Q69. What are Identity and claims ?

**A claim is a single statement about the user as a type-value pair (for example `email = a@b.com`, `role = Admin`). An identity (`ClaimsIdentity`) is a set of claims issued by one authority, which together describe who the user is according to that authority.**

```csharp
var claims = new List<Claim>
{
    new(ClaimTypes.NameIdentifier, "42"),
    new(ClaimTypes.Name, "shiv"),
    new(ClaimTypes.Role, "Admin"),
    new("department", "Finance")
};
var identity  = new ClaimsIdentity(claims, JwtBearerDefaults.AuthenticationScheme);
var principal = new ClaimsPrincipal(identity);
```

- Analogy: a driving licence is an **identity**. Name, date of birth and licence class are its **claims**. The issuing government is the **issuer**.

### Q70. Differentiate between Authentication VS Authorization ?

**Authentication answers "who are you?" by verifying identity. Authorization answers "what are you allowed to do?" by checking permissions. Authentication always happens first.**

| | Authentication | Authorization |
|---|---|---|
| Question | Who are you? | What can you do? |
| Mechanism | Password, JWT, cookie, OAuth/OIDC, MFA | Roles, claims, policies, resource checks |
| Failure HTTP code | **401 Unauthorized** | **403 Forbidden** |
| ASP.NET Core | `AddAuthentication` + `UseAuthentication()` | `AddAuthorization` + `UseAuthorization()`, `[Authorize]` |
| Result | `HttpContext.User` populated | Access granted or denied |

### Q71. Claims vs Roles ?

**A role is a coarse group label (Admin, Manager). A claim is any fine-grained attribute (age, department, subscription level, permission). In .NET a role is just a special claim type (`ClaimTypes.Role`), and claims with policies give more flexible authorization.**

| | Roles | Claims |
|---|---|---|
| Granularity | Coarse (group membership) | Fine-grained attributes |
| Example | `Admin`, `HR` | `department=Finance`, `age=25`, `permission=orders.delete` |
| Check | `[Authorize(Roles = "Admin,HR")]` | `[Authorize(Policy = "FinanceOnly")]` |
| Flexibility | Role explosion as rules grow | Rich policies, combinable |

```csharp
builder.Services.AddAuthorization(o =>
{
    o.AddPolicy("FinanceOnly", p => p.RequireClaim("department", "Finance"));
    o.AddPolicy("Adult", p => p.RequireAssertion(c =>
        int.TryParse(c.User.FindFirst("age")?.Value, out var a) && a >= 18));
});
```

### Q72. Principal vs Identity

**An Identity (`ClaimsIdentity`) is one set of claims from one authentication source. A Principal (`ClaimsPrincipal`) represents the user (the security context) and can hold multiple identities. `HttpContext.User` is the principal.**

| | Identity (`ClaimsIdentity`) | Principal (`ClaimsPrincipal`) |
|---|---|---|
| Represents | Who you are according to one issuer | The user and all of their identities |
| Contains | Claims, `AuthenticationType`, `IsAuthenticated`, `Name` | `Identities` collection, `Claims`, `IsInRole()`, `FindFirst()` |
| Analogy | Passport, driving licence | You, holding the passport and the licence |
| Access | `User.Identity` | `User` / `HttpContext.User` |

### Q73. Can we put critical information in JWT Token ?

**No. A signed JWT is only Base64Url-encoded, not encrypted, so anyone who gets the token can read its payload. Never put passwords, card numbers, SSNs or secrets in it.** Signing prevents tampering, not reading.

- Include only the minimum: user ID (`sub`), roles or permissions, and expiry.
- Keep tokens small, because they travel on every request.
- If confidential data must be inside, use **JWE** (encrypted JWT), or send an opaque reference token and look the data up on the server.

### Q74. How do you create JWT Token in MVC ?

**Build a list of claims, create a `SigningCredentials` from a secret key (kept in configuration or Key Vault), create a `JwtSecurityToken` (or a `SecurityTokenDescriptor`) with issuer, audience and expiry, and serialize it with `JwtSecurityTokenHandler.WriteToken`.** (Package: `Microsoft.AspNetCore.Authentication.JwtBearer`.)

```json
"Jwt": { "Issuer": "https://auth.myapp.com", "Audience": "myapp-api", "Key": "<from secrets/KeyVault, at least 32 bytes>" }
```

```csharp
public class TokenService(IOptions<JwtSettings> opt)
{
    private readonly JwtSettings _jwt = opt.Value;

    public string CreateAccessToken(AppUser user, IEnumerable<string> roles)
    {
        var claims = new List<Claim>
        {
            new(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
            new(JwtRegisteredClaimNames.Email, user.Email),
            new(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString())
        };
        claims.AddRange(roles.Select(r => new Claim(ClaimTypes.Role, r)));

        var key   = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwt.Key));
        var creds = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _jwt.Issuer,
            audience: _jwt.Audience,
            claims: claims,
            notBefore: DateTime.UtcNow,
            expires: DateTime.UtcNow.AddMinutes(15),       // short-lived
            signingCredentials: creds);

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}

[HttpPost("login")]
[AllowAnonymous]
public async Task<IActionResult> Login(LoginDto dto)
{
    var user = await _users.ValidateAsync(dto.UserName, dto.Password);
    if (user is null) return Unauthorized();               // 401
    var access  = _tokens.CreateAccessToken(user, user.Roles);
    var refresh = await _tokens.CreateRefreshTokenAsync(user.Id);
    return Ok(new { accessToken = access, refreshToken = refresh });
}
```

- `JsonWebTokenHandler` (`Microsoft.IdentityModel.JsonWebTokens`) is the newer, faster handler and the default for validation in .NET 8.
- .NET 8 also offers ASP.NET Core Identity API endpoints (`MapIdentityApi<TUser>()`) for built-in bearer tokens.

### Q75. What HTTP status code do you send for unauthorized access ?

**401 Unauthorized when the user is not authenticated (no token, or an invalid or expired token). 403 Forbidden when the user is authenticated but lacks permission. The name "401 Unauthorized" is misleading: it really means "unauthenticated".**

| Scenario | Code | Helper |
|---|---|---|
| Missing, invalid or expired token | **401** (+ `WWW-Authenticate: Bearer` header) | `Unauthorized()` / `Challenge()` |
| Valid token, wrong role or policy | **403** | `Forbid()` |
| Hide existence of a resource from unauthorized users | 404 (sometimes) | `NotFound()` |

- Clients usually react to 401 by refreshing the token or redirecting to login, and to 403 by showing "access denied".

### Q76. Where is Token Checked in ASP.NET MVC ?

**In the authentication middleware (`app.UseAuthentication()`), using the JWT bearer handler. It reads the `Authorization` header, validates the token per `TokenValidationParameters`, and sets `HttpContext.User`. The authorization middleware and `[Authorize]` then enforce access.**

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(o =>
    {
        o.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,           ValidIssuer = cfg["Jwt:Issuer"],
            ValidateAudience = true,         ValidAudience = cfg["Jwt:Audience"],
            ValidateLifetime = true,         ClockSkew = TimeSpan.FromSeconds(30), // default is 5 minutes
            ValidateIssuerSigningKey = true,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(cfg["Jwt:Key"]!))
        };
        // With an IdP instead: o.Authority = "https://login.example.com"; o.Audience = "myapp-api";
    });
builder.Services.AddAuthorization();

app.UseAuthentication();   // validates token, builds User
app.UseAuthorization();    // enforces [Authorize]
app.MapControllers();
```

- `JwtBearerEvents` (`OnMessageReceived`, `OnTokenValidated`, `OnAuthenticationFailed`, `OnChallenge`) let you customize the process, for example reading the token from a cookie or a SignalR query string.
- In classic ASP.NET MVC 5 / Web API 2 this was done with OWIN middleware or a custom `AuthorizationFilter` / `DelegatingHandler`.

### Q77. What is use of Authorize Attribute ?

**`[Authorize]` marks a controller or action as protected. Only authenticated users can access it, optionally restricted by roles, policies or authentication schemes. `[AllowAnonymous]` opts out.**

```csharp
[Authorize]                                   // any authenticated user
public class OrdersController : ControllerBase
{
    [AllowAnonymous] [HttpGet("public")] public IActionResult Public() => Ok();

    [Authorize(Roles = "Admin,Manager")]      // either role
    [HttpDelete("{id}")] public IActionResult Delete(int id) => NoContent();

    [Authorize(Policy = "FinanceOnly")]       // claims-based policy
    [HttpGet("report")] public IActionResult Report() => Ok();
}

// Global: require auth everywhere
builder.Services.AddAuthorization(o =>
    o.FallbackPolicy = new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());

// Minimal API
app.MapGet("/admin", () => "hi").RequireAuthorization("AdminPolicy");
```

### Q78. How did you implement JWT token security ?

**Sample answer: "Users log in through `/api/auth/login`. We validate the credentials with ASP.NET Core Identity (hashed passwords), then issue a 15-minute JWT signed with a key from Azure Key Vault, containing user ID, roles and `jti`, plus a long-lived random refresh token stored hashed in the database. The API validates issuer, audience, lifetime and signing key with `AddJwtBearer`, enforces `[Authorize]` with roles and policies, and rotates refresh tokens on every use, with revocation on logout or password change."**

Checklist:
- HTTPS only. A strong key (at least 256-bit) kept in Key Vault, with key rotation. Prefer RS256 with JWKS when several services validate tokens.
- Validate **all** of issuer, audience, lifetime and signature. Keep `ClockSkew` small.
- Short-lived access tokens (5-15 minutes) and rotated refresh tokens.
- Minimal claims, nothing sensitive.
- Token storage on the client: HttpOnly Secure SameSite cookie (or the BFF pattern), not localStorage (see Q88).
- Revocation: refresh-token blacklist or rotation, `jti` deny-list or a security-stamp check for critical cases.
- Rate-limit the login and refresh endpoints. Log auth failures.

### Q79. How do we send tokens from Client Side ?

**In the HTTP `Authorization` header using the Bearer scheme: `Authorization: Bearer <access_token>`. Alternatively the browser can send it automatically in an HttpOnly cookie.**

```http
GET /api/orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

- Avoid the query string (`?access_token=`), because it leaks into logs, browser history and Referer headers. The only accepted exception is WebSockets/SignalR, which can't set headers.

### Q80. From Javascript, Jquery, Angular etc , How is token passed ?

**Each client attaches the `Authorization: Bearer` header: `fetch` or axios headers in plain JS, `beforeSend` / `headers` in jQuery AJAX, and an `HttpInterceptor` in Angular so every request gets it automatically.**

```js
// Fetch
fetch('/api/orders', { headers: { 'Authorization': `Bearer ${token}` } });

// jQuery
$.ajax({ url: '/api/orders', headers: { Authorization: 'Bearer ' + token } });

// Axios (global)
axios.defaults.headers.common['Authorization'] = `Bearer ${token}`;

// Cookie-based (HttpOnly cookie sent automatically)
fetch('/api/orders', { credentials: 'include' });
```

```ts
// Angular 17+ functional interceptor
export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = inject(AuthService).accessToken;
  return next(token ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } }) : req);
};
// app.config.ts: provideHttpClient(withInterceptors([authInterceptor]))
```

- The interceptor also catches a **401**, calls the refresh endpoint, and retries the original request.

### Q81. Increase UX experience in Mobile apps to avoid relogin ?

**Use refresh tokens. Issue a short-lived access token plus a long-lived refresh token stored in secure device storage (iOS Keychain or Android Keystore). When the access token expires, the app silently gets a new one, so the user stays logged in for weeks without re-entering credentials.**

- Silent refresh on a 401, or shortly before expiry.
- Sliding refresh-token expiry with rotation.
- Biometric unlock (Face ID or fingerprint) to release the stored refresh token.
- For OAuth/OIDC apps, use the Authorization Code + PKCE flow and request the `offline_access` scope.

### Q82. What are refresh tokens ?

**A refresh token is a long-lived credential (usually an opaque random string, not a JWT) that the client uses only at the token endpoint to get a new access token when the current one expires, without the user logging in again.**

- Stored on the server (hashed) with user ID, expiry and a revoked flag, so it **can be revoked**.
- Never sent to resource APIs, only to the auth server.

### Q83. How does Refresh token work ?

**When the API returns 401 because the access token expired, the client sends its refresh token to `/auth/refresh`. The server checks it against the database (exists, not expired, not revoked), issues a new access token and a new refresh token (rotation), invalidates the old refresh token, and the client retries the request.**

```csharp
public async Task<string> CreateRefreshTokenAsync(int userId)
{
    var token = Convert.ToBase64String(RandomNumberGenerator.GetBytes(64));
    _db.RefreshTokens.Add(new RefreshToken
    {
        UserId = userId, TokenHash = Hash(token),
        ExpiresAt = DateTime.UtcNow.AddDays(7), CreatedAt = DateTime.UtcNow
    });
    await _db.SaveChangesAsync();
    return token;
}

[AllowAnonymous]
[HttpPost("refresh")]
public async Task<IActionResult> Refresh(RefreshRequest req)
{
    var stored = await _db.RefreshTokens.Include(r => r.User)
                    .SingleOrDefaultAsync(r => r.TokenHash == Hash(req.RefreshToken));

    if (stored is null || stored.ExpiresAt < DateTime.UtcNow) return Unauthorized();
    if (stored.RevokedAt is not null)
    {
        await _tokens.RevokeAllForUserAsync(stored.UserId);   // reuse detected: likely theft
        return Unauthorized();
    }

    stored.RevokedAt = DateTime.UtcNow;                        // rotate
    var newRefresh = await _tokens.CreateRefreshTokenAsync(stored.UserId);
    var newAccess  = _tokens.CreateAccessToken(stored.User, stored.User.Roles);
    await _db.SaveChangesAsync();
    return Ok(new { accessToken = newAccess, refreshToken = newRefresh });
}
```

- **Rotation plus reuse detection**: if an already-used refresh token appears again, revoke the whole token family.

### Q84. Access tokens vs Refresh Tokens ?

**An access token is short-lived and sent to APIs on every request to access resources. A refresh token is long-lived, is sent only to the auth server, and is used to get new access tokens.**

| | Access Token | Refresh Token |
|---|---|---|
| Purpose | Access protected APIs | Get new access tokens |
| Sent to | Resource server (every call) | Auth/token endpoint only |
| Lifetime | Short (5-60 minutes) | Long (days to weeks) |
| Format | Usually JWT (self-contained) | Usually opaque random string |
| Validation | Stateless (signature check) | Stateful (database lookup) |
| Revocable | Hard (lives until expiry) | Easy (delete or flag in DB) |
| Exposure risk | High (sent often) | Lower (sent rarely) |

### Q85. Whose expiry time is more Access tokens or Refresh tokens?

**Refresh tokens have the longer expiry (days or weeks, for example 7-30 days). Access tokens are short-lived (minutes, for example 5-15) to limit the damage if one is stolen.**

### Q86. Explain revocation of Refresh token ?

**Revocation marks a refresh token as invalid on the server (sets a `RevokedAt` flag or deletes the row), so it can no longer be exchanged for new access tokens. It is done on logout, password change, suspected theft or admin action.**

```csharp
[Authorize]
[HttpPost("revoke")]
public async Task<IActionResult> Revoke(RevokeRequest req)
{
    var rt = await _db.RefreshTokens.SingleOrDefaultAsync(r => r.TokenHash == Hash(req.RefreshToken)
                                                            && r.UserId == User.GetUserId());
    if (rt is null) return NotFound();
    rt.RevokedAt = DateTime.UtcNow;
    await _db.SaveChangesAsync();
    return NoContent();
}
```

- "Logout everywhere" means revoking all refresh tokens for the user.
- Already-issued **access tokens stay valid until they expire**, which is another reason to keep them short. For immediate cut-off, use a `jti` deny-list in Redis or a security-stamp check.
- OAuth standard: RFC 7009 (`/revoke` endpoint).

### Q87. How to extract Principal from a Token ?

**Inside a request, the middleware has already done it, so use `HttpContext.User` (`User.FindFirst(...)`). Manually, call `JwtSecurityTokenHandler.ValidateToken(token, parameters, out _)` (or `JsonWebTokenHandler.ValidateTokenAsync`), which returns a `ClaimsPrincipal`.**

```csharp
// 1. In a controller
var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);   // or JwtRegisteredClaimNames.Sub
var isAdmin = User.IsInRole("Admin");

// 2. Manually (e.g. refresh flow reading an expired access token)
public ClaimsPrincipal GetPrincipalFromExpiredToken(string token)
{
    var parameters = new TokenValidationParameters
    {
        ValidateIssuer = true, ValidIssuer = _jwt.Issuer,
        ValidateAudience = true, ValidAudience = _jwt.Audience,
        ValidateIssuerSigningKey = true,
        IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_jwt.Key)),
        ValidateLifetime = false                      // allow expired, signature still checked
    };
    var principal = new JwtSecurityTokenHandler().ValidateToken(token, parameters, out var secToken);
    if (secToken is not JwtSecurityToken jwt ||
        !jwt.Header.Alg.Equals(SecurityAlgorithms.HmacSha256, StringComparison.OrdinalIgnoreCase))
        throw new SecurityTokenException("Invalid token");
    return principal;
}

// 3. Read only (NO validation; never trust for auth)
var jwtRead = new JwtSecurityTokenHandler().ReadJwtToken(token);
```

- Note: inbound claim mapping can rename `sub` to `ClaimTypes.NameIdentifier`. Set `MapInboundClaims = false` on `AddJwtBearer` to keep the raw names.

### Q88. What is the best practice to store tokens at client side?

**For browser apps, the best practice is to keep tokens out of JavaScript's reach. Store them in `HttpOnly`, `Secure`, `SameSite` cookies, or better, use the BFF (Backend-for-Frontend) pattern so tokens never reach the browser. If a SPA must hold the token, keep the access token in memory only and the refresh token in an HttpOnly cookie. Avoid localStorage and sessionStorage.**

| Storage | XSS risk | CSRF risk | Verdict |
|---|---|---|---|
| `localStorage` | **High**: any injected script can read it | None | Avoid |
| `sessionStorage` | High (per tab) | None | Avoid |
| In-memory JS variable | Medium (lost on refresh) | None | OK for access token, plus silent refresh |
| **HttpOnly + Secure + SameSite cookie** | Low (JS can't read it) | Possible, mitigated by SameSite and anti-forgery | **Recommended** |
| BFF (server session, cookie only) | Lowest | Mitigated | **Best for SPAs** (current OAuth guidance for browser apps) |
| Mobile: Keychain / Keystore | — | — | Recommended for native apps |

### Q89. If we store JWT in cookie how to save from XX attacks?

**"XX attacks" here means XSS and CSRF (often written "XSS/XSRF"). For XSS, set `HttpOnly` so scripts can't read the token, and add output encoding plus a Content Security Policy. For CSRF, set `SameSite=Strict` or `Lax` and use anti-forgery tokens, because the browser sends cookies automatically.**

| Threat | What it is | Mitigation with cookie-stored JWT |
|---|---|---|
| **XSS** (Cross-Site Scripting) | Attacker's script runs in your page and steals or uses tokens | `HttpOnly` cookie (no `document.cookie` access), Razor auto-encoding, avoid `Html.Raw`, sanitize input, **Content-Security-Policy** header, keep dependencies updated |
| **CSRF / XSRF** (Cross-Site Request Forgery) | Another site makes the browser send a request with your cookie | `SameSite=Strict`/`Lax`, **anti-forgery token** (`[ValidateAntiForgeryToken]`, Angular `X-XSRF-TOKEN` header), check `Origin`/`Referer`, never change state with GET, strict CORS |
| Interception / MITM | Token sniffed in transit | `Secure` flag, HTTPS, HSTS |

```csharp
// Issue the JWT as a hardened cookie
Response.Cookies.Append("access_token", jwt, new CookieOptions
{
    HttpOnly = true,                 // blocks XSS token theft
    Secure   = true,                 // HTTPS only
    SameSite = SameSiteMode.Strict,  // blocks cross-site sending (CSRF)
    Expires  = DateTimeOffset.UtcNow.AddMinutes(15),
    Path     = "/"
});

// Read the JWT from the cookie in the bearer handler
.AddJwtBearer(o => o.Events = new JwtBearerEvents
{
    OnMessageReceived = ctx => { ctx.Token = ctx.Request.Cookies["access_token"]; return Task.CompletedTask; }
});

// Anti-forgery for SPAs
builder.Services.AddAntiforgery(o => o.HeaderName = "X-XSRF-TOKEN");
```

- HttpOnly stops token **theft** but not an XSS script **making requests** from the page, so XSS prevention (encoding, CSP) is still essential.
- Use the `__Host-` cookie name prefix to lock the cookie to the host with `Secure` and `Path=/`.

### Q90. What OAUTH and OpenID ?

**OAuth 2.0 is an authorization framework. It lets an app get limited, delegated access (an access token with scopes) to a user's resources without receiving the password. OpenID Connect (OIDC) is an identity layer on top of OAuth 2.0 that adds authentication: it returns an ID token (a JWT) that says who the user is.**

| | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Purpose | **Authorization** (delegated access) | **Authentication** (identity) plus OAuth |
| Answers | What can this app access? | Who is the user? |
| Token | Access token (and refresh token) | **ID token** (JWT) + access token |
| Scopes | API scopes (`orders.read`) | `openid` (required), `profile`, `email`, `offline_access` |
| Extras | — | `/userinfo` endpoint, discovery (`/.well-known/openid-configuration`), standard claims |
| Example | App posts to your calendar | "Sign in with Google/Microsoft" |

- **OAuth roles**: Resource Owner (user), Client (app), Authorization Server (IdP), Resource Server (API).
- **Flows (grants)**: Authorization Code + **PKCE** (web, SPA, mobile: recommended), Client Credentials (machine-to-machine), Device Code (TVs/CLI), Refresh Token. **Implicit and Password grants are deprecated** (OAuth 2.1).

```csharp
// ASP.NET Core MVC app signing users in with OIDC
builder.Services.AddAuthentication(o =>
{
    o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(o =>
{
    o.Authority = "https://login.example.com";
    o.ClientId = "mvc-app";
    o.ClientSecret = cfg["Oidc:Secret"];
    o.ResponseType = "code";               // Authorization Code (+ PKCE by default)
    o.Scope.Add("openid"); o.Scope.Add("profile"); o.Scope.Add("orders.read");
    o.SaveTokens = true;
});
```

### Q91. When should we use what?

**Use OpenID Connect when you need to log users in (know who they are, SSO, "Sign in with..."). Use OAuth 2.0 alone when an app or service needs delegated or machine access to an API without caring about user identity. Most real apps use both together: OIDC for login and OAuth access tokens for the APIs.**

| Scenario | Use |
|---|---|
| User login / SSO across apps | **OIDC** (Authorization Code + PKCE) |
| SPA/mobile calling your API on behalf of a user | **OIDC + OAuth** access token with scopes |
| Third-party app accessing a user's data (Google Drive, GitHub) | **OAuth 2.0** |
| Service-to-service / daemon / background job | **OAuth Client Credentials** |
| Simple single app with its own user table | Local JWT or cookie auth (ASP.NET Core Identity) may be enough |

### Q92. What is Identity Server?

**IdentityServer (now Duende IdentityServer) is an OpenID Connect and OAuth 2.0 framework for ASP.NET Core. It lets you build your own central authorization server / identity provider that issues ID, access and refresh tokens to all your apps and APIs.**

- Features: SSO, token issuance, standard flows, external logins (Google, Entra ID), API scopes and resources, consent, federation, logout. Integrates with ASP.NET Core Identity for the user store.
- **Licensing**: IdentityServer4 is open source and **end-of-life (2022)**. Duende IdentityServer is commercial (free Community edition for small companies).
- Alternatives: Microsoft Entra ID / Entra External ID (formerly Azure AD B2C), Auth0, Okta, AWS Cognito, Keycloak, OpenIddict (open source).

### Q93. How to achieve single sign on ?

**Centralize authentication in one Identity Provider (IdentityServer, Entra ID, Okta, Keycloak) using OpenID Connect (or SAML for older enterprise apps). Every application redirects to the IdP for login. The IdP keeps its own session cookie, so after the first login other apps get tokens silently without asking for credentials again.**

1. The user opens App A, which is not logged in, so it redirects to the IdP `/authorize`.
2. The user logs in at the IdP. The IdP sets **its own session cookie** and redirects back with a code. App A exchanges the code for tokens and creates a local cookie session.
3. The user opens App B, which redirects to the IdP. The IdP sees its session cookie and **issues tokens immediately, without a login prompt**.
4. **Single sign-out**: the IdP's end-session endpoint plus front-channel or back-channel logout notifies all apps.

- In ASP.NET Core each app uses `AddOpenIdConnect` pointing to the same `Authority`.
- Same-domain-only alternative: share the auth cookie across apps (shared Data Protection key ring and the same cookie name/domain). This is limited and not true cross-domain SSO.

### Q94. What are scopes in Identity Server ?

**Scopes are named permissions a client requests and the user or IdP grants. They define what the issued token allows. Identity scopes (`openid`, `profile`, `email`) control which user claims appear in the ID token. API scopes (`orders.read`, `orders.write`) control what the access token can do on an API.**

```csharp
// Duende IdentityServer configuration
public static IEnumerable<IdentityResource> IdentityResources =>
[
    new IdentityResources.OpenId(),
    new IdentityResources.Profile(),
    new IdentityResources.Email()
];

public static IEnumerable<ApiScope> ApiScopes =>
[
    new ApiScope("orders.read",  "Read orders"),
    new ApiScope("orders.write", "Create/modify orders")
];

public static IEnumerable<Client> Clients =>
[
    new Client
    {
        ClientId = "spa", AllowedGrantTypes = GrantTypes.Code, RequirePkce = true,
        RequireClientSecret = false,
        RedirectUris = { "https://app.example.com/callback" },
        AllowedScopes = { "openid", "profile", "orders.read" },
        AllowOfflineAccess = true                            // enables refresh tokens
    }
];
```

```csharp
// API enforcing a scope
builder.Services.AddAuthorization(o =>
    o.AddPolicy("OrdersRead", p => p.RequireClaim("scope", "orders.read")));

[Authorize(Policy = "OrdersRead")]
[HttpGet] public IActionResult GetOrders() => Ok();
```

- Scopes follow **least privilege**: a client gets only the scopes it is allowed (`AllowedScopes`), and the user may have to consent.
- `offline_access` is the special scope that requests a refresh token.
- Scopes say what the **client app** may do. Roles and claims say what the **user** may do. Real authorization often checks both.

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
