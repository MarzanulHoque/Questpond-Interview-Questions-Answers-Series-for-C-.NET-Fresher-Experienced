# Part 4: TempData

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q43. Explain tempdata ?

**TempData is a dictionary that keeps data from one request until it is read in a later request, usually across a redirect. That makes it ideal for one-time messages in the Post-Redirect-Get pattern.**

```csharp
[HttpPost]
public IActionResult Save(ProductVm vm)
{
    _svc.Save(vm);
    TempData["Success"] = "Product saved!";
    return RedirectToAction(nameof(Index));      // PRG pattern
}

public IActionResult Index() => View();         // view reads TempData["Success"]
```

- Default provider in Core: **cookie-based** (`CookieTempDataProvider`, encrypted with Data Protection). It can be switched to session with `AddSessionStateTempDataProvider()`.
- Values must be serializable: primitives and strings. Serialize complex objects to JSON.

### Q44. Can tempdata persist across action redirects ?

**Yes. That is its main purpose. TempData set before `RedirectToAction` is available in the next request (the redirected action or its view), and it is cleared once read.**

### Q45. How is tempdata different from viewdata ?

**ViewData lives only for the current request. TempData survives into the next request (across redirects) until it is read.**

| | ViewData | TempData |
|---|---|---|
| Lifetime | Current request | Until read (typically the next request) |
| Survives redirect | No | Yes |
| Storage | In memory | Cookie (default) or Session |
| Typical use | Controller → view | Flash messages after PRG |
| `Keep` / `Peek` | N/A | Yes |

### Q46. If tempdata is read is it available for next request ?

**No. Reading a TempData value with the indexer (`TempData["key"]`) marks it for deletion, and it is removed at the end of that request. Use `Peek` or `Keep` to keep it.**

| Action in request | Available in next request? |
|---|---|
| Set, not read | Yes |
| Read normally | No |
| Read with `Peek` | Yes |
| Read, then `Keep()` / `Keep("key")` | Yes |
| `RedirectToAction` after set | Yes (the redirect itself doesn't read) |

### Q47. How to persist tempdata ?

**Use `TempData.Keep()` (keep all values) or `TempData.Keep("key")` after reading, or read with `TempData.Peek("key")`, which reads without marking for deletion.** For truly long-lived data, use Session or a database instead.

```csharp
var msg = TempData["Msg"];   // marked for deletion
TempData.Keep("Msg");        // un-marked: survives one more request

var msg2 = TempData.Peek("Msg");  // read without marking
```

### Q48. What does Keep do in tempdata ?

**`Keep()` cancels the deletion mark on TempData values that were read in this request, so they survive into the next request. `Keep("key")` does this for a single key.**

```csharp
public IActionResult Step2()
{
    var orderId = TempData["OrderId"];   // read → marked
    TempData.Keep("OrderId");            // keep for Step3
    return View();
}
```

- Can be called in the controller or in the view (`@{ TempData.Keep(); }`).

### Q49. Explain Peek in tempdata ?

**`TempData.Peek("key")` returns the value without marking it for deletion, so it stays available for the next request. It is "read plus Keep" in one call.**

```csharp
var cartId = TempData.Peek("CartId");   // still present next request
```

| | `TempData["k"]` | `Peek("k")` | `["k"]` then `Keep("k")` |
|---|---|---|---|
| Returns value | Yes | Yes | Yes |
| Survives to next request | No | Yes | Yes |

### Q50. How is tempdata different from session variables ?

**TempData is short-lived: it lasts until it is read, for one-time messages. Session lasts for the user's whole session (until idle timeout) no matter how many times it is read.**

| | TempData | Session |
|---|---|---|
| Lifetime | Until read (plus Keep/Peek) | Until idle timeout or abandon |
| Removed after read | Yes | No |
| Default storage (Core) | Encrypted cookie | Server-side distributed cache plus ID cookie |
| Setup needed | Enabled with MVC | Must `AddSession` and `UseSession` |
| Size | Small (cookie limit about 4 KB) | Larger |
| Use | Flash messages, PRG | Cart, user preferences, wizard state |

### Q51. If i restart the server does tempdata,session stay ?

**It depends on the storage.**

| Storage | After restart |
|---|---|
| Session with in-memory cache (`AddDistributedMemoryCache`) | **Lost** |
| Session with Redis or SQL Server | **Survives** |
| TempData, cookie provider (default) | **Survives**, because the data lives in the browser cookie, **if** the Data Protection keys survive (persist them to a file share, Redis or Blob storage). Otherwise the cookie can't be decrypted and is ignored |
| TempData, session provider | Same as the session store above |

- ViewData and ViewBag never survive anything beyond the request.

### Q52. Is tempdata private to a user ?

**Yes. TempData is per user. It is stored either in that user's own encrypted cookie or in that user's session, so one user cannot see another user's TempData.**

### Q53. ViewData vs ViewBag vs Tempdata vs Session variables?

**ViewData and ViewBag move data from controller to view in the current request. TempData moves data to the next request (across redirects) until it is read. Session keeps per-user data across many requests until timeout.**

| | ViewData | ViewBag | TempData | Session |
|---|---|---|---|---|
| Type | Dictionary | Dynamic | Dictionary | `ISession` (byte[] / string) |
| Lifetime | Current request | Current request | Until read (next request) | Until idle timeout |
| Survives redirect | No | No | Yes | Yes |
| Storage | Memory | Memory (wraps ViewData) | Cookie / session | Server cache plus cookie ID |
| Needs casting | Yes | No | Yes | Serialize/deserialize |
| Setup | None | None | None | `AddSession` + `UseSession` |
| Typical use | Title, small data | Same | Flash messages | Cart, login state |

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
