# Part 1: Angular Basic Concepts (Q1-Q25)

[<- Module 3 - Angular](README.md)

### Q1. What's the use of Angular?

**In simple words:** Angular is a **framework** (a ready-made set of tools and rules) from Google for building web apps. You write it in **TypeScript**. It is mainly used to build **Single Page Applications (SPAs)** - apps that load one page and then update parts of the screen without a full reload.

**Real-life example:** Think of Angular as a fully equipped kitchen. You do not buy the stove, fridge and knives one by one. Everything is already there, and it is arranged in a standard way, so any cook can walk in and start working.

**How it works / key points:**
- **Binds UI and model:** **data binding** keeps the screen (UI) and the data in your component class in sync. Change one, the other updates.
- **Batteries included:** routing, forms, HttpClient (for API calls), **DI** (dependency injection), testing, i18n (multi-language), animations and a **CLI** (command-line tool) all come out of the box.
- **Component architecture:** the UI is split into small, reusable, testable pieces called **components**.
- **Enterprise friendly:** strong typing, a consistent project structure and long-term support releases.
- **Performance:** **AOT** compilation (templates compiled at build time), **tree shaking** (unused code removed), lazy loading, deferrable views (`@defer`), signals-based change detection, and **SSR/hydration** (server-side rendering).

**Say this in the interview:**
> "Angular is a TypeScript-based, component-driven framework from Google for building Single Page Applications. It binds the UI to the model through data binding, and it gives a complete toolkit - routing, forms, HttpClient, DI, testing and the CLI - so I don't have to assemble one myself. It also has strong performance features like AOT, lazy loading, `@defer` and signals."

**Tip:** Mention that Angular is "opinionated" - it tells you *how* to structure the app. Interviewers like hearing that this helps big teams stay consistent.

---

### Q2. What are directives in Angular?

**In simple words:** A **directive** is a class that adds extra behaviour to an HTML element. It lets you create your own custom HTML attributes or elements. It can change how an element looks, how it behaves, or even add/remove elements from the page.

**Real-life example:** A directive is like a sticker you put on a normal water bottle. The bottle is still a bottle, but the sticker ("glow in the dark") gives it a new power.

**How it works / key points:**
- You create a directive with the `@Directive` **decorator** (a special `@` tag that gives Angular information about the class).
- The `selector` tells Angular which elements it should attach to. `[appHighlight]` means "any element that has the `appHighlight` attribute".
- `@HostListener` listens to events on the element the directive sits on (the **host** element).
- `ElementRef` gives you access to the real DOM element.

**Code example:**
```typescript
@Directive({ selector: '[appHighlight]', standalone: true }) // attach to any element with appHighlight attribute
export class HighlightDirective {
  @Input() appHighlight = 'yellow';                          // colour passed in from HTML; default yellow
  @HostListener('mouseenter') onEnter() {                    // runs when the mouse enters the element
    this.el.nativeElement.style.background = this.appHighlight;
  }
  @HostListener('mouseleave') onLeave() {                    // runs when the mouse leaves
    this.el.nativeElement.style.background = '';             // remove the colour
  }
  constructor(private el: ElementRef) {}                     // ElementRef = the real <p> element
}
```
```html
<!-- Use the directive like a normal attribute and pass a colour -->
<p appHighlight="lightblue">Hover me</p>
```

**Say this in the interview:**
> "Directives are classes that attach behaviour to elements in the DOM. They let me extend HTML with custom attributes or elements and change the appearance, behaviour or structure of the page. For example, I can write an `appHighlight` directive that changes the background colour on hover."

**Tip:** In Angular 17+, use `Renderer2` or `@HostBinding` instead of touching `nativeElement` directly if your app may run on the server (SSR).

---

### Q3. Explain the different types of Angular directives?

**In simple words:** There are three types of directives: **Component**, **Structural** and **Attribute**.

**Real-life example:** Think of a house.
- A **component** is a full room - it has its own walls and furniture (its own template).
- A **structural** directive is a builder who adds or removes rooms.
- An **attribute** directive is a painter who changes the colour of an existing room.

**How it works / key points:**

| Type | What it does (simple words) | Examples |
|---|---|---|
| Component | A directive that has its own HTML template (its own view) | `@Component({...})` |
| Structural | Adds or removes elements from the page; starts with `*` | `*ngIf`, `*ngFor`, `*ngSwitchCase` |
| Attribute | Changes the look or behaviour of an element that already exists | `ngClass`, `ngStyle`, `ngModel`, custom `[appHighlight]` |

- **DOM** = Document Object Model, the tree of elements the browser builds from your HTML.
- Angular 17+ added **built-in control flow** (`@if`, `@for`, `@switch`). It replaces most uses of structural directives.

