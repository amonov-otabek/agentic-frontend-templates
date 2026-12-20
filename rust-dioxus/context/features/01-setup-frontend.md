# Feature 01 — Frontend Setup & Scaffold

- Feature ID: FEAT-01
- Status: todo
- Depends on: none (the foundation)
- App: `rust-dioxus`
- Prototype: pending

> Build it with "build FEAT-01"; `/review 01` records what works.

## Goal

Stand up the Dioxus foundation: pinned toolchain and Dioxus version, the `dx` workflow, fullstack rendering with a route table and layouts, the typed envelope API client, token-based theming, i18n, a protected-route guard, and a Docker build.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] `dx new`-style project with `web` and `server` features; toolchain, `wasm32-unknown-unknown` target and the Dioxus version are pinned; `dx serve --platform web` serves `/`, which redirects to `/en`.
- [ ] `src/shared/api.rs` unwraps the envelope, returns `(Vec<T>, ApiMeta)` for paginated calls and `Err(ApiError { status, code, message, fields })` on failure, resolves 204 to `()`; base URL from public config.
- [ ] Bearer header attached from the auth context; a 401 from a protected endpoint triggers one single-flight refresh (parallel 401s refresh once) and one retry; a 401 from a public auth endpoint and every 403 come back as an `ApiError` with no refresh; only a failed refresh signs the user out (`context/architecture.md` → Cross-cutting invariants).
- [ ] `src/routes.rs` defines the Routable enum with public, auth and protected layouts; the protected layout renders the loading state while the session is `Restoring` and redirects only a settled `Anonymous` session to sign-in and back after.
- [ ] Fluent locales `en`/`ru`/`uz` resolve with URL prefixes; `LocaleSwitch` changes it without a reload; the document language follows the locale.
- [ ] Light/dark via the theme context (`.dark` class, persisted, default light per `context/ui-context.md` → Theme); every visual value resolves to tokens in `assets/app.css`.
- [ ] Public pages are server-rendered and hydrate without a mismatch warning; signed-in pages render in the browser.
- [ ] The first UI primitives (`button`, `input`, `label`, `card`) wrap `dioxus-primitives` in `shared/components/ui/`.
- [ ] `Dockerfile` builds the bundle and runs the server binary; the gzipped wasm size is printed by the build.
- [ ] The `test/` harness exists (`main_spec.rs`, `app_spec.rs`, `setup.rs`, `helpers.rs`, `[[test]] spec`, Playwright config) and `cargo test --test spec` passes on a clean checkout.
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
