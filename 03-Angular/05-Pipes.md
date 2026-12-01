# Part 5: Pipes (Q42-Q44)

[<- Module 3 - Angular](README.md)

### Q42. What is the need of Angular Pipes?

**Answer:** Pipes transform data for display in the template without changing the underlying value - e.g. formatting dates, currency or case - using the `|` syntax. They keep formatting logic out of components and are reusable.

```html
{{ order.date | date:'dd-MMM-yyyy' }}
{{ order.amount | currency:'USD':'symbol':'1.2-2' }}
{{ name | uppercase | slice:0:10 }}       <!-- chaining -->
```

- **Pure pipes** (default): run only when the input value/reference changes - fast.
- **Impure pipes** (`pure: false`): run on every change detection - use sparingly.

---

### Q43. Can you name some built-in Angular pipes?

**Answer:** `date`, `uppercase`, `lowercase`, `titlecase`, `currency`, `number` (DecimalPipe), `percent`, `json`, `slice`, `async`, `keyvalue`, `i18nPlural` and `i18nSelect`.

| Pipe | Example | Output |
|---|---|---|
| `date` | `{{ d \| date:'shortDate' }}` | 12/1/26 |
| `uppercase` / `lowercase` / `titlecase` | `{{ 'shiv' \| titlecase }}` | Shiv |
| `currency` | `{{ 99.5 \| currency:'USD' }}` | $99.50 |
| `number` | `{{ 3.14159 \| number:'1.2-2' }}` | 3.14 |
| `percent` | `{{ 0.25 \| percent }}` | 25% |
| `json` | `{{ obj \| json }}` | JSON string (debugging) |
| `slice` | `{{ arr \| slice:0:3 }}` | First 3 items |
| `async` | `{{ data$ \| async }}` | Subscribes/unsubscribes automatically |
| `keyvalue` | `@for (kv of obj \| keyvalue; track kv.key)` | Iterate object entries |

---

### Q44. How to create Custom pipes in Angular?

**Answer:** Create a class decorated with `@Pipe` that implements `PipeTransform` and its `transform()` method, then import it (standalone) or declare it in a module and use it in templates.

```bash
ng generate pipe truncate
```
```typescript
@Pipe({ name: 'truncate', standalone: true })   // pure by default
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit = 20, trail = '...'): string {
    if (!value) return '';
    return value.length > limit ? value.substring(0, limit) + trail : value;
  }
}
```
```typescript
@Component({ standalone: true, imports: [TruncatePipe], template: `{{ description | truncate:30 }}` })
// Classic: declarations: [TruncatePipe] in an NgModule
```

---

[<- Back to Module 3 - Angular](README.md)