**Code example:**
```html
<!-- @if: show one block or the other -->
@if (user) { <p>{{ user.name }}</p> } @else { <p>Not logged in</p> }

<!-- @for: loop over a list; track tells Angular how to identify each item; @empty shows when list is empty -->
@for (item of items; track item.id) { <li>{{ item.name }}</li> } @empty { <li>No items</li> }

<!-- @switch: pick one block based on a value -->
@switch (role) { @case ('admin') { <admin-panel /> } @default { <user-panel /> } }
```

**Say this in the interview:**
> "Angular has three types of directives. Component directives have their own template. Structural directives like `*ngIf` and `*ngFor` change the DOM layout by adding or removing elements. Attribute directives like `ngClass` change the look or behaviour of an existing element. In Angular 17+, I mostly use the new `@if`, `@for` and `@switch` control flow instead of structural directives."

**Common mistake:** Forgetting `track` in `@for`. It is required, and it helps Angular update lists quickly.

---

### Q4. Explain the importance of NPM and node_modules folder?

**In simple words:** **NPM** (Node Package Manager) is a tool that downloads and manages JavaScript libraries (called **packages**). The **`node_modules`** folder is where all those downloaded packages are stored on your machine.

**Real-life example:** NPM is like a grocery delivery app. `package.json` is your shopping list. `node_modules` is your fridge, where the delivered items are kept.

**How it works / key points:**
- `npm install` reads `package.json` and downloads everything into `node_modules`.
- Angular itself (`@angular/core`, `rxjs`, `zone.js`, `typescript`) is installed through NPM.
- **Never commit** `node_modules` to source control - add it to `.gitignore`. It can always be rebuilt from `package.json` + `package-lock.json`.
- `npm ci` does a clean, exact install from the lock file. It is preferred in **CI pipelines** (automatic build servers).

**Code example:**
```bash
npm install        # read package.json and download all packages into node_modules
npm ci             # delete node_modules and install the exact versions from package-lock.json
```

**Say this in the interview:**
> "NPM is the package manager we use to install, version and manage JavaScript libraries, including Angular itself. The `node_modules` folder is where those packages and their dependencies physically live. We never commit `node_modules`; we regenerate it with `npm install`, or `npm ci` in CI pipelines for an exact, clean install."

**Common mistake:** Pushing `node_modules` to Git. It is huge and machine-specific.

---

### Q5. Explain the importance of package.json file in Angular?

**In simple words:** `package.json` is the **ID card** of your project. It lists every library the project needs (with versions) and some handy commands (scripts). Anyone can run `npm install` and get the same setup.

**Real-life example:** It is like a recipe card. It lists the ingredients (packages) and the steps (scripts), so any cook can make the same dish.

**How it works / key points:**
- **dependencies:** packages needed when the app **runs** (Angular core, RxJS).
- **devDependencies:** packages needed only to **build or test** (CLI, TypeScript, Karma/Jest).
- **Version symbols:** `^` allows minor updates (e.g. 18.0 -> 18.5), `~` allows only patch updates (e.g. 7.8.0 -> 7.8.3), no symbol means one exact version.
- **`package-lock.json`** locks the exact installed versions of every package, so every build is the same (reproducible).

**Code example:**
```json
{
  "name": "my-app",
  "scripts": { "start": "ng serve", "build": "ng build", "test": "ng test" },
  "dependencies": { "@angular/core": "^18.0.0", "rxjs": "~7.8.0" },
  "devDependencies": { "@angular/cli": "^18.0.0", "typescript": "~5.4.0" }
}
```
- `scripts` -> `npm start` runs `ng serve`, `npm run build` runs `ng build`.
- `dependencies` -> needed at runtime.
- `devDependencies` -> needed only on the developer/build machine.

**Say this in the interview:**
> "`package.json` is the manifest of the project. It lists all dependencies and devDependencies with their versions and defines scripts like start, build and test. With it, anyone can recreate the same environment using `npm install`, and `package-lock.json` locks the exact versions for reproducible builds."

---

### Q6. What is TypeScript and why do we need it?

**In simple words:** **TypeScript** is JavaScript with **types** added. It is made by Microsoft. You write TypeScript, and it is **compiled** (converted, also called **transpiled**) into plain JavaScript that browsers understand. Angular itself is written in TypeScript.

**Real-life example:** JavaScript is like writing a letter with no spell-checker. TypeScript is the same letter, but with a spell-checker that underlines mistakes **before** you send it.

