# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the **SvelteKit web client** of the backend monolith API; keep it locked.

## Stack

| Layer          | Technology                                                       | Role |
| -------------- | ---------------------------------------------------------------- | ---- |
| Runtime        | Node.js ≥ 22 via `@sveltejs/adapter-node`                        | server runtime |
| Language       | TypeScript 5 — strict, `moduleResolution: bundler`               | all source |
| Framework      | SvelteKit 2 + Svelte 5 (**runes only**: `$state`, `$derived`, `$effect`, `$props`) | web app |
| Routing        | file routes under `src/routes/` with groups `(public)` / `(auth)` / `(protected)` | pages |
| Rendering      | SSR + prerender for `(public)`; `(protected)` and `(auth)` render client-side (`ssr = false`) because tokens live in the browser | rendering |
| i18n           | Paraglide JS (`@inlang/paraglide-js`), locales `en`/`ru`/`uz`, URL-prefixed via `reroute` in `hooks.ts` | localization |
| Data fetching  | TanStack Query for Svelte (`@tanstack/svelte-query`)             | server-state cache |
| HTTP client    | typed `fetch` wrapper (`$lib/shared/libs/api.ts`) over the response envelope | API access |
| Client state   | rune stores: classes with `$state` fields in `*.svelte.ts` modules | local/global UI state |
| Validation     | Zod 4 (`$lib/shared/libs/validators.ts` + feature `validators/`) | form/input validation |
| Styling        | Tailwind CSS v4 (`@tailwindcss/vite`), tokens as CSS vars (oklch) in `src/app.css` | styling |
| UI primitives  | shadcn-svelte on `bits-ui` (`$lib/shared/components/ui/`)        | component library |
| Theming        | `mode-watcher` (light/dark via `.dark` class)                    | color mode |
| Icons / charts | `@lucide/svelte`, `layerchart` (shadcn-svelte charts)            | iconography, charts |
| Utilities      | `clsx` + `tailwind-merge` (`cn`), `tailwind-variants`, `date-fns` | helpers |
| Toasts         | `svelte-sonner`                                                  | notifications |
| Realtime       | **TBD — decided at `/setup`.** Options: native `WebSocket` (JWT in the handshake), `socket.io-client` (only if the backend speaks Socket.IO), polling with TanStack Query `refetchInterval` (no dependency). Recommended: polling until the backend's realtime contract is written into `context/api-context.md`, then the client that matches it | live notification count (FEAT-06) |
| Testing        | Vitest + `@testing-library/svelte` (jsdom), Playwright + `@axe-core/playwright` | tests |
| Quality        | ESLint 9 + `eslint-plugin-svelte`, Prettier + `prettier-plugin-svelte`, `svelte-check` | lint / format / types |
| Build          | `vite build` → `build/` (Node server); Docker multi-stage → `node:22-alpine` | compile / package |

Package manager: **pnpm** (single `pnpm-lock.yaml`; CI uses pnpm; do not introduce a second lockfile).
New integrations are added with `pnpm dlx sv add <name>` where an official add-on exists.

## Commands

| Action | Command |
| --- | --- |
| Dev server | `pnpm dev` |
| Typecheck | `pnpm check` (`svelte-kit sync && svelte-check --tsconfig ./tsconfig.json`) |
| Lint | `pnpm lint` (`eslint .`) |
| Format check | `pnpm format:check` (`prettier --check .`) |
| Build (native gate) | `pnpm build` (`vite build`) |
| Preview prod build | `pnpm preview` |
| Unit/component tests | `pnpm test` (`vitest run`) |
| E2E | `pnpm test:e2e` (Playwright against `pnpm build && pnpm preview`) |
| Compile messages | `pnpm paraglide` (also runs in `dev`/`build` via the Vite plugin) |
| Add shadcn-svelte component | `pnpm dlx shadcn-svelte@latest add <name>` |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

SvelteKit alias `$lib` → `src/lib`. Use it — no deep `../../..` chains outside a feature's
own internal imports.

```
messages/                         ← Paraglide source: en.json, ru.json, uz.json
src/
├── app.html                      ← html shell (%paraglide.lang% on <html>)
├── app.css                       ← Tailwind v4 @theme + token definitions (single source)
├── app.d.ts                      ← App namespace types
├── hooks.ts                      ← reroute: strips the locale prefix (Paraglide)
├── hooks.server.ts               ← paraglide middleware + security headers
├── routes/                       ← thin route entry points only
│   ├── +layout.svelte            ← providers: QueryClientProvider, ModeWatcher, Toaster
│   ├── +error.svelte             ← localized error / not-found page
│   ├── (public)/                 ← landing + marketing layout (SSR, prerender)
│   ├── (auth)/                   ← sign-in/up, forgot/reset, 2FA, verify-email + layout (ssr = false)
│   └── (protected)/              ← +layout.ts guard (ssr = false), dashboard, users, messages, …
└── lib/
    ├── features/<name>/          ← one slice per domain (see Feature shape)
    ├── layout/                   ← app shell: Sidebar, Header, Footer, DashboardShell
    ├── paraglide/                ← generated by Paraglide (never edit)
    └── shared/
        ├── components/
        │   ├── ui/               ← shadcn-svelte primitives (generated: button/, card/, dialog/, …)
        │   └── widgets/          ← composed shared widgets (LocaleSwitch, ThemeToggle, Pager, Icon)
        ├── runes/                ← reusable rune helpers (usePagination.svelte.ts, usePermission.svelte.ts)
        └── libs/                 ← api.ts (HTTP client), queryClient.ts, validators.ts, utils.ts (cn)

test/                             ← mirrors src/ (see Test structure)
Dockerfile                        ← build → node:22-alpine running build/index.js
docker/compose/                   ← docker-compose.{dev,staging,production}.yml
```

