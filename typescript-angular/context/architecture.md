# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned foundation
for an empty Angular SPA project; keep it locked once the first feature is built.

## Stack

| Layer                 | Technology                                              | Role               |
| --------------------- | ------------------------------------------------------- | ------------------ |
| Framework             | Angular (latest) — **standalone components, no NgModules** | SPA framework      |
| Language              | TypeScript 5.x — `strict: true`, no `any`              | all source         |
| Routing               | Angular Router (lazy, standalone route configs)         | navigation, guards |
| State                 | Angular **signals** for local/UI + view state; **RxJS** for async streams | reactivity |
| HTTP                  | `HttpClient` behind a typed API service + interceptors  | backend access     |
| Auth                  | JWT bearer via HTTP interceptor (attach + refresh-retry)| identity           |
| Styling               | SCSS with design tokens as **CSS custom properties** (Tailwind optional, tokens-first) | styling |
| Forms                 | Angular Reactive Forms + typed validators               | input handling     |
| Build                 | Angular CLI (`ng build`) → static `dist/`               | compile/bundle     |
| Unit/component tests  | `ng test` — runner **TBD — decided at `/setup`.** Options: Vitest (the Angular CLI unit-test builder), Jest, Karma + Jasmine. Recommended: Vitest through the CLI builder — the default of current Angular, no extra runner config | tests (wired by FEAT-01) |
| E2E tests             | Playwright                                              | end-to-end         |
| i18n                  | **TBD — decided at `/setup`.** Options: `@ngx-translate/core` (runtime catalogs), Transloco (`@jsverse/transloco`), built-in `@angular/localize` (compile-time, one build per locale). Recommended: Transloco — runtime switch without a reload, which the features require | localization |
| Charts                | **TBD — decided at `/setup`.** Options: `ng2-charts` (Chart.js), `ngx-echarts` (ECharts), `@swimlane/ngx-charts`. Recommended: `ng2-charts` — smallest surface for line / bar / pie; series colors read from the chart tokens | data viz (FEAT-03) |
| Quality               | ESLint (`angular-eslint`) + Prettier, Husky + lint-staged | lint/format/hooks |
| Static host           | `nginx:alpine` serving `dist/` with SPA fallback        | production         |

Package manager: **npm** is canonical (matches the SPA siblings and Docker build).
Pick one lockfile for the project and do not mix.

## Commands

| Action | Command |
| --- | --- |
| Dev server | `ng serve` (HMR on `:4200`) |
| Lint | `ng lint` |
| Format check | `npm run format:check` |
| Build (native gate) | `ng build` (production static `dist/`) |
| Unit/component tests | `ng test` (the unit runner of the Stack table) |
| E2E | `npm run e2e` (Playwright) |
| Production image (build) | `docker build -t angular-web .` |
| Full dev stack | `docker compose -f docker/compose/docker-compose.dev.yml up` |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate. Typecheck is part of
`ng build` (strict templates); there is no separate typecheck script. The test commands exist
from FEAT-01 on (see Test structure, rule 8).

## Folder structure

TypeScript path aliases (tsconfig `paths`): `@app/*`, `@core/*`, `@shared/*`,
`@features/*`, `@env/*`.

```
src/
├── main.ts                     ← bootstrapApplication(AppComponent, appConfig)
├── app/
│   ├── app.component.ts         ← root shell (router-outlet + layout)
│   ├── app.config.ts            ← providers: router, HttpClient, interceptors
│   ├── app.routes.ts            ← top-level routes (lazy feature routes)
│   ├── core/                    ← app-wide singletons (provided in root)
│   │   ├── http/                ← api.service (typed), http error mapping
│   │   ├── interceptors/        ← auth.interceptor, error.interceptor
│   │   ├── guards/              ← auth.guard, role.guard (CanActivateFn)
│   │   ├── auth/                ← auth.service, token store (signals)
│   │   └── models/              ← shared API/domain TS interfaces + envelope types
│   ├── shared/                  ← presentational, reusable, stateless
│   │   ├── components/          ← buttons, cards, inputs, badges (design system) + shell chrome (header, sidebar)
│   │   ├── directives/ pipes/   ← cross-cutting view helpers
│   │   ├── i18n/                ← translation setup + message catalogs (library: Stack → i18n)
│   │   └── tokens/              ← design-token SCSS + a11y utilities
│   └── features/<name>/         ← one folder per feature (see Feature shape)
├── styles/                      ← global styles, token definitions (CSS custom props)
└── environments/                ← environment.ts / environment.prod.ts (API base URL)

test/                            ← mirrors src/ (see Test structure)
Dockerfile                       ← multi-stage: build (node) → nginx:alpine static serve
nginx.conf                       ← SPA fallback (try_files → /index.html)
docker/
└── compose/                     ← docker-compose.{dev,staging,production}.yml
```