**How it works / key points:**
- TypeScript is a **superset** of JavaScript - all JavaScript is valid TypeScript, plus extra features.
- **Compile-time type checking:** catches bugs before the code runs.
- **Better tooling:** IntelliSense (auto-complete), safe refactoring, "go to definition".
- **OOP features:** interfaces, classes, access modifiers (`private`, `public`), generics - very familiar to C#/.NET developers.
- **Decorators** (`@Component`, `@Injectable`) are central to how Angular reads metadata.
- You can use modern JavaScript features and still target older runtimes.

**Code example:**
```typescript
interface Customer { id: number; name: string; }   // a "shape" that every Customer must follow

function greet(c: Customer): string {              // c must be a Customer; function returns a string
  return `Hello ${c.name}`;                        // compiler knows c.name exists and is a string
}
```

**Say this in the interview:**
> "TypeScript is a superset of JavaScript from Microsoft that adds static types, interfaces, classes, generics and decorators, and it transpiles to plain JavaScript. We need it because it catches bugs at compile time, gives great tooling, and its OOP style feels natural for .NET developers. Angular is written in TypeScript and uses decorators heavily."

---

### Q7. Explain importance of Angular CLI?

**In simple words:** **Angular CLI** (Command Line Interface) is a tool you use from the terminal. It creates new projects, generates files, runs the app, builds it and tests it - all with a standard, best-practice structure.

**Real-life example:** It is like a TV remote for your project. One button to create, one to run, one to build. You do not open the TV and connect wires by hand.

**How it works / key points:**

| Command | What it does |
|---|---|
| `ng new my-app` | Create a new workspace/app |
| `ng generate component customer` (`ng g c`) | Create a component/service/pipe/guard etc. with all files |
| `ng serve` | Run a development server with live reload |
| `ng build` | Compile the app into the `dist/` folder (production by default in modern versions) |
| `ng test` / `ng e2e` | Run unit / end-to-end tests |
| `ng add @angular/material` | Add a library and auto-configure it (using its **schematics** - setup scripts) |
| `ng update` | Upgrade Angular versions with automatic code migrations |

- The modern CLI uses an **esbuild/Vite**-based application builder, so builds are much faster.

**Say this in the interview:**
> "Angular CLI is the command-line tool to create, scaffold, build, serve, test and update Angular apps with a consistent, best-practice structure. I use `ng new`, `ng g c`, `ng serve`, `ng build`, and `ng update` for version upgrades with automatic migrations. The modern CLI uses esbuild and Vite, so builds are very fast."

---

### Q8. Explain the importance of Component and Modules?

**In simple words:** A **component** is one piece of the screen. It has a TypeScript class (logic), an HTML template (view) and styles. A **module** (`NgModule`) is a box that groups related components, directives, pipes and services together.

**Real-life example:** Components are LEGO bricks - a header brick, a menu brick, a product-card brick. A module is the box that holds a set of related bricks (for example, "all Customer bricks").

**How it works / key points:**
- A component controls one part of the screen.
- **Standalone components** (Angular 14+) list their own `imports`, so they do not need an NgModule.
- Since **Angular 17**, standalone is the **default** for new projects. The app starts with `bootstrapApplication(AppComponent, appConfig)`.
- Modules are still important - many existing codebases and libraries use them.

**Code example (standalone, modern):**
```typescript
@Component({
  selector: 'app-customer',                      // the HTML tag: <app-customer>
  standalone: true,                              // no NgModule needed
  imports: [FormsModule],                        // this component needs ngModel, so import FormsModule
  template: `<input [(ngModel)]="name"> Hello {{ name }}`  // two-way bind the input to "name"
})
export class CustomerComponent { name = ''; }    // the data the template shows
```

**Classic NgModule:**
```typescript
@NgModule({
  declarations: [AppComponent, CustomerComponent],          // components, directives, pipes that belong here
  imports: [BrowserModule, FormsModule, HttpClientModule],  // other modules this module needs
  providers: [CustomerService],                             // services
  bootstrap: [AppComponent]                                 // root component that starts the app
})
export class AppModule {}
```

**Say this in the interview:**
> "A component is the basic UI building block - a class, a template and styles that control a portion of the screen. A module groups related components, directives, pipes and services into one unit. Since Angular 14 we have standalone components that declare their own imports, and since Angular 17 they are the default, bootstrapped with `bootstrapApplication`. I still understand NgModules because many existing apps use them."

---

### Q9. What is a decorator in Angular?

**In simple words:** A **decorator** is a function that starts with `@`. You put it on a class, property, method or parameter to give Angular extra information (**metadata**) about it.

**Real-life example:** A decorator is like a label on a box: "Fragile", "Kitchen", "This side up". The box is the same, but the label tells the movers how to treat it.

