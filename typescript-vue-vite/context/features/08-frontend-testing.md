# Feature 08 — Frontend Testing & Quality Gates

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07, FEAT-09 (every surface that gets tested)
- App: `typescript-vue-vite`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

On top of the harness FEAT-01 wires (Vitest + Vue Test Utils, Playwright, config, fixed
root test files), add axe and coverage and cover the SPA: unit/component tests for forms, queries,
stores, the API client, and feature components; Playwright e2e for the critical
flows; and automated a11y checks — all wired into runnable scripts and CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] `@axe-core/playwright` and coverage are added to the FEAT-01 harness (Vitest + Vue Test Utils, Playwright); specs resolve the `@` alias and share `test/setup.ts` + `test/helpers.ts` (no second setup or helper file).
- [ ] `test`, `test:coverage`, and `test:e2e` scripts run green locally.
- [ ] Coverage ≥ 80% statements on app code (`src/features`, `src/shared/libs`, stores); the coverage `include` excludes generated shadcn primitives.
- [ ] Component tests cover one representative per feature domain (identity sign-in
  + sign-up, message compose, audit log table, analytic stat-cards, payment list +
  refund, notification list + mark-read); API client (incl. single-flight `401` refresh, public-endpoint `401`, `403` keeps the session), store (status `restoring` → settled), service, and validator
  units covered; assertions use `error.code` / `error.fields`, not message text.
- [ ] Remaining forms and tables have component tests: users table, invoice list, preferences form, forgot / reset forms, query hooks.
- [ ] Playwright e2e covers sign-in happy path, guard redirect, reload of a deep link while signed in, sign-out, and theme
  persistence, sign-up → verify, forgot → reset, locale switch, and one flow per feature
  domain, with mocked network.
- [ ] axe reports zero serious/critical violations on the landing, auth and dashboard pages.
- [ ] CI workflow runs lint + build (typecheck) + test + e2e on push/PR.
- [ ] Tokens-only (tests add no styling); lint (0 errors), typecheck, build, unit,
  and e2e all pass locally.
- Out of scope: visual-regression snapshots and load testing.

## Contract

### Consumed API

- None live — the API client is mocked in unit/component tests and route-intercepted
  in e2e (envelope shape per `shared/libs/api.ts`).

### UI / components used

- All feature pages/components as test subjects; no new UI.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
