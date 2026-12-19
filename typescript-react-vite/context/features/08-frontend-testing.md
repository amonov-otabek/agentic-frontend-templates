# Feature 08 — Frontend Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07, FEAT-09
- App: `typescript-react-vite`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

A working test suite for the SPA: Vitest + React Testing Library for component/unit tests
(with a mocked API client and mocked query hooks), Playwright for critical e2e user flows
against a `vite preview` build with intercepted backend responses, and automated a11y
assertions — wired to pnpm scripts.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] Vitest (jsdom) + Testing Library + Playwright + axe are installed and configured;
      `test`, `test:watch`, `test:coverage`, `test:e2e`, `test:e2e:ui` scripts run.
- [ ] `renderWithProviders` (i18n + Query + router) and `src/test/setup.ts` exist and back the suite.
- [ ] `shared/libs/api.ts` is unit-tested (envelope unwrap, typed `ApiError`, 204, `meta`)
      and `auth.service` is tested (persist/clear, refresh, pending-2FA).
- [ ] At least one component test per feature domain runs green against mocked query hooks / client.
- [ ] Playwright covers sign-in → dashboard, route-guard redirect, sign-out, locale + theme
      persistence, with the backend mocked via `page.route`; axe passes on the landing page.
- [ ] Component tests assert on `error.code` / `ApiError.fields`, never localized message text.
- [ ] ≥80% coverage threshold enforced and measured.
- [ ] `usePagination` / `usePermission` unit tests, per-feature read-flow e2e, axe on
      sign-in / dashboard / settings, and CI wiring.

## Contract

### Consumed API

- None live. Component tests mock query hooks + `shared/libs/api.ts`; e2e intercepts the
  `{ success, data, meta? }` envelope via Playwright `page.route`.

### UI / components used

- Test utilities under `src/test/*` (`renderWithProviders` wrapping i18n / Query / router);
  e2e helpers under `e2e/helpers/*`; existing feature components and pages as units under
  test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

### Build breakdown (from the original spec)

- [ ] Install + configure Vitest, Testing Library, Playwright, axe; add test scripts.
- [ ] `renderWithProviders` helper (i18n + Query + router) and `src/test/setup.ts`.
- [ ] Unit-test `shared/libs/api.ts` (envelope, `ApiError`, 204, `meta`) and `auth.service`.
- [ ] At least one component test per feature (identity, analytic, audit, payment,
      notification, message) against mocked hooks/client.
- [ ] Playwright: sign-in → dashboard, unauthenticated route-guard redirect, sign-out,
      locale switch, theme toggle (backend mocked via `page.route`).
- [ ] Axe on the public landing page (no serious/critical violations).
- [ ] Enforce ≥80% coverage threshold and measure it.
- [ ] Unit tests for `usePagination` / `usePermission`.
- [ ] Per-feature read-flow e2e + axe on sign-in / dashboard / settings.
- [ ] Wire tests + coverage + e2e into CI alongside the build gate.

## Implementation home

Per `context/architecture.md` § Folder structure; specs at the mirrored path in `test/`
(§ Test structure).

## Check log

<!-- Written by /review. Leave empty. -->
