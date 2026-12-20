# Feature 03 — Analytics Dashboard (Frontend)

- Feature ID: FEAT-03
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `rust-dioxus`
- Prototype: pending

> Build it with "build FEAT-03"; `/review 03` records what works.

## Goal

The admin analytics dashboard: stat cards, an events trend chart, and a paginated event list.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Analytics route is guarded and admin-gated (a non-admin sees the forbidden state — a 403 never signs out); renders inside the dashboard shell.
- [ ] Stat cards render the summary from `GET /analytics/dashboard`.
- [ ] Events trend chart renders with the SVG chart component (`shared/components/ui/chart.rs`) using chart tokens only.
- [ ] Event list paginates against `GET /analytics/events` using `meta`.
- [ ] Loading / empty / error states on each panel; errors branch on `error.code`.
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
