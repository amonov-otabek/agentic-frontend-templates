# Feature 07 — Messages (Frontend)

- Feature ID: FEAT-07
- Status: todo
- Depends on: FEAT-01, FEAT-02
- App: `rust-dioxus`
- Prototype: pending

> Build it with "build FEAT-07"; `/review 07` records what works.

## Goal

Compose and track outbound messages (email / SMS / Telegram) sent through the backend message module.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Messages route is guarded and renders in the dashboard shell.
- [ ] Compose validates per channel (email / phone / chat id), posts `POST /messages`, and shows a success toast.
- [ ] List paginates against `GET /messages` and filters by status; a row opens the detail.
- [ ] Loading / empty / error / success states handled; errors branch on `error.code`.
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
