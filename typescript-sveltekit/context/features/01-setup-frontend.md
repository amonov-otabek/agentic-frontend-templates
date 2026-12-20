# Feature 01 — Frontend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

Stand up the SvelteKit foundation so the team can write feature code: strict TypeScript, Svelte 5 runes, the provider stack (TanStack Query, mode-watcher, toaster), Paraglide i18n with locale-prefixed URLs, the typed envelope API client, token-based theming, route groups with a guard, and a Node build in Docker.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `pnpm create` scaffold with TypeScript, ESLint, Prettier, Vitest, Playwright, Tailwind v4 and Paraglide add-ons; `pnpm dev` serves `/` which redirects to `/en`; `pnpm build` produces `build/`.
- [ ] Typed client (`$lib/shared/libs/api.ts`) unwraps the envelope, returns `{ data, meta }` for paginated calls, throws `ApiError(status, code, message, fields)`, resolves 204 to `undefined`; base URL from `PUBLIC_API_URL`.
- [ ] Bearer header attached from the in-memory auth store; a 401 from a protected endpoint triggers one single-flight refresh (parallel 401s refresh once) and one retry; a 401 from a public auth endpoint and every 403 come back as a typed `ApiError` with no refresh; only a failed refresh signs the user out (`context/architecture.md` → Cross-cutting invariants).
- [ ] Paraglide locales `en`/`ru`/`uz` resolve with URL prefixes via `reroute`; `<html lang>` follows the locale; `LocaleSwitch` changes it instantly.
- [ ] Light/dark via `mode-watcher` (`.dark` class, persisted, default light per `context/ui-context.md` → Theme); every visual value resolves to tokens in `src/app.css`.
- [ ] Route groups `(public)` (SSR/prerender) / `(auth)` / `(protected)` (`ssr = false`) render with their layouts; `(protected)/+layout.ts` awaits the session restore and redirects only a settled `anonymous` session to sign-in (requested URL kept) — never while the status is `restoring`.
- [ ] Root `+layout.svelte` composes QueryClientProvider → ModeWatcher → Toaster; `+error.svelte` shows a localized error page.
- [ ] `.env.example` holds only `PUBLIC_API_URL`; `.env` gitignored; no secrets in client code.
- [ ] `Dockerfile` builds with pnpm and runs `node build` on `node:22-alpine`.
- [ ] The `test/` harness exists (`main.spec.ts`, `app.spec.ts`, `setup.ts`, `helpers.ts`, Vitest + Playwright config per Test structure) and `pnpm test` passes on a clean checkout.
- [ ] Tokens-only styling, a11y (`svelte-check` clean), `pnpm lint`, `pnpm check`, `pnpm build`, and `pnpm test` pass; design lint has zero errors.

## Contract

### Consumed API

The backend endpoints named in the capabilities above; every one is added to the
consumed-endpoints registry in `context/api-context.md` when first called.

## Notes

None.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