### Feature shape (every `src/lib/features/<name>/`)

```
api/          ← typed calls to /api/v1 via $lib/shared/libs/api (no fetch by hand)
services/     ← client-side logic over api/ (token persistence, multi-step flows)
queries/      ← TanStack Query factories (createQuery/createMutation options) + query keys
stores/       ← rune stores (*.svelte.ts) for this slice's UI/session state
validators/   ← Zod schemas, one per input surface
types/        ← TS types/DTOs for this slice (mirror backend shapes)
components/   ← presentational + form components (PascalCase.svelte)
pages/        ← page-level compositions rendered by src/routes files (<Name>Page.svelte)
utils/        ← slice-local helpers (optional)
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── main.spec.ts               ← bootstrap: root +layout.svelte provider stack
├── app.spec.ts                ← app shell: locale reroute (hooks.ts), route-group guards
├── setup.ts                   ← self-contained test env (Vitest setup file)
├── helpers.ts                 ← renderWithProviders, fixtures, mocks (no assertions)
├── lib/
│   ├── features/<name>/       ← mirrors the slice: api/, queries/, stores/, validators/, components/, …
│   ├── layout/
│   └── shared/                ← mirrors src/lib/shared: components/, runes/, libs/
└── e2e/                       ← <flow>.e2e-spec.ts (Playwright)
```

Source → spec mapping (`src/` is dropped, `lib/` is kept):

```
src/routes/+layout.svelte                             → test/main.spec.ts (provider stack)
src/hooks.ts + src/routes/(protected)/+layout.ts      → test/app.spec.ts
src/lib/features/identity/validators/signIn.ts        → test/lib/features/identity/validators/signIn.spec.ts
src/lib/features/identity/components/SignInForm.svelte → test/lib/features/identity/components/SignInForm.spec.ts
src/lib/shared/runes/usePermission.svelte.ts          → test/lib/shared/runes/usePermission.spec.ts
```

1. **One location only.** Every test file lives under `test/` at the project root — never next
   to a source file, never inside `src/`, never in a second test folder.
2. **Fixed root files — nothing else at the root.** `main.spec.ts` covers bootstrap only: the
   root `+layout.svelte` provider stack (query client, mode-watcher, toaster). `app.spec.ts`
   covers the app shell only: locale reroute and the `(protected)` guard. `setup.ts` makes the
   suite self-contained: jest-dom matchers, global mocks (fetch/API client, storage,
   `matchMedia`, `$app/navigation`, `$app/state`), test env values — no developer `.env`.
   `helpers.ts` holds `renderWithProviders`, fixtures and mocks — no assertions. Besides
   these four, the root holds only mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same
   folder names, same file stem, plus `.spec.ts` (component specs too: `SignInForm.spec.ts`).
   `*.test.*` is not used.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in
   the same change.
5. **No catch-all spec.** Logic shared across the app is tested at the mirrored path of the
   file that owns it.
6. **Specs import only source code (`$lib/...`) and the helpers file** — never another spec.
7. **End-to-end tests** live only in `test/e2e/` (Playwright), named `<flow>.e2e-spec.ts`; the
   e2e folder may hold one `helpers.ts` (route mocks, fixtures).
8. **Runner config follows the folder.** `vite.config.ts` `test`: `include: ['test/**/*.spec.ts']`,
   `exclude: ['test/e2e/**']`, `setupFiles: ['test/setup.ts']`, `environment: 'jsdom'`,
   `resolve.conditions: ['browser']`; coverage measures `src/`. Playwright `testDir: ./test/e2e`.
   If the config disagrees with this section, fix the config in the same change.
9. **Same tree in every template.** The root file names (`main`, `app`, `setup`, `helpers`,
   `e2e/`) are identical across all stacks.
10. **Legacy layout is drift, not precedent.** Specs beside source (`*.spec.ts` in `src/`) or
    `*.test.*` files are drift: new tests follow this section; moving the old ones is its own
    change — surface it to the developer.

## Boundary rules (HARD)