**How it works / key points:**

| Kind | Where it goes | Examples |
|---|---|---|
| Class | On a class | `@Component`, `@Directive`, `@Pipe`, `@Injectable`, `@NgModule` |
| Property | On a class field | `@Input`, `@Output`, `@ViewChild`, `@ContentChild`, `@HostBinding` |
| Method | On a method | `@HostListener` |
| Parameter | On a constructor parameter | `@Inject`, `@Optional`, `@Self`, `@SkipSelf`, `@Host` |

- Newer Angular also has **function-based** versions: `input()`, `output()`, `viewChild()`, `inject()`.

**Code example:**
```typescript
@Component({ selector: 'app-child', standalone: true, template: `{{ name }}` }) // class decorator
export class ChildComponent {
  @Input() name = '';                          // property decorator: value comes from the parent
  @HostListener('click') onClick() {}          // method decorator: run when host is clicked
  age = input<number>(0);                      // modern function-based input (signal)
}
```

**Say this in the interview:**
> "A decorator is a function prefixed with `@` that attaches metadata to a class, property, method or parameter, telling Angular how to treat it. Examples are `@Component` on a class, `@Input` on a property, `@HostListener` on a method and `@Inject` on a parameter. Newer Angular also gives function versions like `input()`, `output()` and `inject()`."

---

### Q10. What are Annotations or MetaData?

**In simple words:** **Metadata** is the settings Angular needs to understand a class - for example, which selector, template and styles a component uses. We give this metadata through decorators. That is why decorators are also called **annotations**.

**Real-life example:** A new employee (a plain class) joins an office. The ID badge (metadata) says their name, department and desk number. Without the badge, security does not know who they are or where they belong.

**How it works / key points:**
- The **decorator** is the annotation (the `@Component(...)` part).
- The **object inside it** is the metadata (selector, templateUrl, styleUrls).
- Without metadata, the class is just a normal TypeScript class. The decorator tells the compiler "this is a component".

**Code example:**
```typescript
@Component({                          // <- the decorator / annotation
  selector: 'app-root',               // <- metadata: the HTML tag name
  templateUrl: './app.component.html',// <- metadata: where the HTML lives
  styleUrls: ['./app.component.css']  // <- metadata: where the styles live
})
export class AppComponent {}          // plain class becomes a component
```

**Say this in the interview:**
> "Metadata is the configuration Angular needs to process a class, like the selector, template and styles of a component. We supply it through decorators, which are also called annotations, and the decorator stores it on the class. Without that metadata, `AppComponent` would just be a normal TypeScript class."

---

### Q11. What is a template?

**In simple words:** A **template** is the HTML part of a component. It is normal HTML plus Angular syntax like `{{ }}`, bindings, directives, pipes and control flow (`@if`, `@for`).

**Real-life example:** A template is like a form letter: "Dear {{ name }}, your order {{ id }} is ready." The text is fixed, and the blanks are filled with live data.

**How it works / key points:**
- **Inline template** (`template`): HTML written inside the `.ts` file. Good for small components.
- **External template** (`templateUrl`): HTML in a separate `.html` file. Better for bigger templates, better editor support, and cleaner **separation of concerns** (logic and view kept apart).

**Code example:**
```typescript
@Component({
  selector: 'app-hello',
  template: `<h1>{{ title | uppercase }}</h1>         <!-- show title in capital letters using a pipe -->
             <button (click)="save()">Save</button>` // call save() when the button is clicked
})
export class HelloComponent {
  title = 'welcome';
  save() { /* save logic */ }
}
```

**Say this in the interview:**
> "A template is the HTML view of a component, enriched with Angular syntax such as interpolation, bindings, directives, pipes and control flow. It can be inline using `template` for small components, or in a separate file using `templateUrl` for larger ones."

---

### Q12. Explain the four types of data bindings in Angular?

**In simple words:** **Data binding** connects your component's data to the HTML. There are four types: **interpolation**, **property binding**, **event binding** and **two-way binding**.

**Real-life example:** Think of a scoreboard at a cricket match.
- Interpolation / property binding: the scorer updates the score and the board shows it (data -> screen).
- Event binding: a fan presses a buzzer and the scorer hears it (screen -> data).
- Two-way binding: a shared whiteboard - anyone writes, everyone sees the change.

**How it works / key points:**

| Type | Syntax | Direction |
|---|---|---|
| Interpolation | `{{ value }}` | Component -> View |
| Property binding | `[property]="value"` | Component -> View |
| Event binding | `(event)="handler()"` | View -> Component |
| Two-way binding | `[(ngModel)]="value"` | Both ways |

