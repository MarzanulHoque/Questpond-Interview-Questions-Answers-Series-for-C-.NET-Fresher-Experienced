# Part 8: Validations and Forms (Q60-Q72)

[<- Module 3 - Angular](README.md)

### Q60. What are two ways of doing validation in Angular?

**Answer:** Through **Template-driven forms** (validation via HTML attributes and `ngModel` in the template, `FormsModule`) and **Reactive forms** (validation defined in the component class with `FormControl`/`FormGroup`/`Validators`, `ReactiveFormsModule`).

---

### Q61. Template driven forms VS Reactive Forms?

**Answer:** Template-driven forms put the form logic and validation in the HTML using `ngModel`, while Reactive forms define the form model and validators explicitly in TypeScript, giving more control, testability and dynamic behaviour.

| | Template-driven | Reactive |
|---|---|---|
| Module | `FormsModule` | `ReactiveFormsModule` |
| Form model defined in | Template (implicit) | Component class (explicit) |
| Key directives | `ngModel`, `ngForm` | `[formGroup]`, `formControlName`, `FormBuilder` |
| Validation | HTML attributes (`required`, `minlength`) / directives | `Validators` functions in code |
| Data flow | Two-way binding, asynchronous | Synchronous, immutable-style, observable `valueChanges` |
| Dynamic fields/validators | Hard | Easy (`FormArray`, `setValidators`) |
| Unit testing | Harder (needs DOM) | Easy (test the class) |
| Typing | Loose | Strongly typed (Angular 14+) |
| Best for | Simple forms | Complex, dynamic, large forms |

---

### Q62. In what situations will you use what?

**Answer:** Use template-driven forms for small, simple, static forms (login, contact, search); use Reactive forms for complex, dynamic or heavily validated forms, cross-field rules, and anything that needs unit testing or reacting to value changes.

- **Template-driven**: few fields, basic validators, quick prototypes, team comfortable with AngularJS-style binding.
- **Reactive**: dynamic fields (`FormArray`), conditional validation, cross-field validators, async validators (e.g. "username exists" check against an API), large enterprise forms, wizard flows, typed models.

---

### Q63. Explain template reference variables?

**Answer:** A template reference variable (`#name`) is a named reference to a DOM element, component or directive in the template. In forms, assigning it to a directive (`#f="ngForm"`, `#email="ngModel"`) exposes the form/control state so you can show validation messages.

```html
<form #f="ngForm" (ngSubmit)="save(f)">
  <input name="email" ngModel required email #email="ngModel">
  @if (email.invalid && email.touched) {
    @if (email.errors?.['required']) { <small>Email is required</small> }
    @if (email.errors?.['email']) { <small>Invalid email</small> }
  }
  <button [disabled]="f.invalid">Save</button>
</form>
```

- `#email` alone -> the `HTMLInputElement`.
- `#email="ngModel"` -> the `NgModel` directive (with `valid`, `errors`, `touched`, `dirty`).

---

### Q64. How do we implement Template driven forms?

**Answer:** Import `FormsModule`, add `ngModel` with a `name` to each input, add HTML validation attributes, use `#f="ngForm"` to access the form state, and handle `(ngSubmit)`.

```typescript
@Component({
  selector: 'app-customer-form',
  standalone: true,
  imports: [FormsModule],          // classic: FormsModule in NgModule imports
  templateUrl: './customer-form.component.html'
})
export class CustomerFormComponent {
  customer = { name: '', email: '', age: null as number | null };
  save(f: NgForm) { if (f.valid) console.log(this.customer); }
}
```
```html
<form #f="ngForm" (ngSubmit)="save(f)">
  <input name="name" [(ngModel)]="customer.name" required minlength="3" #name="ngModel">
  @if (name.touched && name.errors?.['minlength']) { <small>Min 3 characters</small> }

  <input name="email" [(ngModel)]="customer.email" required email>
  <input name="age" type="number" [(ngModel)]="customer.age" min="18">

  <button type="submit" [disabled]="f.invalid">Save</button>
</form>
```

Angular adds CSS classes automatically (`ng-valid`/`ng-invalid`, `ng-touched`/`ng-untouched`, `ng-dirty`/`ng-pristine`) for styling.

---

### Q65. How do we implement Reactive forms?

**Answer:** Import `ReactiveFormsModule`, build a `FormGroup` of `FormControl`s with validators in the component (directly or via `FormBuilder`), bind it with `[formGroup]` and `formControlName`, and read `form.value` on submit.

