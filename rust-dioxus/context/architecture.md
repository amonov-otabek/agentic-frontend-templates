# Architecture Context

HARD CONTRACT: file placement, stack choices, and boundary rules here are
non-negotiable for agents — the gates reject violations. This is the planned
foundation for the **Rust (Dioxus) web client** of the backend monolith API; keep it locked.

## Stack

| Layer          | Technology                                                       | Role |
| -------------- | ---------------------------------------------------------------- | ---- |
| Language       | Rust (stable, edition 2024), toolchain pinned in `rust-toolchain.toml`, target `wasm32-unknown-unknown` added | all source |
| UI framework   | **Dioxus 0.7** — `rsx!` markup, `#[component]` functions, signals | web app |
| Tooling        | the `dx` CLI (`dioxus-cli`, same minor version as the crate): serve with hot reload, build, bundle | dev server, build |
| Rendering      | Dioxus **fullstack**: server-side rendering + hydration for `(public)` pages; signed-in pages render in the browser because tokens live there | rendering |
| Routing        | `dioxus-router` — one `#[derive(Routable)]` enum in `src/routes.rs`, layouts via `#[layout]` | pages |
| State          | signals (`use_signal`, `use_memo`), context providers for app-wide state (auth, locale, theme) | local/global UI state |
| Data fetching  | `use_resource` over the typed API client; one fetch function per endpoint in a feature's `api.rs` | server-state |
| HTTP client    | `reqwest` (works on wasm) behind `src/shared/api.rs`, which unwraps the response envelope | API access |
| Types          | `serde` structs in each feature's `types.rs`, mirroring the backend contract (a shared types crate is a developer decision) | DTOs |
| Validation     | `validator` derive on form structs + field-error mapping from `error.fields` | form/input validation |
| Styling        | Tailwind CSS v4 with tokens as CSS variables in `assets/app.css` (run through `dx` where the installed version supports it, otherwise the Tailwind CLI in watch mode) | styling |
| UI primitives  | `dioxus-primitives` (first-party, accessible, unstyled) wrapped once in `src/shared/components/ui/` | component library |
| i18n           | `dioxus-i18n` with Fluent files in `assets/locales/{en,ru,uz}.ftl`; locale in the URL prefix | localization |
| Icons          | one icon set as inline SVG components in `src/shared/components/icons.rs` | iconography |
| Charts         | an SVG chart component written in `rsx!` (`src/shared/components/ui/chart.rs`), colors from the chart tokens — no chart crate | data viz (FEAT-03) |
| Realtime       | **TBD — decided at `/setup`.** Options: polling (restart the `use_resource` on an interval — no dependency), `gloo-net` WebSocket, `web-sys` `WebSocket` directly. Recommended: polling until the backend's realtime contract is written into `context/api-context.md`, then the client that matches it | live notification count (FEAT-06) |
| Testing        | `cargo test --test spec` (logic + components rendered to a string with `dioxus-ssr`), Playwright + axe for browser flows | tests |
| Quality        | `cargo fmt`, `dx fmt` (RSX), `cargo clippy -D warnings` on both the wasm and native targets | lint / format |
| Build          | `dx bundle --platform web --release`; Docker multi-stage → the fullstack server binary + static assets | package |

`Cargo.lock` is committed. Dioxus is pre-1.0: the exact version is pinned in `Cargo.toml`
(`dioxus = "=0.7.x"`), and an upgrade is its own change with the release notes read first.
Desktop and mobile targets (the same code through `dx serve --platform desktop | android |
ios`) are a developer decision, not part of this template's first milestone.

## Commands

| Action | Command |
| --- | --- |
| Install the CLI (once) | `cargo install dioxus-cli --locked --version <pinned>` |
| Dev server (hot reload) | `dx serve --platform web` |
| Format check | `cargo fmt --all -- --check && dx fmt --check` |
| Lint | `cargo clippy --all-targets --features web -- -D warnings` and `--features server` |
| Typecheck | `cargo check --features web --target wasm32-unknown-unknown && cargo check --features server` |
| Build (native gate) | `dx build --platform web --release` |
| Bundle for deploy | `dx bundle --platform web --release` |
| Unit/component tests | `cargo test --test spec --features server` |
| E2E | `npx playwright test` (against `dx bundle` output served locally; `test/e2e/`) |
| Design lint (UI gate 8) | `python3 .claude/skills/feature-build/scripts/design_lint.py` (changed files; `--all` for every UI file) |

Build, `/review` and `/solve` run exactly these — keep them accurate.

## Folder structure

