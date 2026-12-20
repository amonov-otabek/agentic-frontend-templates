# Project Standards

Implementation rules for all code in `rust-dioxus` (Rust + Dioxus 0.7). Treat as locked.

## Engineering mindset

1. **Think first** — read the feature file and relevant context before writing code.
2. **Scope is sacred** — build what the capability says; nothing more, nothing less.
3. **Every change is verifiable** — if it can't be tested or observed, it isn't done.
4. **Clean over clever** — boring, readable code wins; no macro magic where a function works.
5. **One thing at a time** — never mix refactoring with feature work.
6. **Failures are expected** — every async surface has loading, empty and error states.
7. **Fix root causes** — never patch symptoms or wrap broken code.

## Write the smallest complete change

Adapted from Ponytail by DietrichGebert (MIT) — https://github.com/DietrichGebert/ponytail.

Before writing, list every place the change must reach (callers, tests, fixtures, config,
exports). Then take the first option that fully works:

1. Does it need to exist? Skip features, options and flexibility nobody asked for — and name
   what you skipped in one line.
2. Already in this codebase (a helper, component, service, pattern)? Use it the way the
   surrounding code does.
3. The standard library or a platform feature? Use it — unless the project has its own.
4. An installed dependency? Use it. Never add a dependency for a few lines.
5. Otherwise: the minimum code that works — no wrapper, abstraction, config or "for later"
   code nobody asked for. Deleting beats adding.

Be lazy about the solution, never about the change itself. **Never cut:** validation at trust
boundaries, error handling that prevents data loss, security, accessibility, tests for
non-trivial logic, anything the developer asked for.

A known limit taken on purpose gets one comment where it lives:
`shortcut: <the limit>, <when to upgrade>` (e.g. `// shortcut: no rate limit, add before public
launch`). `kit_check.py --debt` lists them all.

## Rust

- **File names (HARD):** snake_case files and folders (`sign_in_form.rs`, `payments_page.rs`);
  component functions and types are PascalCase (`SignInForm`, `PaymentsPage`); one component
  per file, the file named after it — full table in `context/ui-rules.md` → File naming.
- Edition 2024, stable toolchain pinned; `cargo clippy -- -D warnings` clean on both targets;
  `#![deny(unsafe_code)]`. Any `#[allow(...)]` carries a comment saying why.
- No `unwrap()` / `expect()` / `panic!` outside `main.rs` and tests.
- Errors: `ApiError` from `shared::api` for HTTP; `thiserror` enums elsewhere; never a bare `String` error.
- Types say what values mean: newtypes for ids and money (`Money { minor: i64, currency }`),
  enums for statuses — never stringly-typed.
- Code that only compiles for one target is gated (`#[cfg(feature = "web")]` / `"server"`)
  and kept in the smallest possible function.

## Dioxus idioms

- Components are `#[component] fn Name(props…) -> Element`; props are owned, `Clone + PartialEq`
  values or `Signal`s / `EventHandler`s — no lifetimes in props.
- State: `use_signal` for local state, `use_memo` for derived values, `use_resource` for async
  data, `use_context` for app-wide state. Effects (`use_effect`) are for side effects only,
  never to compute state.
- Read signals with `()` / `.read()`, write with `.set()` / `.write()`; never keep a `.read()`
  or `.write()` guard alive across an `.await`.
- Lists use a stable `key`; conditional markup uses `if` / `match` inside `rsx!`.
- Keep components under ~300 lines; extract sub-components instead of growing one `rsx!` block.
- Static lists (nav, footer) live inside the component as explicit markup.
- Dioxus is pre-1.0: before using an API, check the docs **for the pinned version** — 0.5 and
  0.6 examples online (`cx`, `Scope`, `use_state`) do not compile on 0.7.

## Data fetching

- All HTTP goes through `shared::api` from a feature's `api.rs`; each function returns
  `Result<T, ApiError>`.
- A page owns its `use_resource`; mutations call the API then restart the resources they affect.
- Paginated lists use the client's paginated call and the `meta` it returns.

## Forms, responses & errors

- Validate with `validator` at the form boundary; map server `error.fields` onto the same fields.
- Branch on `error.code`, never on message text.
- Auth errors follow `context/architecture.md` → Cross-cutting invariants: a `401` is refreshed
  once (single-flight) by `shared::api` and only a failed refresh signs the user out; a `403`
  is a forbidden state shown in place and never clears the session.
- Every async surface renders all states: loading, empty, error, success. Failures show as an
  inline error or a toast — never a blank screen, never a panic.

## Styling

- Tokens only: every colour, size, radius and spacing value comes from a token in
  `context/ui-context.md` (CSS variables in `assets/app.css`, exposed through Tailwind `@theme`).
- Class strings are static where possible so Tailwind can see them; conditional classes pick
  between complete class names, never build one from fragments.
- Reuse `shared/components/ui` — add a primitive there once, never restyle one inline.

## Accessibility

- Semantic elements first (`button`, `a`, `label` + `input`); `dioxus-primitives` for dialogs,
  menus and other composite widgets; visible focus styles; full keyboard reachability.

## i18n

- All user-facing strings come from the Fluent files; a new key is added to all three locales
  in the same change.

## Security

- The browser bundle holds only public config (the API base URL). Never compile a secret into wasm.
- Never render untrusted HTML (`dangerous_inner_html`); never log tokens, passwords or PII.

## Testing

- **Where tests live (HARD):** every test file goes in `test/` (`main_spec.rs`, `app_spec.rs`,
  `setup.rs`, `helpers.rs`, `e2e/`), at the path that mirrors its source file — see
  `context/architecture.md` → **Test structure**. No inline `#[cfg(test)]` modules.
- New behaviour ships with a happy-path test plus one error case. Logic and components are
  tested in Rust (components rendered to a string); real-browser behaviour in Playwright.
- Pre-existing tests stay green; a change that breaks them is not done.

## Comments, TODOs, dependencies

- Comments explain *why*. No TODO/FIXME/HACK without a linked bug or feature.
- Prefer existing crates; a new one requires developer approval (note it in the build report)
  and must compile to `wasm32-unknown-unknown` when used in the browser.
- Before using a crate API, read the installed version's docs or source.
