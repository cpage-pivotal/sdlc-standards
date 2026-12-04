# Angular rules

For Angular applications: TypeScript, templates and styles.

## Architecture

### NG-ARCH-001 · Standalone components · HIGH

**Rule.** Components, directives and pipes are standalone. No new `NgModule`.
**Why.** Each piece states its own dependencies, and the application needs no module wiring.
**Breaks it.** A new `@NgModule`, or a new component declared in one; `standalone: false`.
**Instead.** A component with its own `imports: [...]`, bootstrapped and routed directly (`loadComponent`).

### NG-ARCH-002 · Folders by feature · MEDIUM

**Rule.** Application code is organized by business feature (`src/app/orders/`, `src/app/payments/`), each folder holding its components, services and models.
**Breaks it.** New files in, or new folders named, `components/`, `services/`, `models/`, `pipes/`.
**Instead.** Put the new files in the feature folder they serve. Code shared by several features goes in `shared/`, named for what it does.

## State and change detection

### NG-ZONE-001 · Zoneless · HIGH

**Rule.** Applications run without zone.js: `provideZonelessChangeDetection()` in the application config, and no `zone.js` polyfill.
**Why.** Change detection runs because state changed, not because something somewhere was async. It is faster and has no hidden triggers.
**Breaks it.** Adding `zone.js` to `polyfills` or as a dependency; `provideZoneChangeDetection()`; using `NgZone` (`run`, `runOutsideAngular`, `onStable`); `setTimeout` or `ChangeDetectorRef.detectChanges()` to make the view update.
**Instead.** Keep the state the view shows in signals; the view updates when they change.

### NG-STATE-001 · Signals for state · HIGH

**Rule.** Component and service state is held in signals: `signal()`, `computed()`, `linkedSignal()`, and the signal-based `input()`, `output()`, `model()` and `viewChild()` functions.
**Why.** Zoneless change detection follows signals. State in plain fields or subjects is not seen.
**Breaks it.** `@Input()`, `@Output()` or `@ViewChild()` decorators in new code; a `BehaviorSubject` or a mutable field holding state a template shows; subscribing to an observable to copy its value into a field.
**Instead.** `readonly orders = signal<Order[]>([])`, `readonly total = computed(...)`, `readonly order = input.required<Order>()`; `toSignal(observable)` for streams; `resource()`/`httpResource()` for loading data.

### NG-CD-001 · OnPush · MEDIUM

**Rule.** Components set `changeDetection: ChangeDetectionStrategy.OnPush`.
**Why.** The component is checked only when its inputs or signals change.

### NG-RX-001 · No unmanaged subscriptions · MEDIUM

**Rule.** A component does not call `subscribe()` without a teardown.
**Why.** A subscription that outlives its component leaks memory and keeps running.
**Breaks it.** `.subscribe(...)` in a component with no `takeUntilDestroyed()` and no unsubscribe.
**Instead.** `toSignal(...)`, or `.pipe(takeUntilDestroyed(this.destroyRef))`.

## Templates and dependency injection

### NG-TPL-001 · Built-in control flow · HIGH

**Rule.** Templates use `@if`, `@for` and `@switch`. A `@for` has a `track` expression that identifies the item.
**Why.** Built-in control flow needs no imports, type-checks better, and renders faster.
**Breaks it.** `*ngIf`, `*ngFor`, `[ngSwitch]`/`*ngSwitchCase` in a new or changed template; `@for` tracking `$index` over items that have an ID.
**Instead.** `@if (order(); as o) { ... } @else { ... }`, `@for (item of items(); track item.id) { ... } @empty { ... }`.

### NG-DI-001 · The inject function · MEDIUM

**Rule.** Dependencies are obtained with `inject()`, not constructor parameters.
**Instead.** `private readonly orders = inject(OrderService);`

## Styles (Angular Material)

### NG-MAT-001 · Material 3 tokens · MEDIUM

**Rule.** Material components and application styles take their colours, typography and shape from Material 3 design tokens: the system variables (`var(--mat-sys-primary)`, `var(--mat-sys-body-medium)`, ...) and the components' `mat.<component>-overrides(...)` mixins.
**Why.** Styles follow the theme, including dark mode and high contrast, and survive Material upgrades.
**Breaks it.** Hard-coded colours (`#3f51b5`, `rgb(...)`, named colours) in component styles; `::ng-deep`; selectors on Material's internal classes (`.mat-mdc-*`, `.mdc-*`).
**Instead.** `color: var(--mat-sys-on-surface)`; `@include mat.button-overrides((filled-container-color: var(--mat-sys-tertiary)))`.

### NG-MAT-002 · The Material 3 theme API · MEDIUM

**Rule.** Themes are defined with `mat.theme(...)` (Material 3).
**Breaks it.** `mat.define-light-theme`, `mat.define-palette`, `mat.all-component-themes`, or other Material 2 theming functions in new styles.