```
Cargo.toml                 ← features: web, server; autotests = false; [[test]] spec
Dioxus.toml                ← app name, web config (index_on_404 for the router)
rust-toolchain.toml
assets/
├── app.css                ← Tailwind v4 @theme + token definitions (single source)
└── locales/               ← en.ftl, ru.ftl, uz.ftl
src/
├── main.rs                ← thin: launch the app (client) / serve it (server feature)
├── lib.rs                 ← pub mod declarations only (what tests import)
├── app.rs                 ← root component: providers (auth, locale, theme) + Router
├── routes.rs              ← the Routable enum + layouts + the protected-route guard
├── features/<name>/       ← one module per domain (see Feature shape)
├── layout/                ← app shell: sidebar.rs, header.rs, footer.rs, dashboard_shell.rs
└── shared/
    ├── api.rs             ← typed HTTP client: envelope unwrap, ApiError, bearer token, refresh
    ├── components/
    │   ├── ui/            ← wrapped dioxus-primitives (button.rs, dialog.rs, table.rs, …)
    │   ├── widgets/       ← locale_switch.rs, theme_toggle.rs, pager.rs
    │   └── icons.rs
    ├── hooks/             ← use_pagination.rs, use_permission.rs
    ├── i18n.rs  theme.rs  storage.rs  format.rs
    └── validators.rs

test/                      ← mirrors src/ (see Test structure)
playwright.config.ts  package.json     ← only for the e2e runner
Dockerfile
```

### Feature shape (every `src/features/<name>/`)

```
mod.rs          ← declares the files below; re-exports the page components
api.rs          ← one async fn per endpoint, through shared::api (no reqwest by hand)
types.rs        ← serde DTOs mirroring the backend contract
state.rs        ← context/signal state for this feature (optional)
validators.rs   ← form structs with `validator` rules
components/     ← presentational + form components (one component per file)
pages/          ← page components named in the Routable enum (`<name>_page.rs`)
```

Every file an agent creates must fit this tree; test files follow **Test structure**
below. New top-level folders require developer approval first.

## Test structure (HARD)

Every project built from this template uses this exact test layout. Gate 4 fails any change whose test files break any rule below.

```
test/
├── main_spec.rs           ← test crate root: declares every module below + bootstrap tests
├── app_spec.rs            ← app shell: route table, protected-route guard, locale prefix
├── setup.rs               ← self-contained test env (fake API base, fixed locale, no network)
├── helpers.rs             ← render-to-string helper, fixtures, fake API responses (no assertions)
├── features/<name>/       ← mod.rs + api_spec.rs, validators_spec.rs, components/<x>_spec.rs, …
├── layout/  shared/       ← mirror src/layout and src/shared
└── e2e/                   ← <flow>.e2e-spec.ts (Playwright) + helpers.ts
```

`Cargo.toml`: `autotests = false` and `[[test]] name = "spec"  path = "test/main_spec.rs"`.

Source → spec mapping:

```
src/app.rs + src/main.rs                         → test/main_spec.rs
src/routes.rs                                    → test/app_spec.rs
src/features/identity/validators.rs              → test/features/identity/validators_spec.rs
src/features/identity/components/sign_in_form.rs → test/features/identity/components/sign_in_form_spec.rs
src/shared/api.rs                                → test/shared/api_spec.rs
```

1. **One location only.** Every test lives under `test/`. No `#[cfg(test)] mod tests` inside
   `src/`, no Cargo-default `tests/` folder, no second test folder.
2. **Fixed root files — nothing else at the root.** `main_spec.rs` is the test crate root (it
   declares `mod setup; mod helpers; mod app_spec; mod features; …`) and holds bootstrap
   tests only: the root component renders with its providers. `app_spec.rs` covers the route
   table and the guard. `setup.rs` makes the suite self-contained: no network, no browser, no
   developer `.env`. `helpers.rs` holds the render helper (`dioxus-ssr` → HTML string),
   fixtures and fake API responses — no assertions. Besides these four, the root holds only
   mirrored folders and `e2e/`.
3. **Mirror the source tree.** Every other spec sits at the path of the file it tests: same
   folders, same file stem, plus `_spec.rs`. Each test folder has a `mod.rs` that only
   declares its specs.
4. **One spec per source file.** Moving or renaming a source file moves or renames its spec in
   the same change.
5. **No catch-all spec.** Shared logic is tested at the mirrored path of the file that owns it.
6. **Specs test the public API of the library crate** and import only that crate plus
   `crate::helpers` — never another spec.
7. **Component specs render to a string** and assert on text, roles and attributes — not on
   the exact markup. Anything that needs a real browser (focus, clicks through the router,
   storage) is an e2e test.
8. **End-to-end tests** live only in `test/e2e/` (Playwright, TypeScript), named
   `<flow>.e2e-spec.ts`; the backend is mocked with `page.route`.
9. **Runner config follows the folder.** Only the `spec` target in `Cargo.toml`; Playwright
   `testDir: ./test/e2e`. If the config disagrees with this section, fix the config in the
   same change.