- Two-way binding is nicknamed **"banana in a box"** because `[( )]` looks like a banana inside a box.
- It is just property binding + event binding together: `[ngModel]="x" (ngModelChange)="x = $event"`.
- With signals, `model()` inputs also support two-way binding.

**Code example:**
```html
<h2>{{ customer.name }}</h2>                      <!-- interpolation: show text -->
<img [src]="photoUrl" [disabled]="isBusy">        <!-- property binding: set element properties -->
<button (click)="save()">Save</button>            <!-- event binding: call a method on click -->
<input [(ngModel)]="customer.name">               <!-- two-way binding: needs FormsModule -->
```

**Say this in the interview:**
> "Angular has four types of data binding. Interpolation and property binding send data from the component to the view. Event binding sends user actions from the view to the component. Two-way binding with `[(ngModel)]`, the 'banana in a box', does both - it is just property binding plus event binding combined."

**Common mistake:** Using `[(ngModel)]` without importing `FormsModule` - you get the error "Can't bind to 'ngModel'".

---

### Q13. Explain architecture of Angular?

**In simple words:** An Angular app is a **tree of components**. Components show the screen through **templates**, use **data binding** and **directives** to talk to the view, get shared logic from **services** through **dependency injection**, and the **router** swaps pages.

**Real-life example:** A restaurant.
- Components = tables where customers sit (each one a part of the screen).
- Templates = the menu card the customer sees.
- Services = the kitchen that does the real work.
- Dependency injection = the manager who assigns a waiter to each table.
- Router = the host who walks you to a different section.

**How it works / key points (the building blocks):**
1. **Modules / standalone config** - organise and start (bootstrap) the app.
2. **Components** - UI logic; class + template + metadata.
3. **Templates** - HTML with Angular syntax.
4. **Metadata/decorators** - tell Angular how to process classes.
5. **Data binding** - keeps the component and the DOM in sync.
6. **Directives** - extend DOM behaviour.
7. **Services** - reusable business logic and HTTP calls.
8. **Dependency Injection** - gives services to components.
9. **Router** - moves between views.

```
Template <--- data binding (property/event) ---> Component class
                                                     |  (DI)
                                                  Services ---> HttpClient ---> Web API (.NET)
```

**Say this in the interview:**
> "An Angular app is a tree of components, each with a class and a template, organised into modules or standalone units. Components talk to the view through data binding and directives, and get shared logic and data from services provided through dependency injection. Services call the .NET Web API using HttpClient, and the router swaps views."

---

### Q14. What is SPA in Angular?

**In simple words:** A **Single Page Application (SPA)** loads one HTML page (`index.html`) only once. After that, it only changes parts of the screen and fetches data (JSON) - it never reloads the whole page.

**Real-life example:** A TV. You change channels, but you do not buy a new TV each time. The TV (page) stays; only the picture (content) changes.

**How it works / key points:**
- Faster, app-like experience - no full page **postbacks** (full round trips to the server).
- Less data over the network - only JSON, not full HTML pages.
- The browser URL still changes (using the **History API**), so bookmarks and the back button still work.
- Downsides: a bigger first download and harder **SEO** (search engine ranking). Fixed with **lazy loading** and **SSR** (`@angular/ssr`).

**Say this in the interview:**
> "A Single Page Application loads one HTML page once, and after that only swaps parts of the UI and fetches JSON data without full page reloads. It feels faster and sends less data. The URL still changes through the History API, so bookmarks and the back button work. The trade-offs are initial bundle size and SEO, which we handle with lazy loading and SSR."

---

### Q15. How to implement SPA in Angular?

**In simple words:** You build an SPA in Angular with the **Router**. You map URLs to components, put a `<router-outlet>` where pages should appear, and use `routerLink` instead of normal links.

**Real-life example:** A photo frame on a wall. The frame (`<router-outlet>`) stays fixed. You only change the photo inside it based on which button (`routerLink`) you press.

**How it works / key points (steps):**
1. Define a `Routes` array (URL -> component).
2. Register it with `provideRouter(routes)` (standalone) or `RouterModule.forRoot(routes)` (NgModule).
3. Add `<router-outlet></router-outlet>` in the main (shell) component.
4. Use `routerLink` for navigation.

(See Q16 for full code.)

**Say this in the interview:**
> "SPA in Angular is implemented using the Router. I define routes that map URLs to components, register them with `provideRouter` or `RouterModule.forRoot`, place a `<router-outlet>` where views are swapped, and navigate with `routerLink` instead of normal hyperlinks."

**Common mistake:** Using `href` instead of `routerLink`. `href` reloads the whole page and breaks the SPA.

---