### Feature shape (every `features/<name>/`)

```
<name>.routes.ts   ← lazy route config for the feature
pages/             ← smart/container components (route targets; hold state, call services)
components/         ← presentational components for this feature
services/          ← feature logic + HTTP calls (via the core api.service)
models/            ← feature TS interfaces
validators/        ← reactive-form validators / Zod-equivalent schemas
```

Every file an agent creates must fit this tree; test files follow
**Test structure** below. New top-level folders require
developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── main.spec.ts               ← bootstrap: appConfig providers resolve
├── app.spec.ts                ← root shell: AppComponent, top-level routes
├── setup.ts                   ← self-contained test env (runner setup file)
├── helpers.ts                 ← render-with-providers, fixtures, mocks
├── app/core/                  ← mirrors src/app/core: http/, interceptors/, guards/, auth/
├── app/shared/                ← mirrors src/app/shared: components/, directives/, pipes/, i18n/
├── app/features/<name>/       ← mirrors the feature: pages/, components/, services/, …
└── e2e/                       ← <flow>.e2e-spec.ts
```

Source → spec mapping:

```
src/main.ts                                       → test/main.spec.ts
src/app/core/auth/auth.service.ts                 → test/app/core/auth/auth.service.spec.ts
src/app/features/identity/pages/users.page.ts     → test/app/features/identity/pages/users.page.spec.ts
```

1. **One location only.** Every test file lives under `test/` at the project root — never next to a source file, never inside a module/feature folder, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main.spec.ts` covers bootstrap only: `appConfig` providers, interceptors and router resolve. `app.spec.ts` covers the root shell only: `AppComponent`, top-level routes, guards wiring. `setup.ts` makes the suite self-contained: DOM matchers, global mocks (fetch/API client, storage, `matchMedia`, i18n), test env values — loaded by the runner as its setup file; no developer `.env` is required. `helpers.ts` holds TestBed builders and providers, fixtures and mocks — no assertions. Besides these four, the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same folder names, same file name, plus the `.spec.ts` suffix (`*.test.ts` is not used). This overrides the Angular CLI default of a spec beside each component — generate with `--skip-tests` and create the spec in `test/`.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the file that owns it — never in a "global" / "misc" / "utils" spec.
6. **Specs import only source code and the helpers file** — never another spec, never a fixture defined inside another spec.
7. **End-to-end tests** live only in `test/e2e/` (Playwright), named `<flow>.e2e-spec.ts`. Unit/integration specs never go there; the e2e folder may hold one `helpers` file of its own (route/bridge mocks, launch fixtures).
8. **Runner config follows the folder.** FEAT-01 wires the unit runner and Playwright and creates the four fixed root files and `e2e/`, so gate 4 can run from the first feature on. Unit runner (`ng test`): include `test/**/*.spec.ts`, exclude `test/e2e/**`, setup file `test/setup.ts`; Playwright `testDir: ./test/e2e`; coverage measures `src/`. If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`, `e2e/`) are identical across all stacks, so a developer moving between a TS and a Python API finds the same layout. A change to this rule is applied to every template at once.
10. **Legacy layout is drift, not precedent.** If existing code or a feature spec places tests elsewhere (e.g. a module's own `tests/` folder or `*.test.ts` files), new and modified tests still follow this section; moving the old ones is its own change — surface the drift to the developer, never silently mass-move files.

## Boundary rules (HARD)

1. **Smart vs presentational.** Page/container components own state and call services;
   presentational components in `shared/`/`components/` take inputs and emit outputs
   only — no HTTP, no service injection beyond pure view helpers.
2. **Services hold logic + HTTP.** All backend access goes through the core typed
   `api.service` (and feature services that wrap it). Components never call `HttpClient`
   directly.
3. **Typed API only.** Every request/response is typed against `core/models`; never
   pass `any` across the HTTP boundary. Map the envelope, never leak raw responses.
4. **Tokens-only styling.** No hardcoded colors/sizes/spacing — every visual value is
   a token (see `context/ui-context.md`).
5. **Auth via interceptor.** Token attach + the single-flight refresh-retry live in
   `auth.interceptor` (rules in Cross-cutting invariants); components and services never
   hand-attach the bearer header or refresh by themselves.
6. **Immutability everywhere.** Never mutate state objects/arrays — produce new values
   (signals `set`/`update` with new references; RxJS operators, not in-place mutation).
7. **Lazy by default.** Feature routes are lazy-loaded; the root bundle stays lean.

## Cross-cutting invariants

- **Change detection**: components use `ChangeDetectionStrategy.OnPush`; state is
  signals or observables (with `async` pipe) — no manual `markForCheck` hacks.
- **Environment config**: API base URL and flags come from `environments/*` only;
  no hardcoded URLs in components/services.
- **Response envelope** (mirrors the backend, defined in `core/models`):
  - success: `{ success: true, data, meta? }`
  - error: `{ success: false, error: { code, message, fields? } }`
  - paginated: `data` is the items array, `meta: { page, limit, total, totalPages }`
- **Error handling**: the HTTP error interceptor maps failures to typed errors; UI
  surfaces user-friendly messages and never swallows errors silently.
- **Session status**: `core/auth/auth.service` exposes a `status` signal:
  `'restoring' | 'authenticated' | 'anonymous'`. It starts as `restoring`; the session
  restore runs once on app start and settles it: `authenticated` (stored session accepted,
  refreshed once if needed) or `anonymous`. Sign-in sets `authenticated`; sign-out and a
  failed refresh set `anonymous`.
- **Route guards**: `auth.guard` / `role.guard` read the session status, never a token or
  flag that is still being filled. While `restoring` the guard waits for the restore to
  settle (the root shell shows the loading state); it redirects only on a settled status —
  `anonymous` on a protected route → `/auth/sign-in` with the requested URL kept
  (`?redirect=`) and restored after sign-in; an `authenticated` user on the public auth
  group → the app. `role.guard` shows the forbidden state to a signed-in user without the
  role — it never signs out.
- **401 → refresh (single-flight)**: only `auth.interceptor` refreshes. A `401` from a
  protected endpoint starts `POST /auth/refresh` as one shared in-flight call — parallel
  `401`s wait for the same refresh — and the request is retried once with the new token. A
  request whose `401` arrives after a refresh has already finished (it was sent with the old
  token) retries with the current token; it does not refresh again. A `401` from a public
  auth endpoint (`/auth/sign-in`, `/auth/sign-up`, `/auth/refresh`, `/2fa/verify`, forgot /
  reset password, verify-email / verify-phone) never triggers a refresh: it is a typed error
  shown inline as a credentials error. Only a `401` whose refresh fails clears the session
  and routes to `/auth/sign-in`.
- **403 is not a sign-out**: a `403` is a typed forbidden error rendered in place (the
  forbidden state of the screen); the session stays. A non-admin who opens an admin screen
  sees the forbidden state, not sign-in.
- **Accessibility**: semantic HTML, visible focus, keyboard reachability, and
  contrast are part of "done" — the gates check them.

## Decisions log

Locked decisions agents must not re-litigate.

- **Standalone components, no NgModules** — every component/directive/pipe is
  standalone; bootstrap via `bootstrapApplication` + `app.config.ts` providers.
- **Signals + RxJS split** — signals for synchronous view/local state; RxJS for async
  streams (HTTP, events). Bridge with `toSignal`/`toObservable`, not parallel stores.
- **Typed API service + interceptors** — one place for HTTP shape and auth; components
  stay framework-thin.
- **Tokens-first styling** — design tokens as CSS custom properties are the single
  source of visual truth; Tailwind, if used, is wired to the same tokens.
- **Static SPA on nginx** — built with `ng build`, served by `nginx:alpine` with SPA
  fallback (consistent with the Vite SPA siblings).
