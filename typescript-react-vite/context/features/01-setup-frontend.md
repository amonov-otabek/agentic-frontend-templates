# Feature 01 — Frontend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `typescript-react-vite`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Create the application foundation so the team is ready to write feature code: a strict
TypeScript Vite + React 19 SPA that boots clean, talks to the backend through one typed
envelope-aware `fetch` client, routes through a React Router data router with public /
auth / dashboard layout shells, themes light/dark from design tokens, localizes through
i18next, and builds to a static `dist/` served by `nginx:alpine` with SPA fallback.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `pnpm install` succeeds; only one lockfile (`pnpm-lock.yaml`) present.
- [ ] `@/*` alias resolves identically in `vite.config.ts` and `tsconfig.app.json`.
- [ ] `shared/libs/api.ts` prepends `VITE_API_URL`, attaches the bearer token, unwraps
      `{ success, data, meta? }`, throws typed `ApiError` on failure, and resolves `204` to
      `undefined`.
- [ ] The client attaches the in-memory access token; a `401` runs the registered refresh
      once (single-flight) and retries; a `401` from a public auth endpoint and every `403`
      come back as a typed `ApiError` with no refresh and no sign-out; no secrets are bundled
      (only `VITE_API_URL`).
- [ ] i18next loads `en/ru/uz`, the language detector + locale switch work, and every
      visible string resolves through `t(...)`.
- [ ] Light/dark theme toggles via `next-themes` (system default); all visual values come
      from `globals.css` tokens (no hardcoded hex/px).
- [ ] `createBrowserRouter` mounts the public, auth, and dashboard layout groups with the
      routes listed in Scope; dashboard routes carry `handle.titleKey`.
- [ ] The dashboard guard shows the loading state while the session is `restoring` and
      redirects only a settled `anonymous` session to `/sign-in` (requested URL kept);
      `authenticated` users are kept out of the auth group.
- [ ] Providers compose i18n → theme → query → toaster once and mount in `main.tsx`.
- [ ] `pnpm build` produces a static `dist/`; the `Dockerfile` builds it and serves via
      `nginx:alpine` with SPA fallback (`try_files … /index.html`).
- [ ] Test harness wired: Vitest + Testing Library (jsdom) and Playwright are installed and
      configured per `context/architecture.md` → Test structure (rule 8); the fixed root files
      `test/main.spec.tsx`, `test/app.spec.tsx`, `test/setup.ts`, `test/helpers.tsx` and
      `test/e2e/` exist; `pnpm test` collects and passes on a clean checkout with no `.env`,
      and `pnpm test:e2e` runs one smoke flow.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

- None directly. This feature defines the **client** of the backend envelope contract
  (`/api/v1`, `{ success, data, meta? }`) consumed by every later feature; it makes no
  real endpoint calls itself.

### UI / components used

- Layout shells (`src/layout/*`), `shared/components/provider/*`, `shared/components/ui/*`
  (shadcn primitives), `shared/components/widgets/{Icons,LocaleSwitch,ThemeToggle,Pager,StickyHeader}.tsx`,
  `shared/hooks/*`, tokens in `src/styles/globals.css`.

## Notes

### Scope

- **Stack & tooling** — Vite 8 (`@vitejs/plugin-react`), React 19 (StrictMode), strict
  TypeScript (`moduleResolution: bundler`, `verbatimModuleSyntax`, project refs:
  `tsconfig.app.json` / `tsconfig.node.json`), single `@/*` → `src/*` alias declared in
  both `vite.config.ts` and `tsconfig.app.json`. ESLint 10 flat config + Prettier +
  Husky + lint-staged. Package manager: pnpm (`pnpm-lock.yaml` is canonical — no second lockfile).
- **Env** — origin from `VITE_API_URL` only (public; default `http://localhost:3000`);
  no secrets in the client; `.env.local` gitignored, `.env.example` holds the public var.