### Q16. How to implement routing in Angular?

**In simple words:** Create a list of routes (path -> component), register it with the router, add `<router-outlet>`, and navigate with `routerLink` (in HTML) or `Router.navigate()` (in code).

**Real-life example:** A building directory in a lobby. "Floor 1 = Home, Floor 2 = Customers." The lift (router) takes you to the right floor (component) when you press a button (link).

**How it works / key points:**
- `path: ''` with `redirectTo` sends the empty URL to a default page.
- `:id` is a **route parameter** - a value that comes from the URL.
- `canActivate` adds a **guard** - a check that runs before the page opens (e.g. "is the user logged in?").
- `'**'` is the **wildcard** route (any unknown URL). Keep it **last**.

**Code example:**
```typescript
// app.routes.ts
export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },                              // empty URL -> /home
  { path: 'home', component: HomeComponent },                                       // /home shows HomeComponent
  { path: 'customer/:id', component: CustomerComponent, canActivate: [authGuard] }, // /customer/5, only if guard allows
  { path: '**', component: NotFoundComponent }                                      // wildcard - keep last
];

// main.ts (standalone, Angular 17+)
bootstrapApplication(AppComponent, { providers: [provideRouter(routes)] });       // register the routes

// Classic NgModule
@NgModule({ imports: [RouterModule.forRoot(routes)], exports: [RouterModule] })
export class AppRoutingModule {}
```
```html
<nav>
  <a routerLink="/home" routerLinkActive="active">Home</a>   <!-- adds "active" CSS class when on /home -->
  <a [routerLink]="['/customer', 5]">Customer 5</a>          <!-- builds /customer/5 -->
</nav>
<router-outlet></router-outlet>                              <!-- the matched component appears here -->
```
```typescript
constructor(private router: Router) {}                            // inject the Router
goToCustomer(id: number) { this.router.navigate(['/customer', id]); } // navigate from code
```

**Say this in the interview:**
> "I create a routes array that maps paths to components, including a default redirect, route parameters like `:id`, guards with `canActivate`, and a wildcard route at the end. I register it with `provideRouter` or `RouterModule.forRoot`, add a `<router-outlet>`, and navigate with `routerLink` in the template or `router.navigate()` in code."

**Common mistake:** Putting the `'**'` wildcard route before other routes. The router matches in order, so it catches everything.

---

### Q17. Explain Lazy Loading?

**In simple words:** **Lazy loading** means the code for a feature is downloaded **only when the user goes to it**, not when the app starts. This makes the first load smaller and faster.

**Real-life example:** A buffet restaurant does not cook every dish at 9 AM. It cooks the special dessert only when someone orders it. The kitchen starts faster and food is not wasted.

**How it works / key points:**
- Angular CLI splits lazy routes into separate JavaScript files called **chunks**.
- Great for large apps with many feature areas (Admin, Reports, etc.).
- **Preloading strategies** (like `PreloadAllModules`) can download those chunks quietly in the background after the app starts.
- Inside a template, `@defer` blocks lazy-load parts of a page.

**Say this in the interview:**
> "Lazy loading means loading a feature's code only when the user navigates to it, instead of loading everything at startup. The CLI splits lazy routes into separate chunks, which reduces the initial bundle size and improves first-load time. I can combine it with preloading strategies, and at template level I can use `@defer` blocks."

---

### Q18. How to implement Lazy Loading in Angular?

**In simple words:** In the route config, use `loadComponent` (for a standalone component) or `loadChildren` (for a routes file or module) with a dynamic `import()`. Also make sure the lazy feature is **not** imported normally anywhere else.

**Real-life example:** A library keeps rare books in the store room. The catalogue (route) only says where the book is. The librarian fetches it (`import()`) only when someone asks.

**How it works / key points:**
- `import('...')` is a **dynamic import** - it loads a file at runtime, on demand.
- In a classic lazy NgModule, use `RouterModule.forChild(routes)`, **not** `forRoot`.
- If you import the lazy component/module directly somewhere else, it gets bundled into the main file and is no longer lazy.

**Code example:**
```typescript
export const routes: Routes = [
  // Standalone component (Angular 14+): load ReportsComponent only when /reports is opened
  { path: 'reports', loadComponent: () => import('./reports/reports.component').then(m => m.ReportsComponent) },

  // Child routes file (standalone style): load all admin routes on demand
  { path: 'admin', loadChildren: () => import('./admin/admin.routes').then(m => m.ADMIN_ROUTES) },

  // Classic NgModule: load the whole CustomerModule on demand
  { path: 'customer', loadChildren: () => import('./customer/customer.module').then(m => m.CustomerModule) }
];
```

