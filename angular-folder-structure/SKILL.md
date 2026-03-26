---
name: angular-folder-structure
description: >
  Generates a production-ready Angular project folder structure with best practices.
  Use this skill whenever the user asks about Angular project structure, folder organization,
  module setup, lazy loading, NgRx store setup, or how to organize an Angular app.
  Trigger on phrases like: "angular folder structure", "how to structure angular project",
  "angular module structure", "angular lazy loading setup", "angular best practices folder",
  "scaffold angular app", "angular project layout", "how to organize angular",
  "angular auth module structure", "angular dashboard structure".
  Always use this skill for Angular architecture and structure tasks — don't handle ad hoc.
---

# Angular Folder Structure Skill

Generates a complete, production-ready Angular project structure with:
- Module name IS the folder — no `modules/` wrapper (e.g. `authentication/`, `dashboard/`)
- Per-module `containers/` and `views/` pattern only — no store/models inside modules
- Route file `{module}.routes.ts` at the root of each module folder
- Global `store/` and `models/` at `app/` root — shared across all modules
- Global `common/`, `services/`, `helpers/`, `utils/` at `app/` root
- Lazy-loaded routing via `app.routes.ts`
- Support for both **Angular 17+ (Standalone)** and **Angular 14-16 (NgModules)**

---

## Step 1 — Detect Angular Version

Ask the user if not already stated:
> "Are you using Angular 17+ (standalone components) or Angular 14-16 (NgModules)?"

Both versions share the same folder structure — only file contents differ.

---

## Step 2 — Generate Full Folder Structure

Always output the complete tree first, then explain each folder, then file contents.

### 📁 Full Project Structure

```
src/
├── app/
│   ├── app.component.ts
│   ├── app.component.html
│   ├── app.component.scss
│   ├── app.config.ts                        # Angular 17+ only
│   ├── app.module.ts                        # Angular 14-16 only
│   ├── app.routes.ts                        # Root routes — lazy loads all modules
│   │
│   ├── authentication/                      # Module folder — sits directly under app/
│   │   ├── containers/                      # Smart components (connected to store)
│   │   │   └── login-container/
│   │   │       ├── login-container.component.ts
│   │   │       ├── login-container.component.html
│   │   │       └── login-container.component.scss
│   │   ├── views/                           # Dumb/presentational components (UI only)
│   │   │   └── login/
│   │   │       ├── login.component.ts
│   │   │       ├── login.component.html
│   │   │       └── login.component.scss
│   │   ├── authentication.routes.ts         # Route file at module root
│   │   ├── authentication.module.ts         # Angular 14-16 only
│   │   └── index.ts                         # Barrel export
│   │
│   ├── dashboard/
│   │   ├── containers/
│   │   │   └── dashboard-container/
│   │   │       ├── dashboard-container.component.ts
│   │   │       ├── dashboard-container.component.html
│   │   │       └── dashboard-container.component.scss
│   │   ├── views/
│   │   │   ├── dashboard-stats/
│   │   │   │   ├── dashboard-stats.component.ts
│   │   │   │   ├── dashboard-stats.component.html
│   │   │   │   └── dashboard-stats.component.scss
│   │   │   └── dashboard-chart/
│   │   │       ├── dashboard-chart.component.ts
│   │   │       ├── dashboard-chart.component.html
│   │   │       └── dashboard-chart.component.scss
│   │   ├── dashboard.routes.ts              # Route file at module root
│   │   ├── dashboard.module.ts              # Angular 14-16 only
│   │   └── index.ts
│   │
│   ├── store/                               # ← Global NgRx store (all modules here)
│   │   ├── index.ts                         # Root state & reducers registration
│   │   ├── authentication/
│   │   │   ├── authentication.actions.ts
│   │   │   ├── authentication.effects.ts
│   │   │   ├── authentication.reducer.ts
│   │   │   ├── authentication.selectors.ts
│   │   │   └── authentication.state.ts
│   │   └── dashboard/
│   │       ├── dashboard.actions.ts
│   │       ├── dashboard.effects.ts
│   │       ├── dashboard.reducer.ts
│   │       ├── dashboard.selectors.ts
│   │       └── dashboard.state.ts
│   │
│   ├── models/                              # ← Global models/interfaces (all modules here)
│   │   ├── authentication.model.ts
│   │   └── dashboard.model.ts
│   │
│   ├── common/                              # Shared components, directives, pipes
│   │   ├── components/
│   │   │   └── button/
│   │   │       ├── button.component.ts
│   │   │       ├── button.component.html
│   │   │       └── button.component.scss
│   │   ├── directives/
│   │   │   └── click-outside.directive.ts
│   │   ├── pipes/
│   │   │   └── truncate.pipe.ts
│   │   └── common.module.ts                # Angular 14-16 only
│   │
│   ├── services/                           # Global singleton services
│   │   ├── api.service.ts
│   │   ├── auth.service.ts
│   │   └── storage.service.ts
│   │
│   ├── helpers/                            # Pure helper functions (no DI)
│   │   ├── date.helper.ts
│   │   ├── form.helper.ts
│   │   └── string.helper.ts
│   │
│   └── utils/                             # App-wide constants, enums, validators
│       ├── constants.ts
│       ├── enums.ts
│       └── validators.ts
│
├── assets/
│   ├── images/
│   ├── icons/
│   └── fonts/
├── environments/
│   ├── environment.ts
│   └── environment.prod.ts
└── styles/
    ├── _variables.scss
    ├── _mixins.scss
    └── styles.scss
```

