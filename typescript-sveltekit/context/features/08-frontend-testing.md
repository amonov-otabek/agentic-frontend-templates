# Feature 08 — Frontend Testing & Quality Gates

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01 … FEAT-07, FEAT-09
- App: `typescript-sveltekit`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

A working test suite: Vitest + Testing Library for units and components, Playwright for critical flows against the production build, automated a11y checks, all wired into scripts and CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly; no spec under `src/`, no `*.test.*` files.
- [ ] `pnpm test` runs the unit/component suite green with no `.env`; coverage measured (target ≥ 80% on `src/lib/features`).
- [ ] Typed client, validators, auth service (token persistence + 2FA hop) and rune stores have unit specs.
- [ ] At least one component spec per feature domain (forms and tables), asserting on roles/text and `error.code`.
- [ ] Playwright covers sign-in → dashboard, guard redirect, sign-out, locale switch and theme persistence with the API mocked via `page.route`.
- [ ] `@axe-core/playwright` reports zero serious/critical violations on the landing, sign-in and dashboard pages.
- [ ] CI runs lint, check, build, test and e2e on every push.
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