Optional preloading:
```typescript
provideRouter(routes, withPreloading(PreloadAllModules)) // after startup, download lazy chunks in background
```

Template-level lazy loading:
```html
<!-- Load heavy-chart only when it scrolls into view; show placeholder until then -->
@defer (on viewport) { <heavy-chart /> } @placeholder { <p>Loading chart...</p> }
```

**Say this in the interview:**
> "I use `loadComponent` for a standalone component or `loadChildren` for a routes file or NgModule, with a dynamic `import()` in the route config. Inside a classic lazy module I use `RouterModule.forChild`. I make sure the feature isn't imported eagerly anywhere, optionally add `withPreloading(PreloadAllModules)`, and use `@defer` for lazy parts of a template."

**Common mistake:** Importing the lazy module in `AppModule` imports - that makes it eager again.

---

### Q19. Define Services?

**In simple words:** A **service** is a class with `@Injectable` that holds logic or data that is **not tied to a screen** - like API calls, logging, caching or shared data. Angular gives (injects) it to components that need it.

**Real-life example:** In a restaurant, the waiter (component) talks to the customer. The kitchen (service) cooks the food. Many waiters share the same kitchen.

**How it works / key points:**
- Keeps components **thin** - they only handle the screen (presentation).
- `providedIn: 'root'` creates **one shared instance** for the whole app (a **singleton**).
- It is also **tree-shakable** - if nobody uses it, it is removed from the final build.

**Code example:**
```typescript
@Injectable({ providedIn: 'root' })                    // one app-wide instance, removed if unused
export class CustomerService {
  private http = inject(HttpClient);                   // get HttpClient through DI
  getAll() {
    return this.http.get<Customer[]>('/api/customers'); // call the .NET API, returns an Observable
  }
}
```

**Say this in the interview:**
> "A service is a class decorated with `@Injectable` that holds reusable logic or data not tied to a view - for example HTTP calls, logging, caching or shared state. It is injected into components through DI. With `providedIn: 'root'`, I get one shared, tree-shakable instance, and my components stay thin."

---

### Q20. What is Dependency Injection?

**In simple words:** **Dependency Injection (DI)** means a class does **not create** the things it needs with `new`. Instead, it **asks** for them, and Angular hands them over. The part of Angular that hands them over is called the **injector**.

**Real-life example:** In a hotel, you do not go to the kitchen to cook breakfast. You call room service and say "I need breakfast". The hotel decides who cooks it and brings it to you.

**How it works / key points:**
- The component says **what** it needs. The injector decides **how** to create it and **which instance** to give.
- It follows **Inversion of Control** (IoC) - the framework controls object creation, not your class. Same idea as DI in **ASP.NET Core**.
- **Hierarchical injectors:** root (environment) injector -> route/module injectors -> element (component) injectors.
- If you provide a service at component level, that component (and its children) get their **own** instance.

**Say this in the interview:**
> "Dependency Injection is a design pattern where a class receives its dependencies from an external injector instead of creating them with `new`. The component declares what it needs, and Angular decides how and which instance to provide. It's the same Inversion of Control idea as in ASP.NET Core, and Angular's injectors are hierarchical - root, route or module, and component level."

---

### Q21. How to implement Dependency Injection?

**In simple words:** Three steps: mark the class with `@Injectable`, register it (usually `providedIn: 'root'`), then ask for it in a constructor or with the `inject()` function.

**Real-life example:** A company registers a plumber with the building office (register). When your flat needs a plumber, you just call the office (inject) and they send the registered one.

**How it works / key points:**
- **Constructor injection** - the classic way.
- **`inject()` function** - the modern way; works in fields and functions.
- Where you provide it controls the **lifetime** (one per app, one per component, etc.).
- **Provider variations:**
  - `useClass` - give a different class.
  - `useValue` - give a fixed value (often with an **InjectionToken**, a key for non-class values).
  - `useFactory` - build the value with a function.
  - `useExisting` - point one token to an already existing service (an alias).

**Code example:**
```typescript
// 1. Create and register
@Injectable({ providedIn: 'root' })                       // one instance for the whole app
export class LoggerService { log(msg: string) { console.log(msg); } }

// 2a. Constructor injection (classic)
export class CustomerComponent {
  constructor(private logger: LoggerService) {}           // Angular passes the LoggerService in
}

// 2b. inject() function (modern)
export class CustomerComponent {
  private logger = inject(LoggerService);                 // same result, less code
}
```