1. **Routes are thin** — `src/routes/**/+page.svelte` renders a feature `pages/` component;
   `+page.ts` / `+layout.ts` only set options (`ssr`, `prerender`) or guard. No section markup
   or data logic inline in route files.
2. **Pages orchestrate, components render** — a feature `pages/` composes `components/`; it
   never inlines section markup.
3. **No business logic in components** — components render `$props()` and state; fetching and
   logic live in `queries/`, `services/`, and `stores/`.
4. **All HTTP goes through the typed client** (`$lib/shared/libs/api.ts`) inside a feature's
   `api/` folder. No bare `fetch` in components or pages.
5. **Runes only** — no legacy `export let`, `$:` reactive statements, `writable()` stores or
   `on:` directives in new code; use `$props`, `$derived`, `$effect`, `onclick`.
   `$effect` is for side effects only (never to derive state).
6. **Tokens only for styling** — every visual value resolves to a token from
   `context/ui-context.md` (CSS vars in `src/app.css`). No hardcoded hex/px/spacing.
7. **Never mutate props** — props are read-only; state changes go through the owning store.
8. **Cross-feature reuse goes through `shared/`** — features do not import each other's
   internals; lift shared concerns into `$lib/shared`.
9. **No secrets on the client** — only `PUBLIC_*` env (`$env/static/public`) is used in
   browser code; `$env/*/private` only in `*.server.ts`.

## Cross-cutting invariants

- **Response envelope** is the only shape the client trusts: success `{ success, data, meta? }`,
  error `{ success, error: { code, message, fields? } }`. The client unwraps `data` and throws
  a typed `ApiError(status, code, message, fields)` on failure.
- **Auth**: JWT bearer; access token in memory (auth store) + persisted to `localStorage`;
  refresh token persisted for re-auth. 2FA challenge stashed in `sessionStorage` across the
  sign-in → two-factor hop. Because tokens are browser-only, `(auth)` and `(protected)` set
  `export const ssr = false`.
- **Session status**: the identity auth store (`authStore.svelte.ts`) holds
  `status: 'restoring' | 'authenticated' | 'anonymous'`. It starts as `restoring`; the session
  restore runs once in the browser (stored tokens, refreshed once if needed) and settles it
  to `authenticated` or `anonymous`. The store exposes that restore as one shared promise.
  Sign-in sets `authenticated`; sign-out and a failed refresh set `anonymous`.
- **Route guards**: `(protected)/+layout.ts` (`ssr = false`) awaits the session restore in
  `load` and decides only on a settled status — it never reads a token or flag that is still
  being filled. `anonymous` → `redirect(307, localizeHref('/sign-in'))` with the requested URL
  kept (`?redirect=`) and restored after sign-in; `(auth)/+layout.ts` sends an `authenticated`
  user to the dashboard the same way. While the restore is pending the user sees the loading
  placeholder of the shell in `src/app.html`, never a flash of sign-in. The server never
  guards these groups — it cannot see the tokens.
- **401 → refresh (single-flight)**: only the typed client refreshes. A `401` from a protected
  endpoint starts `POST /auth/refresh` as one shared in-flight promise — parallel `401`s wait
  for the same refresh — and the request is retried once with the new token. A request whose
  `401` arrives after a refresh has already finished (it was sent with the old token) retries
  with the current token; it does not refresh again. A `401` from a public auth endpoint
  (`/auth/sign-in`, `/auth/sign-up`, `/auth/refresh`, `/2fa/verify`, forgot / reset password,
  verify-email) never triggers a refresh: it is a typed `ApiError` shown inline as a
  credentials error. Only a `401` whose refresh fails clears the session (tokens, auth store,
  query cache) and routes to sign-in. The refresh call and the session-lost callback are
  registered with the client by the identity `authService.ts` — `shared/` never imports a
  feature.
- **403 is not a sign-out**: a `403` is a typed forbidden `ApiError` rendered in place (the
  forbidden state of the screen); the session stays. A non-admin who opens an admin screen
  sees the forbidden state, not sign-in.
- **i18n**: every user-facing string comes from Paraglide messages (`m.key()`); URLs are
  locale-prefixed; links use `localizeHref`.
- **Query keys**: each feature owns a key factory; mutations invalidate by key.

## Decisions log

Locked decisions agents must not re-litigate.

- **SvelteKit + feature slices** — routing in `src/routes/`, all real code in
  `src/lib/features/<name>/` by layer; route files stay thin.
- **Svelte 5 runes only** — no legacy reactivity or Svelte 4 stores in new code.
- **TanStack Query for server state, rune stores for client state** — never keep server data
  in a rune store.
- **Client-held JWT, SSR only for public pages** — same auth model as the other web templates;
  a BFF/cookie session is a developer decision, not a default.
- **Paraglide for i18n** — compiled, typed messages; no runtime i18n library.
- **Tailwind v4 tokens + shadcn-svelte** — the design system in `context/ui-context.md` is the
  single source of visual truth; no second component library.
