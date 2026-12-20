# Feature 02 — Identity & Auth (Frontend)

- Feature ID: FEAT-02
- Status: todo
- Depends on: FEAT-01
- App: `typescript-sveltekit`
- Prototype: pending

> Build it with "build FEAT-02"; `/review 02` records what works. Code in `src/lib/features/`
> (+ thin files in `src/routes/`), specs at the mirrored path in `test/lib/`.

## Goal

The identity surface against the backend identity module: sign-up, sign-in with the 2FA hop, session restore and sign-out, verification and password flows, settings (profile, password, 2FA, sessions), and the admin users area.

## Capabilities

`[x]` = available in this app (checked by `/review`). `[ ]` = not available yet.

- [ ] Sign-up and sign-in (identifier + password) work against the live API; tokens land in the auth store and `localStorage`.
- [ ] 2FA: a `requires_two_fa` response stashes `pending_token` in `sessionStorage`; the two-factor page exchanges it at `/2fa/verify` for the real pair.
- [ ] Session restore on reload via the refresh token moves the status `restoring` → `authenticated` | `anonymous`; sign-out revokes the refresh token and clears every store and the query cache; a 401 from sign-in / sign-up / refresh / 2FA verify shows an inline credentials error with no refresh.
- [ ] `(protected)` routes redirect only a settled `anonymous` session to sign-in and return the user to the original URL after sign-in; a signed-in user who reloads a deep link stays on it.
- [ ] Email verification (link), forgot → reset password flows work; resend respects the backend rate limit message.
- [ ] Settings: profile edit persists; password change works; 2FA setup (QR) → enable → disable; sessions list and revoke.
- [ ] Admin users area gated by `usePermission('admin')` + the guard: list with search and pagination, toggle active, change role; a non-admin sees the forbidden state (a 403 never signs out).
- [ ] Zod field errors and `error.fields` map onto the same form fields; logic branches on `error.code`.
- [ ] Tokens-only styling, a11y (`svelte-check` clean), `pnpm lint`, `pnpm check`, `pnpm build`, and `pnpm test` pass; design lint has zero errors.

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