```typescript
@Component({
  selector: 'app-customer-form',
  standalone: true,
  imports: [ReactiveFormsModule],
  templateUrl: './customer-form.component.html'
})
export class CustomerFormComponent {
  private fb = inject(FormBuilder);

  form = this.fb.group({
    name: ['', [Validators.required, Validators.minLength(3)]],
    email: ['', [Validators.required, Validators.email]],
    address: this.fb.group({ city: [''], zip: ['', Validators.pattern(/^\d{5}$/)] }),
    phones: this.fb.array([this.fb.control('')])
  });

  get phones() { return this.form.controls.phones; }
  addPhone() { this.phones.push(this.fb.control('')); }
  save() { if (this.form.valid) console.log(this.form.getRawValue()); }
}
```
```html
<form [formGroup]="form" (ngSubmit)="save()">
  <input formControlName="name">
  @if (form.controls.name.hasError('required') && form.controls.name.touched) { <small>Name is required</small> }

  <input formControlName="email">

  <div formGroupName="address">
    <input formControlName="city">
    <input formControlName="zip">
  </div>

  <div formArrayName="phones">
    @for (p of phones.controls; track $index) { <input [formControlName]="$index"> }
  </div>
  <button type="button" (click)="addPhone()">Add phone</button>
  <button type="submit" [disabled]="form.invalid">Save</button>
</form>
```

---

### Q66. How can we implement composite validations?

**Answer:** Composite validation means applying multiple validators to one control (pass an array: `Validators.compose` style) and/or validating several controls together with a cross-field validator attached at the `FormGroup` level.

Multiple validators on one control:
```typescript
password: ['', [Validators.required, Validators.minLength(8),
                Validators.pattern(/^(?=.*[A-Z])(?=.*\d).+$/)]]
// equivalent: Validators.compose([Validators.required, Validators.minLength(8)])
```

Cross-field (group-level) validator:
```typescript
export const passwordMatch: ValidatorFn = (group: AbstractControl): ValidationErrors | null => {
  const pass = group.get('password')?.value;
  const confirm = group.get('confirmPassword')?.value;
  return pass === confirm ? null : { passwordMismatch: true };
};

form = this.fb.group({
  password: ['', Validators.required],
  confirmPassword: ['', Validators.required]
}, { validators: passwordMatch });
```
```html
@if (form.hasError('passwordMismatch')) { <small>Passwords do not match</small> }
```

---

### Q67. How to create dynamic validation?

**Answer:** Add or remove validators at runtime with `setValidators()` / `addValidators()` / `removeValidators()` / `clearValidators()`, then call `updateValueAndValidity()` - typically reacting to another control's `valueChanges`.

```typescript
ngOnInit() {
  this.form.controls.contactBy.valueChanges
    .pipe(takeUntilDestroyed(this.destroyRef))
    .subscribe(mode => {
      const phone = this.form.controls.phone;
      if (mode === 'phone') phone.setValidators([Validators.required, Validators.pattern(/^\d{10}$/)]);
      else phone.clearValidators();
      phone.updateValueAndValidity();   // re-run validation
    });
}
```

Other dynamic techniques:
- `control.disable()` / `enable()` (disabled controls are excluded from validation and `value`).
- Add/remove controls at runtime: `form.addControl()`, `removeControl()`, `FormArray.push()`.
- Build forms from metadata/JSON received from an API.

---

### Q68. How to check if overall validation and specific validations are good?

**Answer:** Check the form's `valid`/`invalid` for overall status, the control's `valid`/`errors` for a specific field, and `hasError('validatorName')` for a specific rule - combined with `touched`/`dirty` to decide when to show messages.

```typescript
this.form.valid;                                   // overall form
this.form.controls.email.valid;                    // specific control
this.form.controls.email.errors;                   // { required: true } or null
this.form.controls.email.hasError('email');        // specific validator
this.form.hasError('passwordMismatch');            // group-level validator
this.form.get('address.zip')?.invalid;             // nested control
this.form.markAllAsTouched();                      // show all errors on submit
```
```html
<!-- Template-driven -->
<button [disabled]="f.invalid">Save</button>
@if (email.errors?.['required'] && email.touched) { <small>Required</small> }
```

Status properties: `valid`, `invalid`, `pending` (async validator running), `disabled`, `touched`/`untouched`, `dirty`/`pristine`, `status` (`'VALID' | 'INVALID' | 'PENDING' | 'DISABLED'`), `statusChanges` Observable.

