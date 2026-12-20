# Feature 08 — Frontend Testing & Quality Gates

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07, FEAT-09
- App: `typescript-nextjs`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

A trustworthy quality gate on top of the harness FEAT-01 wires (runners, config, fixed
root test files): breadth of component/unit tests across the feature slices and shared
libs, Playwright e2e for the critical user journeys, automated a11y checks, coverage, and
the lint/format/build gates — runnable locally and in CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] `pnpm test` runs the whole component/unit suite (Vitest + Testing Library) green;
      coverage of `src/` is reported via a `test:coverage` script.
- [ ] Typed client (envelope, single-flight `401` refresh, public-endpoint `401`, `403`
      keeps the session), validators, auth service (token persist + 2FA hop), and the auth
      store status (`restoring` → settled) are unit-tested.
- [ ] Representative feature forms/tables have component tests (one+ per domain)
      covering empty/error/success and pending states.
- [ ] `pnpm test:e2e` (Playwright) runs the critical flows green (sign-in → dashboard,
      guard redirect, reload of a deep link while signed in, sign-out, locale switch).
- [ ] Automated a11y checks (`@axe-core/playwright`) pass on the public landing.
- [ ] Tokens-only styling, lint, build, and tests pass.

## Contract

### Consumed API

- No new endpoints — tests exercise the same envelope contract via mocks/fixtures
  (Vitest mocks the query hooks; Playwright mocks `**/api/v1/**` with `page.route`).
  Assertions branch on `error.code`, never on i18n-localized message text.

### UI / components used

- Tests target the feature `components/`, `services/`, `validators/`, and
  `shared/libs/*` — they add no product UI.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

### Scope

- **Harness (from FEAT-01, not rebuilt here):** Vitest + Testing Library (jsdom) and
  Playwright config, `test` / `test:e2e` scripts, `test/setup.ts`, `test/helpers.tsx`,
  `test/main.spec.tsx`, `test/app.spec.tsx`. This feature adds the `test:watch` and
  `test:coverage` scripts.
- **Component / unit breadth:** typed client, validators, auth service (token
  persist + 2FA hop), store, and representative feature forms/tables — each spec at its
  mirrored path.
- **E2E (Playwright):** specs in `test/e2e/<flow>.e2e-spec.ts`. Critical flows: sign-in →
  dashboard, route-guard redirect, sign-out, locale switch. Backend mocked via
  `page.route` envelopes.
- **Accessibility:** `@axe-core/playwright` checks on the public landing.
- **Gates:** lint (`eslint`), format check (`prettier --check`), and `next build`
  stay green; coverage surfaced via `test:coverage`.
- **Out of scope:** backend test suite; visual-regression snapshots.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
