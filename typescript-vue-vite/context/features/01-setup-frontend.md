# Feature 01 — Frontend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `typescript-vue-vite`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the SPA foundation so the team is ready to write feature code: a
strict-TypeScript Vue 3 app bootstrapped by Vite, wired with Pinia + TanStack
Query providers, vue-router with auth/public/dashboard layout shells and a guard,
a typed envelope API client (in-memory bearer + localStorage refresh), vue-i18n
(en/ru/uz), token-based theming with light/dark, and a static `nginx` build with
SPA fallback.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `src/main.ts` boots `createApp` with `providers` (Pinia + i18n + Vue Query) and `router`, mounting `#app`; `globals.css` imported.
- [ ] Typed `api` client exposes envelope unwrap, `ApiError`, in-memory bearer, `getPaginated` with `meta`, 204 handling; base URL read from `VITE_API_URL`; a `401` runs the registered refresh once (single-flight) and retries, while a `401` from a public auth endpoint and every `403` come back as a typed `ApiError` with no refresh and no sign-out.
- [ ] Router defines public/auth/dashboard sections under their layouts; `beforeEach` waits while the session is `restoring` and redirects only a settled `anonymous` session from `requiresAuth` routes to `sign-in` (requested URL kept).
- [ ] Theme provider flips `.light`/`.dark` on `<html>`, persists to `ui-theme`, defaults to `system`; all visuals use tokens (no inline hex).
- [ ] vue-i18n configured (Composition mode, en/ru/uz); `locale-switch` toggles instantly.
- [ ] `.env.example` documents `VITE_API_URL` only; `.env.local` gitignored; no secrets committed.
- [ ] `Dockerfile` builds static assets, served by `nginx:alpine` with SPA fallback; `pnpm build` produces `dist/`.
- [ ] Test harness wired: Vitest + Vue Test Utils (jsdom) and Playwright are installed and configured per `context/architecture.md` → Test structure (rule 8); the fixed root files `test/main.spec.ts`, `test/app.spec.ts`, `test/setup.ts`, `test/helpers.ts` and `test/e2e/` exist; `pnpm test` collects and passes on a clean checkout with no `.env`, and `pnpm test:e2e` runs one smoke flow.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

- None directly. Establishes the typed `api` client and `VITE_API_URL` base that
  all later features call (`/api/v1/...`).

### UI / components used

- `App.vue`, `HomeView.vue`, `DashboardView.vue`; layout shells; `theme-toggle`,
  `locale-switch`; shadcn-vue primitives under `shared/components/ui/`.

## Notes

### Scope

- **Bootstrap** (`src/main.ts`): `createApp(App).use(providers).use(router)`, mount
  `#app`, import `@/styles/globals.css`.
- **Providers** (`src/shared/components/provider/`): `providers.ts` registers Pinia
  (`@/shared/libs/store`), vue-i18n (`@/shared/i18n`), and `VueQueryPlugin` with a
  shared `queryClient` (`query-provider.ts`); `theme-provider.vue` toggles
  `.light`/`.dark` on `<html>` and persists to `localStorage('ui-theme')`,
  defaulting to `system`.
- **Typed API client** (`src/shared/libs/api.ts`): `ApiEnvelope<T>` =
  `{ success:true, data, meta? }` | `{ success:false, error:{ code, message, fields? } }`;
  `api.get/getPaginated/post/put/patch/delete`; `ApiError` (status, code, fields);
  base URL from `VITE_API_URL` (origin only, `/api/v1` added per call);
  in-memory `accessToken` via `setAccessToken`/`getAccessToken`; `credentials:'include'`;
  204 handling; `Paginated<T>` with `meta` (total/page/limit). The client owns the `401` →
  single-flight refresh → retry-once flow and the typed `403` (rules in
  `context/architecture.md` → Cross-cutting invariants); the refresh call and the
  session-lost callback are registered by `auth.service` in FEAT-02, so this feature ships
  the flow with the registration hook and tests it with a fake refresh.
- **Routing** (`src/app/router.ts`): `createWebHistory`; three sections, each under
  its own layout — public (`PublicLayout` → `/`), auth (`AuthLayout` → `/sign-in`,
  `/sign-up`, `/forgot-password`, `/reset-password`, `/two-factor`, `/verify-email`),
  dashboard (`DashboardLayout`, `meta.requiresAuth`). A `beforeEach` guard reads the
  session status (`restoring | authenticated | anonymous`), never the stored token: it waits
  while `restoring` and redirects only a settled `anonymous` session to `sign-in`, keeping
  the requested URL in `?redirect=`. The status store arrives with FEAT-02; until then the
  guard is built and tested against the status contract.
- **Layout shells** (`src/layout/`): `public-layout.vue` (+ `public-header`,
  `public-footer`), `auth-layout.vue`, `dashboard-layout.vue` (+ `app-shell`,
  `app-header`/`dashboard-header`, `app-sidebar`, `user-nav`), `coming-soon.vue`.
- **i18n** (`src/shared/i18n/`): `createI18n` Composition mode (`legacy:false`),
  locales `en`/`ru`/`uz` from `messages/*.json`, `routing.ts` default locale;
  `locale-switch.vue` widget.
- **Theme & tokens** (`src/styles/globals.css`): OKLCH CSS variables in `:root`/`.dark`
  mapped by Tailwind v4 `@theme inline` to utilities (`bg-background`,
  `text-foreground`, …); `--radius`, sidebar + chart tokens, font tokens.
- **Shared kit**: `shared/components/ui/*` (shadcn-vue / reka-ui primitives),
  `shared/components/widgets/*` (icons, pager, theme-toggle, sticky-header),
  `shared/hooks/*` (use-toast, use-pagination, use-permission, use-cookie,
  use-click-outside, use-mounted), `shared/libs/{store,utils,validators}.ts`.
- **Env**: `.env.example` documents `VITE_API_URL`; real values in gitignored
  `.env.local`; the `/api/v1` prefix is added by the client, not the env.
- **Build / Docker**: `pnpm build` (`vue-tsc -b && vite build` → `dist/`) is the
  typecheck+build gate; root `Dockerfile` builds static assets served by
  `nginx:1.27-alpine` with SPA fallback (`nginx.conf`); compose files under
  `docker/compose/`.
- **Test harness**: Vitest + Vue Test Utils (jsdom) + Playwright config, the scripts
  `test` and `test:e2e`, and the fixed root files of `context/architecture.md` → Test
  structure (`test/main.spec.ts`, `test/app.spec.ts`, `test/setup.ts`, `test/helpers.ts`
  with mount-with-plugins, `test/e2e/` with one smoke flow). Every later feature adds its
  specs to this harness.
- Out of scope: any auth/domain logic, endpoint wiring, the wider test suite — breadth,
  e2e flows, accessibility checks and coverage (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