---

### Q69. Can you talk about some inbuilt validators?

**Answer:** The `Validators` class provides `required`, `requiredTrue`, `minLength`, `maxLength`, `min`, `max`, `email`, `pattern`, `nullValidator`, plus `compose`/`composeAsync`. Template equivalents are HTML attributes.

| Validator (Reactive) | Template attribute | Error key |
|---|---|---|
| `Validators.required` | `required` | `required` |
| `Validators.requiredTrue` | `required` on checkbox | `required` |
| `Validators.minLength(3)` | `minlength="3"` | `minlength` |
| `Validators.maxLength(50)` | `maxlength="50"` | `maxlength` |
| `Validators.min(18)` | `min="18"` | `min` |
| `Validators.max(60)` | `max="60"` | `max` |
| `Validators.email` | `email` | `email` |
| `Validators.pattern(regex)` | `pattern="..."` | `pattern` |

---

### Q70. How can you create your own custom validator?

**Answer:** Write a function of type `ValidatorFn` that receives an `AbstractControl` and returns `null` when valid or an error object (e.g. `{ forbiddenName: true }`) when invalid. For template-driven forms wrap it in a directive registered with `NG_VALIDATORS`; for server checks write an `AsyncValidatorFn`.

```typescript
// Sync validator factory
export function forbiddenName(name: string): ValidatorFn {
  return (control: AbstractControl): ValidationErrors | null =>
    control.value?.toLowerCase() === name ? { forbiddenName: { value: control.value } } : null;
}

// usage
userName: ['', [Validators.required, forbiddenName('admin')]]
```

Async validator (e.g. check username against a .NET API):
```typescript
export function uniqueUser(svc: UserService): AsyncValidatorFn {
  return control => timer(400).pipe(
    switchMap(() => svc.exists(control.value)),
    map(exists => (exists ? { userExists: true } : null)),
    catchError(() => of(null))
  );
}
// userName: ['', { validators: [Validators.required], asyncValidators: [uniqueUser(this.userSvc)], updateOn: 'blur' }]
```

Template-driven directive:
```typescript
@Directive({
  selector: '[forbiddenName]',
  standalone: true,
  providers: [{ provide: NG_VALIDATORS, useExisting: ForbiddenNameDirective, multi: true }]
})
export class ForbiddenNameDirective implements Validator {
  @Input('forbiddenName') name = '';
  validate(c: AbstractControl) { return forbiddenName(this.name)(c); }
}
```
```html
<input name="user" ngModel forbiddenName="admin">
```

---

### Q71. Can we implement Angular validators without the FORM tag?

**Answer:** Yes. A standalone `FormControl` bound with `[formControl]` works without any `<form>` tag, and in template-driven style `ngModel` validates on its own outside a form (or with `[ngModelOptions]="{standalone: true}"` inside one). A `FormGroup` can also be bound to any element like a `<div [formGroup]>`.

```typescript
search = new FormControl('', [Validators.required, Validators.minLength(3)]);
```
```html
<input [formControl]="search">
@if (search.invalid && search.dirty) { <small>Enter at least 3 characters</small> }

<!-- template-driven, no form tag -->
<input [(ngModel)]="city" required #c="ngModel">
@if (c.invalid) { <small>City required</small> }

<!-- a group on a div -->
<div [formGroup]="addressForm"><input formControlName="city"></div>
```

---

### Q72. What is [ngModelOptions]="{standalone: true}"?

**Answer:** It tells an `ngModel` placed inside a `<form>` **not** to register itself with the parent `NgForm`. The control still binds and validates on its own, but it is excluded from the form's value and overall validity, and it doesn't need a `name` attribute.

```html
<form #f="ngForm">
  <input name="email" [(ngModel)]="email" required>             <!-- part of f.value / f.valid -->

  <input [(ngModel)]="rememberMe" type="checkbox"
         [ngModelOptions]="{ standalone: true }">                <!-- not part of the form -->
</form>
<!-- f.value => { email: '...' } -->
```

Use cases: UI-only fields inside a form (filters, toggles, "show password", search box) that should not affect form validity or submitted data. Other `ngModelOptions`: `{ updateOn: 'blur' | 'submit' | 'change' }` and `{ name: '...' }`.

---

[<- Back to Module 3 - Angular](README.md)
