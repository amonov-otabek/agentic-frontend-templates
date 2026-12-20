# Feature 02 — Identity & Auth (Frontend)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `rust-dioxus`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works.

## Goal

The identity surface against the backend identity module: sign-up, sign-in with the 2FA hop, session restore and sign-out, verification and password flows, settings, and the admin users area.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in work against the live API; tokens land in the auth context and `localStorage`.
- [ ] 2FA: a `requires_two_fa` response stashes `pending_token` in `sessionStorage`; the two-factor page exchanges it for the real pair.
- [ ] Session restore on reload via the refresh token moves the status `Restoring` → `Authenticated` | `Anonymous`; sign-out revokes it and clears all state; a 401 from sign-in / sign-up / refresh / 2FA verify shows an inline credentials error with no refresh.
- [ ] Protected routes redirect only a settled `Anonymous` session to sign-in and return the user to the original route; a signed-in user who reloads a deep link stays on it.
- [ ] Email verification (link), forgot → reset password flows work.
- [ ] Settings: profile edit, password change, 2FA setup (QR) → enable → disable, sessions list and revoke.
- [ ] Admin users area gated by `use_permission("admin")` + the guard: list with search and pagination, toggle active, change role; a non-admin sees the forbidden state (a 403 never signs out).
- [ ] `validator` errors and server `error.fields` map onto the same form fields; logic branches on `error.code`.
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
