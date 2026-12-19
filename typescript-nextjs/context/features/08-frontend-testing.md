# Feature 08 — Frontend Testing & Quality Gates

- Feature ID: FEAT-08
- Status: todo
- Depends on: 01, 02, 03, 04, 05, 06, 07, 09
- App: `typescript-nextjs`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

A trustworthy quality gate: component/unit tests for the feature slices and shared
libs, Playwright e2e for the critical user journeys, automated a11y checks, and the
existing lint/format/build gates — runnable locally and in CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] `test` script runs the component/unit suite (Vitest + RTL) green; coverage
      reported via `test:coverage`.
- [ ] Typed client, validators, auth service (token persist + 2FA hop), and store are
      unit-tested.
- [ ] Representative feature forms/tables have component tests (one+ per domain)
      covering empty/error/success and pending states.
- [ ] Playwright `e2e` script runs the critical flows green (sign-in → dashboard,
      guard redirect, sign-out, locale switch).
- [ ] Automated a11y checks pass on the public landing.
- [ ] Tokens-only styling, lint, build, and tests pass.

## Contract

### Consumed API

- No new endpoints — tests exercise the same envelope contract via mocks/fixtures
  (Vitest mocks the query hooks; Playwright mocks `**/api/v1/**` with `page.route`).
  Assertions branch on `error.code`, never on i18n-localized message text.

### UI / components used

- Tests target existing feature `components/`, `services/`, `validators/`, and
  `shared/libs/*` — they add no product UI.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

### Scope (reference)

- **Test runner / component tests:** Vitest + RTL (jsdom) with `test`/`test:watch`/
  `test:coverage` scripts. Covers typed client, validators, auth service (token
  persist + 2FA hop), store, and representative feature forms/tables.
- **E2E (Playwright):** config + `test:e2e` script. Critical flows: sign-in →
  dashboard, route-guard redirect, sign-out, locale switch. Backend mocked via
  `page.route` envelopes.
- **Accessibility:** axe checks on the public landing in Playwright.
- **Gates:** lint (`eslint`), format check (`prettier --check`), and `next build`
  stay green; coverage surfaced via `test:coverage`.
- **Out of scope:** backend test suite; visual-regression snapshots.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