Other ways to provide:
```typescript
@Component({ providers: [LoggerService] })       // new instance per component
@NgModule({ providers: [LoggerService] })        // module level

// Provider variations
providers: [
  { provide: LoggerService, useClass: FileLoggerService },        // ask for Logger, get FileLogger
  { provide: API_URL, useValue: 'https://localhost:5001/api' },   // InjectionToken with a fixed value
  { provide: Config, useFactory: () => loadConfig() },            // value built by a function
  { provide: OldLogger, useExisting: LoggerService }              // alias: OldLogger -> same LoggerService
]
```

**Say this in the interview:**
> "I mark the class with `@Injectable`, register a provider - usually `providedIn: 'root'` - and request it through the constructor or the `inject()` function. I can also provide it at component level for a separate instance, and use `useClass`, `useValue` with an InjectionToken, `useFactory` or `useExisting` to control what gets injected."

---

### Q23. What's the benefit of Dependency Injection?

**In simple words:** DI gives **loose coupling** - classes are not glued to specific implementations. That makes code easier to test, swap and maintain.

**Real-life example:** A phone charger with a standard USB port. You can plug in any brand's cable. If the cable breaks, you swap it - you do not throw away the phone.

**How it works / key points:**
- **Testability:** inject fake/mock services in unit tests (using `TestBed` providers).
- **Loose coupling:** swap the implementation with `useClass` without touching the classes that use it.
- **Single instance / shared state:** singletons through the root injector.
- **Central configuration:** one place controls lifetime and implementation.
- **Less boilerplate:** no long chains of `new A(new B(new C()))`.

**Code example:**
```typescript
// In a unit test: replace the real service with a fake one
TestBed.configureTestingModule({
  providers: [{ provide: CustomerService, useValue: { getAll: () => of([]) } }] // fake returns empty list
});
```

**Say this in the interview:**
> "DI gives loose coupling. Classes depend on abstractions, not on creating concrete objects. That makes testing easy because I can inject mocks with TestBed, lets me swap implementations with `useClass`, gives shared singletons, keeps configuration in one place, and removes manual `new` chains."

---

### Q24. Differentiate between ng serve and ng build?

**In simple words:** `ng serve` builds the app **in memory** and runs a local server for development, with live reload. `ng build` compiles the app and **writes files** to the `dist/` folder so you can deploy them.

**Real-life example:** `ng serve` is cooking at home and tasting as you go. `ng build` is packing the food in boxes to send to the restaurant.

**How it works / key points:**

| | `ng serve` | `ng build` |
|---|---|---|
| Purpose | Development | Deployment |
| Output | Kept in memory, nothing saved to disk | Real files saved in `dist/` |
| Server | Starts a dev server (default `localhost:4200`) | No server; you deploy to IIS/Nginx/Azure etc. |
| Live reload | Yes | No (`--watch` rebuilds on change) |
| Default config | development | production (Angular 12+) |

**Say this in the interview:**
> "`ng serve` builds the app in memory and runs a dev server on localhost:4200 with live reload, for development. `ng build` compiles the app and writes the output to `dist/` for deployment to IIS, Nginx or Azure. Since Angular 12, `ng build` uses the production configuration by default."

---

### Q25. Explain the --prod parameter in ng build?

**In simple words:** `--prod` used to make an **optimised production build**. It is now **deprecated/removed**. Use `ng build --configuration production` instead - and since Angular 12, plain `ng build` already does this by default.

**Real-life example:** Packing a suitcase for a flight. You remove things you do not need, fold everything tightly, and label the bag. The production build does the same with your code.

**How it works / key points (what a production build does):**
- **AOT compilation** (Ahead-of-Time) - templates are compiled at build time, not in the browser.
- **Minification / uglification** - smaller, harder-to-read JavaScript.
- **Tree shaking** - removes code nobody uses.
- **Bundling and hashing** - files get hashed names (e.g. `main.a1b2c3.js`) so browsers fetch new versions (**cache busting**).
- **Environment replacement** - `fileReplacements` swaps `environment.ts` with `environment.prod.ts`.
- **Budgets** - warns or fails the build if bundles get bigger than a set size.
- Turns off dev-mode checks and source maps (by default).

**Code example:**
```bash
ng build                               # production by default (v12+)
ng build --configuration production    # explicit production build
ng build --configuration development   # dev build (no minification, with source maps)
```

**Say this in the interview:**
> "`--prod` produced an optimised production build with AOT, minification, tree shaking, bundling with hashed file names and environment file replacement. It's deprecated now - we use `ng build --configuration production`, which is already the default for `ng build` since Angular 12. A production build also checks size budgets and disables dev-mode checks."

**Common mistake:** Saying `ng build --prod` in an interview for a modern version. Mention that it is replaced by `--configuration production`.

---

[<- Back to Module 3 - Angular](README.md)