10. **Same tree in every template.** The root names (`main`, `app`, `setup`, `helpers`,
    `e2e/`) are identical across all stacks. Rust's suffix is `_spec.rs`.
11. **Legacy layout is drift, not precedent.** Inline `#[cfg(test)]` modules or a `tests/`
    folder in existing code are drift: new tests follow this section; moving the old ones is
    its own change.

## Boundary rules (HARD)

1. **`main.rs` and `routes.rs` are thin** — the Routable enum names page components; no markup
   or data logic in them beyond layouts and the guard.
2. **Pages orchestrate, components render** — a page composes components and owns the data
   resources; components take props and render.
3. **No business logic in components** — fetching lives in `api.rs`, shared state in `state.rs`.
4. **All HTTP goes through `shared::api`** inside a feature's `api.rs`. No `reqwest` or
   `web_sys::fetch` in components or pages.
5. **Signals, not ad-hoc state** — `use_signal` / `use_memo` / `use_resource`; never hold a
   signal borrow across an `.await`; no global `static mut`.
6. **Tokens only for styling** — every visual value resolves to a token from
   `context/ui-context.md` (CSS variables in `assets/app.css`). No hardcoded hex, px or
   spacing; no inline `style:` in `rsx!`.
7. **Cross-feature reuse goes through `shared/`** — features do not import each other.
8. **Server-only code is feature-gated** — anything behind `#[cfg(feature = "server")]` never
   holds a secret that reaches the wasm bundle; the browser reads only public config.
9. **No `unwrap()` / `expect()` in UI code** — errors render as an error state.

## Cross-cutting invariants

- **Response envelope** is the only shape the client trusts: success `{ success, data, meta? }`,
  error `{ success, error: { code, message, fields? } }`. `shared::api` unwraps `data` and
  returns `Result<T, ApiError>` (`status`, `code`, `message`, `fields`).
- **Auth**: JWT bearer; access token in memory (auth context) + `localStorage`; refresh token
  persisted for re-auth; 2FA challenge in `sessionStorage` across the sign-in → two-factor hop.
- **Session status**: the auth context holds a signal of
  `enum SessionStatus { Restoring, Authenticated, Anonymous }`. It starts as `Restoring` — also
  in the server render, because the server cannot read the tokens. The session restore runs
  once in the browser (stored tokens, refreshed once if needed) and settles it to
  `Authenticated` or `Anonymous`. Sign-in sets `Authenticated`; sign-out and a failed refresh
  set `Anonymous`.
- **Route guard**: the protected layout matches on the session status and never reads a token
  or flag that is still being filled: `Restoring` → the loading state; `Anonymous` → sign-in,
  with the requested route kept and restored after sign-in; `Authenticated` → the page. The
  auth layout sends an `Authenticated` user to the dashboard the same way. A redirect happens
  only on a settled status and never from the server render.
- **401 → refresh (single-flight)**: only `shared::api` refreshes. A `401` from a protected
  endpoint starts `POST /auth/refresh` as one shared in-flight future — parallel `401`s wait
  for the same refresh — and the request is retried once with the new token. A request whose
  `401` arrives after a refresh has already finished (it was sent with the old token) retries
  with the current token; it does not refresh again. A `401` from a public auth endpoint
  (`/auth/sign-in`, `/auth/sign-up`, `/auth/refresh`, `/2fa/verify`, forgot / reset password,
  verify-email) never triggers a refresh: it is an `ApiError` shown inline as a credentials
  error. Only a `401` whose refresh fails clears the session (tokens, auth context) and routes
  to sign-in.
- **403 is not a sign-out**: a `403` is a forbidden `ApiError` rendered in place (the
  forbidden state of the screen); the session stays. A non-admin who opens an admin screen
  sees the forbidden state, not sign-in.
- **i18n**: every user-facing string comes from the Fluent files; URLs are locale-prefixed.
- **Bundle size**: release builds use `opt-level = "z"`, LTO and `wasm-opt`; routes are code-split
  where the installed Dioxus version supports it. The gzipped wasm size is reported by the build.

## Decisions log

Locked decisions agents must not re-litigate.

- **Dioxus over Leptos or Yew** — actively developed with a funded team; Leptos is only lightly
  maintained since May 2026. Dioxus is pre-1.0, so its version is pinned exactly.
- **A separate backend API, not Dioxus server functions for business data** — this client
  consumes the same `/api/v1` contract as every other frontend template, so backends stay
  swappable. Server functions are allowed only for rendering concerns.
- **Client-held JWT, SSR only for public pages** — the same auth model as the other web templates.
- **`dioxus-primitives` wrapped once** — no second component library.
- **Tests in `test/`, not inline** — the cross-template layout wins over Rust's convention.
- **Playwright for browser flows** — component logic is tested in Rust, real-browser behaviour in e2e.