- **Typed API client** (`src/shared/libs/api.ts`) — `api.get/getPaginated/post/put/patch/delete`;
  prepends `VITE_API_URL` origin, attaches the in-memory bearer token, unwraps the
  `{ success, data, meta? }` envelope, and throws a typed `ApiError(status, code, message, fields?)`
  on a non-2xx / `false` envelope / parse failure. `204` → `data: undefined`.
  Requests send `credentials: "include"`. Pagination via `?page&limit` → `meta`.
- **JWT + refresh plumbing** — in-memory access token (`setAccessToken` / `getAccessToken`)
  and the `401` → single-flight refresh → retry-once flow live in the client; a `401` from a
  public auth endpoint is not refreshed, and a `403` is a typed forbidden error that keeps
  the session (rules in `context/architecture.md` → Cross-cutting invariants). Persistence
  (`localStorage`), `loadSession()` and the session status store belong to the identity
  feature (`features/identity/services/authService.ts`, FEAT-02), which registers the
  refresh call and the session-lost callback with the client; this feature ships the flow
  with the registration hook and tests it with a fake refresh.
- **i18n** (`src/shared/i18n`) — i18next + react-i18next + browser language detector;
  `messages/{en,ru,uz}.json`; `routing.ts` locale list; all user-facing strings resolve
  through `t(...)` — no hardcoded copy.
- **Theme / tokens + dark mode** — Tailwind CSS v4 CSS-first `@theme` in
  `src/styles/globals.css`; OKLCH token palette with `:root` (light) + `.dark` overrides;
  `next-themes` class strategy, system default; Geist Variable font. shadcn (`base-nova`)
  primitives over `@base-ui/react` under `shared/components/ui/*` (generated, not hand-edited).
- **Router** (`src/app/router.tsx`) — `createBrowserRouter` data router mounting three
  layout groups: `PublicLayout` (`/`), `AuthLayout` (`/sign-in`, `/sign-up`,
  `/forgot-password`, `/reset-password`, `/two-factor`, `/verify-email`), `DashboardLayout`
  (`/dashboard`, `/messages`, `/users`, `/notifications`, `/audit`, `/analytics`,
  `/payments`, `/settings`). Each dashboard route carries a `handle.titleKey`.
- **Layout shell** (`src/layout/*`, PascalCase files) — `PublicLayout` + `PublicHeader` /
  `PublicFooter`, `AuthLayout`, `DashboardLayout` with `AppSidebar` + `DashboardHeader` +
  `UserNav`, and a `ComingSoon` placeholder.
- **Route guard** — reads the session status (`restoring | authenticated | anonymous`),
  never a token: loading state while `restoring`; a settled `anonymous` session on a
  dashboard route → `/sign-in` with the requested URL kept (`?redirect=`); `authenticated`
  users skip the auth group. Guards are UX-only — the backend remains the authz source of
  truth (a `403` shows the forbidden state and keeps the session; only a `401` whose refresh
  fails clears it). The status store arrives with FEAT-02; until then the guard is built
  and tested against the status contract.
- **Providers** (`src/shared/components/provider/Providers.tsx`) — compose once in order
  i18n → theme → TanStack Query → toaster (`sonner`); mounted in `main.tsx` wrapping
  `<RouterProvider/>`.
- **Production build** — `pnpm build` (`tsc -b` project refs, then `vite build` → static
  `dist/`); multi-stage `Dockerfile` builds then serves via `nginx:alpine`; `nginx.conf`
  SPA fallback (`try_files … /index.html`) + asset caching; `docker/compose/docker-compose.{dev,staging,production}.yml`; `scripts/{deploy,health}.sh`.
- **Test harness** — Vitest + Testing Library (jsdom) + Playwright config, the scripts
  `test` and `test:e2e`, and the fixed root files of `context/architecture.md` → Test
  structure (`test/main.spec.tsx`, `test/app.spec.tsx`, `test/setup.ts`, `test/helpers.tsx`
  with `renderWithProviders`, `test/e2e/` with one smoke flow). Every later feature adds its
  specs to this harness.
- Out of scope: any auth/business logic, feature data wiring, the wider test suite —
  breadth, e2e flows, accessibility checks and coverage (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
