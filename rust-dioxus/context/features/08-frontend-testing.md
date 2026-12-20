# Feature 08 — Frontend Testing & Quality Gates

- Feature ID: FEAT-08
- Status: todo
- Depends on: FEAT-01, FEAT-02, FEAT-03, FEAT-04, FEAT-05, FEAT-06, FEAT-07, FEAT-09
- App: `rust-dioxus`
- Prototype: not needed (no screens — test suite)

> Build it with "build FEAT-08"; `/review 08` records what works.

## Goal

The full test suite on top of the harness FEAT-01 wires (the `spec` target, Playwright config, fixed root test files): breadth of Rust specs for logic and components, Playwright for critical flows against the release bundle, automated a11y checks, wired into CI.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `test/` follows `context/architecture.md` → Test structure exactly; no inline `#[cfg(test)]`, no `tests/` folder.
- [ ] `cargo test --test spec` runs green with no network and no browser; coverage measured with `cargo llvm-cov` (target ≥ 80% on `src/features` and `src/shared`).
- [ ] The API client (envelope, single-flight 401 refresh, public-endpoint 401, 403 keeps the session), validators, auth state (token persistence + 2FA hop, status `Restoring` → settled) have specs.
- [ ] At least one component spec per feature domain, rendered to a string, asserting on text, roles and `error.code` handling.
- [ ] Playwright covers sign-in → dashboard, guard redirect, reload of a deep link while signed in, sign-out, locale switch and theme persistence with the API mocked via `page.route`.
- [ ] `@axe-core/playwright` reports zero serious/critical violations on the landing, sign-in and dashboard pages.
- [ ] CI runs fmt, clippy (both targets), build, spec tests and e2e on every push.
- [ ] Tokens-only styling, a11y, `cargo fmt` + `dx fmt`, clippy (`-D warnings`, both targets), `dx build --release`, and `cargo test --test spec` pass; design lint has zero errors.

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