---

## Step 3 — Folder Responsibilities

| Folder | Location | Responsibility |
|--------|----------|---------------|
| `{module}/` | `app/` root | Module folder — named directly (e.g. `authentication/`) |
| `containers/` | inside module | Smart components — dispatch NgRx actions, select from store |
| `views/` | inside module | Dumb components — `@Input()`/`@Output()` only, pure UI |
| `{module}.routes.ts` | inside module | Lazy-loaded child routes for this module |
| `store/` | `app/` root | **Global** — all NgRx state organized by module subfolder |
| `models/` | `app/` root | **Global** — all TypeScript interfaces and types |
| `common/` | `app/` root | Shared components, directives, pipes across all modules |
| `services/` | `app/` root | Global singleton services (`providedIn: 'root'`) |
| `helpers/` | `app/` root | Pure functions — no Angular DI, no side effects |
| `utils/` | `app/` root | Constants, enums, custom validators |

---

## Step 4 — Key File Contents

### `app.routes.ts` — Root Lazy Loading

```typescript
// Angular 17+ (Standalone)
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'authentication', pathMatch: 'full' },
  {
    path: 'authentication',
    loadChildren: () =>
      import('./authentication/authentication.routes')
        .then(m => m.AUTHENTICATION_ROUTES)
  },
  {
    path: 'dashboard',
    loadChildren: () =>
      import('./dashboard/dashboard.routes')
        .then(m => m.DASHBOARD_ROUTES)
  },
  { path: '**', redirectTo: 'authentication' }
];
```

```typescript
// Angular 14-16 (NgModules)
import { Routes } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'authentication', pathMatch: 'full' },
  {
    path: 'authentication',
    loadChildren: () =>
      import('./authentication/authentication.module')
        .then(m => m.AuthenticationModule)
  },
  {
    path: 'dashboard',
    loadChildren: () =>
      import('./dashboard/dashboard.module')
        .then(m => m.DashboardModule)
  },
  { path: '**', redirectTo: 'authentication' }
];
```

---

### `authentication.routes.ts` — Module Routes

```typescript
// Angular 17+ (Standalone)
import { Routes } from '@angular/router';
import { LoginContainerComponent } from './containers/login-container/login-container.component';

export const AUTHENTICATION_ROUTES: Routes = [
  { path: '', redirectTo: 'login', pathMatch: 'full' },
  { path: 'login', component: LoginContainerComponent }
];
```

```typescript
// Angular 14-16 (NgModules)
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { LoginContainerComponent } from './containers/login-container/login-container.component';

const routes: Routes = [
  { path: '', redirectTo: 'login', pathMatch: 'full' },
  { path: 'login', component: LoginContainerComponent }
];

@NgModule({
  imports: [RouterModule.forChild(routes)],
  exports: [RouterModule]
})
export class AuthenticationRoutingModule {}
```

---

### `store/index.ts` — Root State Registration

```typescript
import { authenticationReducer } from './authentication/authentication.reducer';
import { dashboardReducer } from './dashboard/dashboard.reducer';

export const appReducers = {
  authentication: authenticationReducer,
  dashboard: dashboardReducer
};
```

---

### `store/authentication/authentication.state.ts`

```typescript
import { User } from '../../models/authentication.model';

export interface AuthenticationState {
  user: User | null;
  token: string | null;
  loading: boolean;
  error: string | null;
}

export const initialAuthenticationState: AuthenticationState = {
  user: null,
  token: null,
  loading: false,
  error: null
};
```

### `store/authentication/authentication.actions.ts`

```typescript
import { createAction, props } from '@ngrx/store';
import { User } from '../../models/authentication.model';

export const login = createAction(
  '[Authentication] Login',
  props<{ email: string; password: string }>()
);
export const loginSuccess = createAction(
  '[Authentication] Login Success',
  props<{ user: User; token: string }>()
);
export const loginFailure = createAction(
  '[Authentication] Login Failure',
  props<{ error: string }>()
);
export const logout = createAction('[Authentication] Logout');
```

