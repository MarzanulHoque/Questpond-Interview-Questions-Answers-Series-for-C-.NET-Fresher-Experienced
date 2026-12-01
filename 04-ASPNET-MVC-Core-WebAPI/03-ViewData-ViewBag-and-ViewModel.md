# Part 3: ViewData, ViewBag and ViewModel

[<- Module 4 - ASP.NET MVC Core & Web API](README.md)

### Q36. When should we use viewdata ?

**Use `ViewData` for small, incidental bits of data passed from controller to view (or to a layout) during the same request, such as a page title or a message. It is not for the main model.**

```csharp
ViewData["Title"] = "Products";
```
```cshtml
<title>@ViewData["Title"]</title>
```

- It is a `ViewDataDictionary` (string key to object). You must cast and null-check on read.
- Lives only for the **current request**.

### Q37. How to pass data from controller to view ?

**Four ways: (1) a strongly typed model or ViewModel through `View(model)` (best), (2) `ViewData["key"]`, (3) `ViewBag.Prop`, (4) `TempData` (survives a redirect).**

```csharp
public IActionResult Index()
{
    ViewData["Message"] = "Hello";
    ViewBag.Count = 5;
    TempData["Info"] = "Saved!";
    return View(new HomeViewModel { Items = _svc.GetItems() });
}
```

Other options: `[ViewData]` attribute on controller properties, View Components, and `@inject` services into the view.

### Q38. In same request can viewdata persist across actions ?

**ViewData lives only for the current request and is tied to the controller instance. Calling another action through a *redirect* starts a new request, so the ViewData is lost. Use TempData for that.**

- `return RedirectToAction("B")` sends a 302 → new request → ViewData is empty.
- `return View("B")` renders another view in the *same* request, so ViewData is still available.
- Data also flows from the controller into layouts and partial views in the same request.

### Q39. ViewData vs ViewBag

**Both carry data from controller to view for the current request, and they share the same storage. ViewData is a string-keyed dictionary that needs casting. ViewBag is a `dynamic` wrapper over it with property syntax.**

| | ViewData | ViewBag |
|---|---|---|
| Type | `ViewDataDictionary` | `dynamic` |
| Syntax | `ViewData["Name"]` | `ViewBag.Name` |
| Casting | Needed for complex types | Not needed (dynamic) |
| Errors | Typos in keys are found at runtime | Typos also found at runtime, no IntelliSense |
| Keys with spaces | Allowed | Not allowed |
| Underlying storage | Itself | Wraps ViewData |
| Lifetime | Current request | Current request |

```csharp
ViewData["Msg"] = "Hi";
// ViewBag.Msg == "Hi" (same storage)
```

### Q40. How does ViewBag work internally?

**ViewBag is a `DynamicViewData` object, which is a `DynamicObject` wrapper around the controller's `ViewDataDictionary`. Property get and set calls are intercepted through `TryGetMember` / `TrySetMember` and turned into dictionary lookups by key.**

- `ViewBag.Title = "X"` is really `ViewData["Title"] = "X"`.
- Member resolution happens at runtime through the DLR, so there are no compile-time checks and there is a small performance cost.
- A missing key returns `null` and does not throw.

### Q41. Explain ViewModel?

**A ViewModel is a purpose-built class that holds exactly what one view needs, combining data from several models plus UI-specific properties. It is passed as the strongly typed `@model`.** (See Q19.)

```csharp
public class DashboardViewModel
{
    public UserDto User { get; set; } = default!;
    public List<OrderDto> RecentOrders { get; set; } = [];
    public int UnreadMessages { get; set; }
}
```

### Q42. ViewBag vs ViewModel whats the best practice?

**The best practice is a strongly typed ViewModel for all main view data. Keep ViewBag/ViewData for small incidental things such as a page title or a dropdown list for a layout.**

| | ViewBag | ViewModel |
|---|---|---|
| Type safety | None (dynamic) | Compile-time checked |
| IntelliSense | No | Yes |
| Refactoring | Breaks silently | Rename-safe |
| Testability | Harder | Easy to assert on the model |
| Validation | No | Data annotations |
| Use | Titles, small flags | Main view data and forms |

---

[<- Back to Module 4 - ASP.NET MVC Core & Web API](README.md)
