# Feature 01 — Frontend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none
- App: `typescript-nextjs`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

A production-grade Next.js 16 (App Router) + React 19 + TypeScript foundation that
boots clean, talks to the backend monolith through one typed envelope client, is
localized (`en`/`ru`/`uz`), themed via Tailwind v4 tokens with light/dark, and
guards its `(protected)` routes — so feature slices can be built on a hardened base.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] App boots: `/` redirects to a locale-prefixed route (`/en`), which returns 200.
- [ ] Typed client unwraps the envelope, returns `{ data, meta }` for paginated
      lists, throws `ApiError` (with `code`/`fields`) on failure, and `204` → `undefined`.
- [ ] Bearer header attached from in-memory token via `setAccessToken`; requests send
      `credentials: 'include'`; base URL read from `NEXT_PUBLIC_API_URL` (slash stripped).
      A `401` runs the registered refresh once (single-flight) and retries; a `401` from a
      public auth endpoint and every `403` come back as a typed `ApiError` with no refresh and
      no sign-out (`context/architecture.md` → Cross-cutting invariants).
- [ ] All three locales (`en`/`ru`/`uz`) resolve with `localePrefix: 'always'`; locale
      switch + message catalogs work; user-facing strings go through `next-intl`.
- [ ] Light/dark theme toggles via `next-themes`; all visual values resolve to tokens
      from `globals.css` (no hardcoded hex/px).
- [ ] Route groups `(auth)`/`(protected)`/`(public)` render with their layouts; the
      `(protected)` guard shows the loading state while the session is `restoring` and
      redirects only a settled `anonymous` session to `(auth)` sign-in (requested URL kept).
- [ ] Providers compose i18n → theme → query around the app.
- [ ] `.env.example` holds only the API URL; `.env.local` gitignored; no secrets committed.
- [ ] Test harness wired: Vitest + Testing Library (jsdom) and Playwright are installed and
      configured per `context/architecture.md` → Test structure (rule 8); the fixed root files
      `test/main.spec.tsx`, `test/app.spec.tsx`, `test/setup.ts`, `test/helpers.tsx` and
      `test/e2e/` exist; `pnpm test` collects and passes on a clean checkout with no `.env`,
      and `pnpm test:e2e` runs one smoke flow.
- [ ] Tokens-only styling, a11y, lint, typecheck, build, and tests pass.

## Contract

### Consumed API

- Envelope only: success `{ success, data, meta? }`, error
  `{ success, error: { code, message, fields? } }`; `meta: { page, limit, total, totalPages }`
  on lists. No specific endpoints are called by this feature — it ships the client
  that every feature's `api/` folder uses (base `${NEXT_PUBLIC_API_URL}/api/v1`).

### UI / components used

- `src/styles/globals.css` (token source); `shared/components/provider/*`
  (query/theme/i18n providers); `shared/components/widgets/{LocaleSwitch,ThemeToggle,Icons,StickyHeader,Pager}.tsx`;
  `shared/components/ui/*` (shadcn-on-`@base-ui/react` primitives — button, card,
  input, etc.); `src/layout/DashboardLayout.tsx` + chrome (`AppSidebar.tsx`,
  `DashboardHeader.tsx`, `UserNav.tsx`); `shared/libs/{api,store,validators,utils}.ts`;
  `shared/hooks/*` (`usePermission`, `usePagination`, `use-mobile`, `use-toast`, …).

## Notes

### Scope

- **Stack (locked):** Next.js 16 App Router + React 19, TypeScript 5 strict
  (`moduleResolution: bundler`, `@/*` → `src/*`), Tailwind CSS v4 (`@theme inline`
  in `src/styles/globals.css`), `@base-ui/react` shadcn-style primitives, TanStack
  Query 5, Zustand 5, Zod 4, `next-intl`, `next-themes`, `lucide-react`, `recharts`,
  `sonner`, `clsx`+`tailwind-merge`, `date-fns`, `class-variance-authority`. Package
  manager **pnpm** (single `pnpm-lock.yaml`; CI uses pnpm). Build target: standalone Node server
  (`output: 'standalone'`).
- **Env:** `NEXT_PUBLIC_API_URL` (backend base, default `http://localhost:3000`,
  trailing slash stripped) consumed by `shared/libs/api.ts`. Secrets live only in
  gitignored `.env.local`; `.env.example` is the sanitized reference.
- **Typed API client** (`src/shared/libs/api.ts`): one `fetch` wrapper over the
  response envelope — unwraps `data`, returns `{ data, meta }` for paginated lists
  via `getPaginated`, throws a typed `ApiError(status, code, message, fields)` on
  failure, `204` → `data: undefined`. Attaches `Authorization: Bearer <token>` from
  an in-memory token (`setAccessToken`/`getAccessToken`) and sends
  `credentials: 'include'`. The client also owns the `401` → single-flight refresh →
  retry-once flow and the typed `403` (rules in `context/architecture.md` → Cross-cutting
  invariants); the refresh call and the session-lost callback are registered by the
  identity service in FEAT-02, so this feature ships the flow with a registration hook and
  tests it with a fake refresh.
- **i18n:** `next-intl` routing (`src/shared/i18n/routing.ts`) — locales
  `['en','ru','uz']`, `defaultLocale: 'en'`, `localePrefix: 'always'`; `navigation.ts`
  (locale-aware `Link`/`redirect`), `request.ts`, message catalogs
  `messages/{en,ru,uz}.json`; middleware `src/proxy.ts` for locale routing.
- **Theme/tokens:** Tailwind v4 `@theme inline` token set (oklch CSS vars, light
  `:root` + `.dark` overrides) in `src/styles/globals.css`; `next-themes`
  `ThemeProvider` (`attribute="class"`, `defaultTheme="light"` per `context/ui-context.md` →
  Theme); `ThemeToggle` + `LocaleSwitch` widgets.
- **App Router shell + route groups:** `src/app/layout.tsx` (root html),
  `src/app/[locale]/layout.tsx` (locale provider wrapper), route groups
  `(auth)`, `(protected)`, `(public)` each with their own `layout.tsx`; the
  `(protected)` layout renders the dashboard shell (`src/layout/DashboardLayout.tsx`).
- **Auth guard:** the `(protected)` layout is a client-side guard on the session status
  (`restoring | authenticated | anonymous`): loading state while `restoring`, redirect to the
  `(auth)` sign-in route only on a settled `anonymous` (requested URL kept in `?redirect=`).
  It never reads the persisted token directly. The status store and `loadSession()` arrive
  with FEAT-02; until then the guard is built and tested against the status contract.
- **Test harness:** Vitest + Testing Library (jsdom) + Playwright config, the scripts `test`
  and `test:e2e`, and the fixed root files of `context/architecture.md` → Test structure
  (`test/main.spec.tsx`, `test/app.spec.tsx`, `test/setup.ts`, `test/helpers.tsx`,
  `test/e2e/` with one smoke flow). Every later feature adds its specs to this harness.
- **Providers:** `src/shared/components/provider/Providers.tsx` composing
  `I18nProvider` → `ThemeProvider` → `QueryProvider`.
- **Out of scope:** auth/identity logic & pages (FEAT-02), any domain feature
  (FEAT-03…07), the marketing landing content (FEAT-09), the wider test suite — breadth,
  e2e flows, accessibility checks and coverage (FEAT-08).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