### `store/authentication/authentication.reducer.ts`

```typescript
import { createReducer, on } from '@ngrx/store';
import { initialAuthenticationState } from './authentication.state';
import * as AuthActions from './authentication.actions';

export const authenticationReducer = createReducer(
  initialAuthenticationState,
  on(AuthActions.login, state => ({ ...state, loading: true, error: null })),
  on(AuthActions.loginSuccess, (state, { user, token }) => ({
    ...state, user, token, loading: false
  })),
  on(AuthActions.loginFailure, (state, { error }) => ({
    ...state, error, loading: false
  })),
  on(AuthActions.logout, () => initialAuthenticationState)
);
```

### `store/authentication/authentication.selectors.ts`

```typescript
import { createFeatureSelector, createSelector } from '@ngrx/store';
import { AuthenticationState } from './authentication.state';

export const selectAuthState =
  createFeatureSelector<AuthenticationState>('authentication');

export const selectUser = createSelector(selectAuthState, s => s.user);
export const selectToken = createSelector(selectAuthState, s => s.token);
export const selectLoading = createSelector(selectAuthState, s => s.loading);
export const selectError = createSelector(selectAuthState, s => s.error);
```

---

### Container vs View Pattern

```typescript
// containers/login-container/login-container.component.ts — SMART
import { Component } from '@angular/core';
import { Store } from '@ngrx/store';
import { login } from '../../store/authentication/authentication.actions';
import { selectLoading, selectError } from '../../store/authentication/authentication.selectors';

@Component({
  selector: 'app-login-container',
  templateUrl: './login-container.component.html',
  styleUrls: ['./login-container.component.scss']
})
export class LoginContainerComponent {
  loading$ = this.store.select(selectLoading);
  error$ = this.store.select(selectError);

  constructor(private store: Store) {}

  onLogin(credentials: { email: string; password: string }) {
    this.store.dispatch(login(credentials));
  }
}
```

```html
<!-- login-container.component.html -->
<app-login
  [loading]="loading$ | async"
  [error]="error$ | async"
  (submitted)="onLogin($event)">
</app-login>
```

```typescript
// views/login/login.component.ts — DUMB
import { Component, EventEmitter, Input, Output } from '@angular/core';

@Component({
  selector: 'app-login',
  templateUrl: './login.component.html',
  styleUrls: ['./login.component.scss']
})
export class LoginComponent {
  @Input() loading = false;
  @Input() error: string | null = null;
  @Output() submitted = new EventEmitter<{ email: string; password: string }>();

  onSubmit(form: any) {
    this.submitted.emit(form.value);
  }
}
```

---

## Step 5 — CLI Scaffold Commands

```bash
# Generate container component
ng generate component authentication/containers/login-container --skip-tests

# Generate view component
ng generate component authentication/views/login --skip-tests

# Generate dashboard container
ng generate component dashboard/containers/dashboard-container --skip-tests

# Generate a global service
ng generate service services/auth --skip-tests

# Generate NgRx store feature (requires @ngrx/schematics)
ng generate feature store/authentication/authentication --skip-tests
```

---

## Step 6 — Adding a New Module Checklist

When user asks how to add a new module (e.g. `settings`):

- [ ] Create `settings/` folder directly under `app/`
- [ ] Add `containers/` with smart component(s)
- [ ] Add `views/` with dumb/presentational component(s)
- [ ] Create `settings.routes.ts` at the root of `settings/`
- [ ] Create `settings.module.ts` (Angular 14-16 only)
- [ ] Create `store/settings/` with actions, reducer, effects, selectors, state
- [ ] Register reducer in `store/index.ts`
- [ ] Add `models/settings.model.ts`
- [ ] Add lazy load entry in `app.routes.ts`
- [ ] Export public API via `index.ts` barrel file

---

## Quality Rules (internal)

- Module folders sit directly under `app/` — NEVER inside a `modules/` wrapper
- `store/` and `models/` are GLOBAL at `app/` root — NEVER inside individual module folders
- Route file: `{module}.routes.ts` at the root of the module folder
- Container naming: `{feature}-container` (e.g. `login-container`)
- containers/ = smart (store connected), views/ = dumb (@Input/@Output only)
- Always show both Angular 17+ and 14-16 versions for routing and module files
- All components use SCSS
- All services are `providedIn: 'root'` unless explicitly module-scoped
- helpers/ = pure functions, no Angular DI
- utils/ = constants, enums, validators only