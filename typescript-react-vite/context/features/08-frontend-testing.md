# Feature 08 — Frontend Testing & QA

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07, FEAT-09
- App: `typescript-react-vite`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

The full test suite for the SPA, on top of the harness FEAT-01 wires (runners, config,
fixed root test files): breadth of Vitest + React Testing Library component/unit tests
(with a mocked API client and mocked query hooks), Playwright for critical e2e user flows
against a `vite preview` build with intercepted backend responses, automated a11y
assertions, and coverage — wired to pnpm scripts and CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Test layout matches `context/architecture.md` → Test structure: every spec sits at its mirrored path with the stack suffix; nothing test-related lives under the source root; runner config (globs, setup file, e2e dir, coverage root) points at the test folder.
- [ ] `@axe-core/playwright` is added to the FEAT-01 harness, and the `test:watch`,
      `test:coverage` and `test:e2e:ui` scripts run next to `test` / `test:e2e`; every spec
      uses `renderWithProviders` from `test/helpers.tsx` (no second helper or setup file).
- [ ] `shared/libs/api.ts` is unit-tested (envelope unwrap, typed `ApiError`, 204, `meta`,
      single-flight `401` refresh, public-endpoint `401`, `403` keeps the session) and
      `authService` is tested (persist/clear, refresh, pending-2FA, status `restoring` →
      settled).
- [ ] At least one component test per feature domain runs green against mocked query hooks / client.
- [ ] Playwright covers sign-in → dashboard, route-guard redirect, reload of a deep link
      while signed in, sign-out, locale + theme persistence, with the backend mocked via `page.route`; axe passes on the landing page.
- [ ] Component tests assert on `error.code` / `ApiError.fields`, never localized message text.
- [ ] ≥80% coverage threshold enforced and measured.
- [ ] `usePagination` / `usePermission` unit tests, per-feature read-flow e2e, axe on
      sign-in / dashboard / settings, and CI wiring.

## Contract

### Consumed API

- None live. Component tests mock query hooks + `shared/libs/api.ts`; e2e intercepts the
  `{ success, data, meta? }` envelope via Playwright `page.route`.

### UI / components used

- Test utilities in `test/helpers.tsx` (`renderWithProviders` wrapping i18n / Query / router)
  and `test/setup.ts`; e2e helpers in `test/e2e/helpers.ts`; the feature components and
  pages as units under test.

## Notes

### Test layout (HARD)

All tests in this feature follow `context/architecture.md` → **Test structure**: `test/` — `main.spec.ts(x)`, `app.spec.ts(x)`, `setup.ts`, `helpers.ts(x)`, folders mirroring `src/` (`*.spec.ts(x)`), `e2e/` (`*.e2e-spec.ts`, own `helpers.ts` allowed).

### Build breakdown

- [ ] Add `@axe-core/playwright` and the `test:watch` / `test:coverage` / `test:e2e:ui` scripts
      (Vitest, Testing Library, Playwright, `test/setup.ts` and `test/helpers.tsx` come from FEAT-01).
- [ ] Unit-test `shared/libs/api.ts` (envelope, `ApiError`, 204, `meta`, `401` / `403` rules) and `authService`.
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
